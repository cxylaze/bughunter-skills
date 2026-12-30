# Skill authoring — evaluation, iteration, and executable code

Detail for `anthropic-best-practices.md`: the full evaluation/iteration
process and the guidance for Skills that bundle scripts. Open when setting
up evaluations, iterating with a test agent, or writing utility scripts.

## Contents
- Build evaluations first
- Develop Skills iteratively with the agent
- Observe how agents navigate Skills
- Skills with executable code

## Build evaluations first

**Create evaluations BEFORE writing extensive documentation.** This ensures
the Skill solves real problems rather than documenting imagined ones.

1. **Identify gaps**: Run the agent on representative tasks without a
   Skill. Document specific failures or missing context.
2. **Create evaluations**: Build three scenarios that test these gaps.
3. **Establish baseline**: Measure performance without the Skill.
4. **Write minimal instructions**: Just enough to address the gaps and
   pass evaluations.
5. **Iterate**: Execute evaluations, compare against baseline, refine.

Evaluation structure:

```json
{
  "skills": ["pdf-processing"],
  "query": "Extract all text from this PDF file and save it to output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "Successfully reads the PDF file using an appropriate PDF processing library or command-line tool",
    "Extracts text content from all pages in the document without missing any pages",
    "Saves the extracted text to a file named output.txt in a clear, readable format"
  ]
}
```

Anthropic provides no built-in way to run these evaluations; create your
own evaluation system. Evaluations are the source of truth for measuring
Skill effectiveness.

## Develop Skills iteratively with the agent

Work with one instance ("Agent A") to create a Skill used by other
instances ("Agent B"). Agent A helps design and refine instructions;
Agent B tests them in real tasks. The models understand both how to write
effective agent instructions and what information agents need.

### Creating a new Skill

1. **Complete a task without a Skill**: Work through a problem with Agent A
   using normal prompting. Notice what context you repeatedly provide —
   e.g. for BigQuery analysis: table names, field definitions, filtering
   rules ("always exclude test accounts"), common query patterns.
2. **Identify the reusable pattern**: What context would help similar
   future tasks?
3. **Ask Agent A to create a Skill**: "Create a Skill that captures this
   BigQuery analysis pattern we just used. Include the table schemas,
   naming conventions, and the rule about filtering test accounts."
   Modern agents understand the Skill format natively; no special system
   prompt or "writing skills" skill is needed — just ask and it generates
   properly structured SKILL.md content with frontmatter and body.
4. **Review for conciseness**: Check for unnecessary explanations. Ask:
   "Remove the explanation about what win rate means — the agent already
   knows that."
5. **Improve information architecture**: Ask Agent A to organize content
   more effectively, e.g. "Organize this so the table schema is in a
   separate reference file. We might add more tables later."
6. **Test on similar tasks**: Use the Skill with Agent B (a fresh instance
   with the Skill loaded) on related use cases. Observe whether Agent B
   finds the right information, applies rules correctly, and succeeds.
7. **Iterate based on observation**: If Agent B struggles or misses
   something, return to Agent A with specifics: "When the agent used this
   Skill, it forgot to filter by date for Q4. Should we add a section
   about date filtering patterns?"

### Iterating on existing Skills

Alternate between Agent A (the expert who helps refine) and Agent B (the
agent using the Skill on real work), observing B's behavior:

1. **Use the Skill in real workflows**: Give Agent B actual tasks, not
   test scenarios.
2. **Observe Agent B's behavior**: Note struggles, successes, unexpected
   choices. E.g. "When I asked Agent B for a regional sales report, it
   wrote the query but forgot to filter out test accounts, even though the
   Skill mentions this rule."
3. **Return to Agent A for improvements**: Share the current SKILL.md and
   the observation: "I noticed Agent B forgot to filter test accounts when
   I asked for a regional report. The Skill mentions filtering, but maybe
   it's not prominent enough?"
4. **Review Agent A's suggestions**: It might suggest reorganizing to make
   rules more prominent, or stronger language like "MUST filter" instead
   of "always filter".
5. **Apply and test changes**: Update the Skill with Agent A's
   refinements, then test again with Agent B on similar requests.
6. **Repeat based on usage**: Continue the observe-refine-test cycle.

### Gathering team feedback

Share Skills with teammates and observe their usage. Ask: Does the Skill
activate when expected? Are instructions clear? What's missing?
Incorporate feedback to address blind spots in your own usage patterns.

This works because Agent A understands agent needs, you provide domain
expertise, and Agent B reveals gaps through real usage.

## Observe how agents navigate Skills

Watch for:

- **Unexpected exploration paths**: Agent reads files in an unanticipated
  order — the structure may not be as intuitive as thought.
- **Missed connections**: Agent fails to follow references to important
  files — links may need to be more explicit or prominent.
- **Overreliance on certain sections**: Agent repeatedly reads the same
  file — that content may belong in the main SKILL.md instead.
- **Ignored content**: Agent never accesses a bundled file — it may be
  unnecessary or poorly signaled in the main instructions.

The `name` and `description` metadata are particularly critical: agents
use them to decide whether to trigger the Skill. Make sure they clearly
describe what the Skill does and when it should be used.

## Skills with executable code

Skip this section if the Skill uses only markdown instructions.

### Solve, don't punt

Handle error conditions in scripts rather than punting to the agent.

Good — handle errors explicitly:

```python
def process_file(path):
    """Process a file, creating it if it doesn't exist."""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # Create file with default content instead of failing
        print(f"File {path} not found, creating default")
        with open(path, 'w') as f:
            f.write('')
        return ''
    except PermissionError:
        # Provide alternative instead of failing
        print(f"Cannot access {path}, using default")
        return ''
```

Bad — punt to the agent:

```python
def process_file(path):
    # Just fail and let the agent figure it out
    return open(path).read()
```

Justify and document configuration parameters; avoid "voodoo constants"
(Ousterhout's law). If you don't know the right value, how will the agent
determine it?

```python
# HTTP requests typically complete within 30 seconds
# Longer timeout accounts for slow connections
REQUEST_TIMEOUT = 30

# Three retries balances reliability vs speed
# Most intermittent failures resolve by the second retry
MAX_RETRIES = 3
```

Not `TIMEOUT = 47  # Why 47?` and `RETRIES = 5  # Why 5?`.

### Provide utility scripts

Even if the agent could write a script, pre-made scripts are more reliable
than generated code, save tokens (no code in context), save time (no code
generation), and ensure consistency. An instruction file (e.g. forms.md)
references the script; the agent executes it without loading its contents
into context.

Make clear whether the agent should **execute the script** (most common:
"Run `analyze_form.py` to extract fields") or **read it as reference**
(for complex logic: "See `analyze_form.py` for the field extraction
algorithm"). Execution is preferred: more reliable and efficient.

Example:

````markdown
## Utility scripts

**analyze_form.py**: Extract all form fields from PDF

```bash
python scripts/analyze_form.py input.pdf > fields.json
```

Output format:
```json
{
  "field_name": {"type": "text", "x": 100, "y": 200},
  "signature": {"type": "sig", "x": 150, "y": 500}
}
```

**validate_boxes.py**: Check for overlapping bounding boxes

```bash
python scripts/validate_boxes.py fields.json
# Returns: "OK" or lists conflicts
```

**fill_form.py**: Apply field values to PDF

```bash
python scripts/fill_form.py input.pdf fields.json output.pdf
```
````

### Use visual analysis

When inputs can be rendered as images, have the agent analyze them —
agent vision helps understand layouts and structures:

```markdown
## Form layout analysis

1. Convert PDF to images:
   python scripts/pdf_to_images.py form.pdf   # you write this script
2. Analyze each page image to identify form fields
3. The agent can see field locations and types visually
```

### Create verifiable intermediate outputs

The "plan-validate-execute" pattern catches errors early: create a plan in
a structured format, validate it with a script, then execute. Updating 50
form fields from a spreadsheet, an agent might reference non-existent
fields, create conflicting values, miss required fields, or apply updates
incorrectly. With an intermediate `changes.json` validated before
applying, the workflow is: analyze → **create plan file** → **validate
plan** → execute → verify.

Why it works: catches errors early; machine-verifiable (objective
verification); reversible planning (iterate without touching originals);
clear debugging (error messages point to specific problems). Use for batch
operations, destructive changes, complex validation rules, high-stakes
operations. Make validation scripts verbose with specific errors like
"Field 'signature_date' not found. Available fields: customer_name,
order_total, signature_date_signed".

### Package dependencies

- **claude.ai**: Can install packages from npm and PyPI and pull from
  GitHub repositories.
- **Anthropic API**: No network access and no runtime package installation.

List required packages in SKILL.md and verify they're available in the
[code execution tool documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool).

### Runtime environment

Skills run in a code execution environment with filesystem access, bash
commands, and code execution. Authoring consequences:

1. **Metadata pre-loaded**: At startup, name and description from all
   Skills' YAML frontmatter are loaded into the system prompt.
2. **Files read on-demand**: Agents use file-reading tools to access
   SKILL.md and other files only when needed.
3. **Scripts executed efficiently**: Utility scripts run via bash without
   loading their contents into context; only output consumes tokens.
4. **No context penalty for large files**: Reference files, data, or
   documentation don't consume tokens until actually read.

- **File paths matter**: Agents navigate the skill directory like a
  filesystem. Use forward slashes (`reference/guide.md`), not backslashes.
- **Name files descriptively**: `form_validation_rules.md`, not `doc2.md`.
- **Organize for discovery**: Structure directories by domain or feature
  (good: `reference/finance.md`; bad: `docs/file1.md`).
- **Bundle comprehensive resources**: Complete API docs, extensive
  examples, large datasets — no context penalty until accessed.
- **Prefer scripts for deterministic operations**: Write
  `validate_form.py` rather than asking the agent to generate validation
  code.
- **Make execution intent clear**: "Run `analyze_form.py` to extract
  fields" (execute) vs "See `analyze_form.py` for the extraction
  algorithm" (read as reference).
- **Test file access patterns**: Verify the agent can navigate the
  directory structure with real requests.

In the BigQuery example (see examples detail file), a revenue question
loads SKILL.md, then only `reference/finance.md`; the sales, product, and
marketing files stay on disk at zero context cost. This filesystem-based
model is what enables progressive disclosure.

### MCP tool references

If the Skill uses MCP (Model Context Protocol) tools, always use fully
qualified tool names to avoid "tool not found" errors, especially with
multiple MCP servers available. Format: `ServerName:tool_name`.

```markdown
Use the BigQuery:bigquery_schema tool to retrieve table schemas.
Use the GitHub:create_issue tool to create issues.
```

### Avoid assuming tools are installed

Bad: "Use the pdf library to process the file."

Good — explicit about dependencies:

````markdown
Install required package: `pip install pypdf`

Then use it:
```python
from pypdf import PdfReader
reader = PdfReader("file.pdf")
```
````
