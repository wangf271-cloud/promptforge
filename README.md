# PromptForge

**An open-source developer tool for prompt engineering.** PromptForge helps developers draft, template, version and export structured LLM prompts — role, task, context, constraints and output format — with `{{variable}}` placeholders, JSON template import/export, and one-click export as a JavaScript or Python string literal ready to paste into code.

Everything runs locally in the browser. No account, no backend, no tracking, no build step: the whole tool is a single static `index.html`.

- **Live demo:** https://wangf271-cloud.github.io/promptforge/
- **Source:** https://github.com/wangf271-cloud/promptforge

## Features for developers

- **Structured prompt builder** — compose prompts from role / task / context / constraints / output-format fields instead of one free-text blob, so prompts stay reviewable in diffs.
- **Template variables** — write `{{variable_name}}` anywhere in a field; PromptForge detects variables, generates fill-in inputs, and substitutes values when building the final prompt.
- **JSON template format** — export and import templates as JSON (see [`docs/template-format.md`](docs/template-format.md) and the samples in [`examples/`](examples/)), so templates can live in your own repo next to the code that uses them.
- **Export as code** — copy the built prompt as a JavaScript template literal or a Python string, correctly escaped.
- **Local versioning** — save prompt versions in `localStorage` and compare iterations while tuning.
- **Token estimate** — character count and a rough token estimate update as you build.
- **Built-in starter templates** — code review, bug-report analysis and documentation writing.

## Quick start

Use the hosted demo above, or run it locally:

```bash
git clone https://github.com/wangf271-cloud/promptforge.git
cd promptforge
# any static server works, e.g.
python3 -m http.server 8000
# then open http://localhost:8000
```

Or simply open `index.html` in a browser — there are no dependencies and no build step.

## Template format

Templates are plain JSON:

```json
{
  "name": "Code review",
  "role": "a senior software engineer doing a code review",
  "task": "Review the following {{language}} code for bugs and security issues.",
  "context": "",
  "constraints": "Be specific. Cite line numbers. Do not invent APIs.",
  "output_format": "A markdown table: Issue | Severity | Suggested fix"
}
```

`{{variable}}` placeholders in any field are detected automatically. Full spec: [`docs/template-format.md`](docs/template-format.md).

## Project structure

```
index.html                  # the entire app: UI + logic, zero dependencies
docs/template-format.md     # JSON template format specification
examples/                   # sample templates (code review, bug analysis, docs)
```

## Why

Prompts embedded in codebases rot quickly when they are edited as unstructured strings. PromptForge treats a prompt like a small piece of software: named fields, explicit variables, a serializable template format, and version history — so prompt changes can be reviewed, shared and reused like code.

## Status

Personal open-source project, actively maintained. Issues and pull requests welcome — especially new starter templates in the JSON format above.

## Contact

hello@promptforge.is-a.dev
