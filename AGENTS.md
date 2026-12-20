# Writing for offline coding agents

The LLM used at work has no internet access. Apply this constraint to all new and updated guides and implementation briefs in this repository.

- Make each implementation brief usable on its own alongside the target codebase. Include the relevant decisions, version assumptions, configuration examples, validation steps and expected results.
- You may consult official documentation when writing a guide. Include the facts the agent needs in the text. External links are optional references for readers.
- Direct the agent to check local source code, build files, installed dependencies and supplied documentation. Avoid steps that require public downloads or web searches.
- If a check needs an unavailable dependency or external service, identify the prerequisite and explain what remains unverified. Ask for missing information instead of guessing.
