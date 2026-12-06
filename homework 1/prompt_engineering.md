### Prompt Engineering Concepts

Prompt Engineering Concepts

In this homework, one model (openai/gpt-4o-mini) plays four different experts: Database Read Expert, Database Write Expert, Content Expert and Orchestrator. The only thing that changes between them is the system prompt. Each prompt is built from the shared MASTER_TEMPLATE in llm.py, using the values stored in the llm_roles table. Below are three prompt engineering techniques I used to build these prompts, and how well each one worked.

1. Role prompting with a reusable template

What it is: Give the model a clear identity and area of expertise before the task, so it behaves like a specialist and not a general chatbot.

How I used it: Every expert's system prompt starts with the same line from the master template:

You are a {{ role }}, an expert in {{ domain }}.

{{ specific_instructions }}
Context: ...
Examples: ...
Request: ...

For example, the Read Expert becomes "You are a Database Read Expert, an expert in SQL query generation for a resume database", and the Orchestrator becomes "...an expert in decomposing user requests into a plan of expert calls." The template's {% if %} blocks remove the "Context:" and "Examples:" sections entirely when they are empty (as they are for the Content Expert), so no expert gets a confusing empty heading.

Effectiveness: High. With the same model and the same user message, each role gave a completely different kind of output. The Read Expert returned SQL, the Write Expert returned Python, and the Orchestrator returned a plan. Keeping the roles in a database table and not in the code also meant I could change an expert's behavior by editing one CSV row and restarting the app, with no change to llm.py.

Limitation: The role line alone was not enough to control the output format. Without the strict instructions in technique 2, the model still sometimes added explanations around its SQL.

2. Strict output-format constraints (structured output)

What it is: Tell the model exactly what shape the answer must have, because the program, not a person, reads the response.

How I used it: Each expert's output goes straight into code, so the format has to be exact:

Expert	Format instruction	What the code does with it
Database Read Expert	"Respond with a single valid SQLite SELECT query only. No markdown, no explanation — SQL only."	Runs it with db.query()
Database Write Expert	"Respond with executable Python only… End your code by assigning a variable named outcome to the exact message to show the user."	Runs it with exec() and reads outcome
Orchestrator	"Respond with a Python list of strings, each an exact call in the form handle_ai_chat_request(role="<Expert Name>", message="<message>")."	Parses it with eval() and a regex, then runs each call in order

Effectiveness: Essential. Without the format rules, the output could not be parsed at all. One design choice worked especially well: making the Write Expert put the full user-facing message in outcome (for example "New Rust added to the skills table.") and not a short status like "inserted". When only a status was returned, the final summary step had to guess the table name and sometimes got it wrong (for example "experience table" when it meant "skills table"). Because the generated code is the only part that knows which table it touched, letting it write the message fixed that. The final synthesis prompt then simply reuses that message word for word.

Limitation: The model does not always obey. It can still wrap its answer in a markdown code fence. I also added safety checks in code and did not rely on the prompt alone: execute_read_query() refuses anything that does not start with SELECT, and execute_write_action() catches errors and returns "Operation was unsuccessful."

3. Few-shot examples plus background context

What it is: Show the model a worked example of the input and the expected output, and give it the facts it needs (like the database schema) so it does not have to guess.

How I used it:

Background context: The Read and Write Experts both get the full schema (institutions, positions, experiences, skills and their columns), so they use the real table and column names. The Content Expert gets the live resume text from db.getResumeText() on every request.
Few-shot examples: Each database expert and the Orchestrator get one example. The Orchestrator's example shows a compound request turning into two ordered calls:
Request: Does he know React? If not, add it to his most recent experience.
-> ["handle_ai_chat_request(role=\"Database Read Expert\", message=\"Does he have React listed as a skill?\")",
    "handle_ai_chat_request(role=\"Database Write Expert\", message=\"Add React as a skill to his most recent experience\")"]
Fixing specific mistakes: I added notes to the Write Expert's context to stop errors the model kept making: db.query() returns a list of dicts, not tuples, and the code runs as Python, so use None, never SQL's NULL.

Effectiveness: Very high for the Orchestrator. The one compound example was enough for it to split new requests like "Does he know Rust? If not, add it…" into a Read step followed by a Write step, in the right order. The schema context stopped the Read Expert from inventing table names, and the example query taught it the JOIN pattern between positions and institutions. The list-of-dicts and None notes removed two common crashes in the generated Python.

Limitation: The model can copy an example too closely. It may reuse the example's skill level, or match names exactly (WHERE name = 'MSU') when the real name in the database is longer, which returns no rows. Using examples that look like the real data, or asking for LIKE matching, would help.

Summary
Technique	Main benefit	Effectiveness
Role prompting + shared template	One model behaves as four distinct experts; roles live in the database	High
Strict output format	Responses can be run as SQL, Python, or a plan	Essential, but needs code-side checks
Few-shot examples + context	Correct table names, correct call order, fewer runtime errors	Very high, with some over-copying