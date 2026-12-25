# PromptForge template format

A PromptForge template is a single JSON object. Templates can be exported from
and imported into the web UI, or kept in your own repository and loaded by
your own tooling.

## Fields

| Field           | Type   | Required | Description                                             |
| --------------- | ------ | -------- | ------------------------------------------------------- |
| `name`          | string | no       | Human-readable template name.                           |
| `role`          | string | no       | Persona / role the model should adopt.                  |
| `task`          | string | no       | The instruction: what the model should do.              |
| `context`       | string | no       | Background material: code, data, audience, prior text.  |
| `constraints`   | string | no       | Hard rules, e.g. length, tone, things to avoid.         |
| `output_format` | string | no       | The shape of the expected answer.                       |

Unknown fields are ignored on import, so templates can carry extra metadata
for your own pipeline.

## Variables

Any field may contain `{{variable_name}}` placeholders:

```json
{
  "name": "Bug analysis",
  "task": "Analyze this {{component}} bug report and list likely root causes.",
  "context": "{{bug_report}}"
}
```

Variable names must match `[A-Za-z0-9_]+`. The UI detects variables across
all fields, renders one input per distinct variable, and substitutes values
when building the final prompt. Unfilled variables are left as-is so they are
easy to spot in the output.

## Built prompt layout

Fields are assembled in a fixed order, empty fields omitted:

```
You are <role>.

Task: <task>

Context:
<context>

Constraints:
<constraints>

Output format: <output_format>
```

## Examples

See the [`examples/`](../examples/) directory:

- `code-review.json` — structured code review prompt
- `bug-analysis.json` — root-cause analysis from a bug report
- `documentation.json` — technical documentation writer
