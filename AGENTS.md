# AGENTS.md - Student Notebook & Visualization Rules

## Target Audience
- Degree college students (beginners, non-engineering background).
- Avoid heavy technical jargon, long theory paragraphs, and complex one-liners.
- Use simple everyday words, short examples, and clear printed outputs.

## Notebook Structure (Google Colab)
- Use small, clear headings only:
  - `# Day X - Topic Name`
  - `## 1. Short Topic`
  - `### Example`
  - `### Practice`
- Keep each code cell short (2 to 6 lines whenever possible).
- Add one short plain-English comment line only when it helps a beginner read the code.
- Always show simple `print()` output so students immediately see what changed.
- Do not mix future syllabus topics into the current day's main lesson.
- Keep all Practical Tasks, Mini Calculators, Mini Projects, and Student Practice cells without solution code (use short comment prompts like `# Write your code below` so students write the code themselves).

## Formatting Rules
- Never use em dashes or en dashes in headings, markdown, or code blocks. Use hyphens `-` or commas instead.
- Do not repeat similar examples back to back.
- Never include sets or tuples in Day 3 Membership Operator examples.
- Use clean, realistic examples (words, grades, email checks, simple billing totals).

## Git Workflow Rule
- After every code or notebook update, always include ready-to-run `git add .`, `git commit -m "..."`, and `git push` commands at the end of the response.

## Student Practical Task Template
Whenever asked to provide a practical task for students, always follow this exact format:
- Provide everything inside a **single Python code block** (comments + `# Write your code below` placeholders).
- Start with a clear **PROBLEM STATEMENT** using a real-world scenario (such as College Student Management, Restaurant Orders, or Retail Sales).
- Organize into **6 sections** (2 sections per topic/data type, covering both core usage and methods).
- Do **not** pre-fill any variables, lists, tuples, sets, dictionaries, or solution code, so students create all variables and data structures themselves.
- Keep zero em dashes or en dashes.
