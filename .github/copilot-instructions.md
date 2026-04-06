# Copilot Instructions for This Repository

When helping in this repository, follow these requirements:

- Create a GitHub Actions workflow at `.github/workflows/setup.yml`.
- The workflow must trigger on every push to the `main` branch.
- Use an Ubuntu runner (`ubuntu-latest`).
- Include steps that run the Linux commands we practiced, such as:
  - `pwd`
  - `ls`
  - `mkdir` (with a sample folder name)
  - any other basic navigation/listing commands used in class
- Include setup steps that install:
  - Docker
  - Node.js
  - nvm
- Keep YAML clean and readable with descriptive step names.
- Prefer explicit shell commands in `run:` blocks so learners can see what is happening.
- If a command may fail due to permissions or environment differences, include safe checks or clear comments.

When generating or editing the workflow:

- Do not remove the required trigger on `push` to `main`.
- Do not change the workflow file path unless explicitly requested.
- Keep the workflow beginner-friendly and easy to debug from GitHub Actions logs.
