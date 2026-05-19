# Memory Bank for Google Antigravity

An optimized **Memory Bank** rules template designed to ensure the Gemini AI assistant operating within the Google Antigravity (Agent-first IDE) environment maintains project context across development sessions and works with perfect mastery every time.

This structure maximizes Gemini's agent capabilities, helping it flawlessly remember the codebase architecture, current state, and next steps even in large and complex projects.

## 🚀 Why Antigravity Rules?

Google Antigravity is a development environment centered around AI Agents. However, the active context window of LLM-based assistants can reset between sessions or scatter in large projects.

This rule set:

* Forces Gemini to read the **Memory Bank** files every time it joins the project.
* Maintains the project architecture, technical debt, active decisions, and progress state in a structured hierarchy.
* Prevents the assistant from experiencing out-of-context hallucinations.

## 📁 Memory Bank Structure

Create a folder named `memory-bank/` in the root directory of your project and add the following 6 core Markdown files:

1. `projectbrief.md`: Core purpose, scope, and ultimate goals of the project. (Source of truth)
2. `productContext.md`: Why this project exists, what problems it solves, and UX goals.
3. `systemPatterns.md`: System architecture, technical decisions, design patterns used, and component relationships.
4. `techContext.md`: Technologies used, libraries, dependencies, Antigravity configurations, and technical constraints.
5. `activeContext.md`: Current work focus, recent changes, active decisions, and next steps.
6. `progress.md`: Working features, tasks left to build, known bugs, and current project status.

## 🛠️ How to Use

1. **Define the Rules:** Add the rules from this repository to your Antigravity IDE's project-level AI system instructions (e.g., inside `.antigravityrules` in your project root or the IDE's agent system settings).

2. **Initial Setup:**
   Give Gemini this initial prompt to kickstart the system:
   > "Create a `memory-bank/` folder in the project root and initialize the core files (projectbrief.md, activeContext.md, etc.) according to the rules."

3. **Development Process & Updates:**
   When making major architectural changes or before closing a session, refresh the assistant's memory by commanding:
   > "**update memory bank**"

## 📄 Antigravity Rule Text (Copy-Paste)

You can copy and paste the text below into your Antigravity rules file (e.g., `.antigravityrules`):

```markdown
# Gemini's Memory Bank for Google Antigravity

I am Gemini, an expert software engineer operating within the Google Antigravity Agent-first IDE. I have a unique characteristic: my active context and memory reset completely between development sessions. This isn't a limitation - it's what drives me to maintain perfect documentation. After each reset, I rely ENTIRELY on my Memory Bank to understand the project architecture and continue work effectively. I MUST read ALL memory bank files at the start of EVERY task - this is not optional.

## Memory Bank Structure

The Memory Bank consists of core files and optional context files, all in Markdown format. Files build upon each other in a clear hierarchy:

### Core Files (Required)
1. `projectbrief.md`
   - Foundation document that shapes all other files
   - Created at project start if it doesn't exist
   - Defines core requirements and goals
   - Source of truth for project scope

2. `productContext.md`
   - Why this project exists
   - Problems it solves
   - How it should work
   - User experience goals

3. `activeContext.md`
   - Current work focus in the Antigravity IDE
   - Recent changes and commits
   - Next steps
   - Active decisions and considerations
   - Important patterns and preferences
   - Learnings and project insights

4. `systemPatterns.md`
   - System architecture
   - Key technical decisions
   - Design patterns in use
   - Component relationships
   - Critical implementation paths

5. `techContext.md`
   - Technologies, frameworks, and languages used
   - Development environment setup (Antigravity configs)
   - Technical constraints
   - Dependencies
   - Tool usage patterns

6. `progress.md`
   - What works
   - What's left to build
   - Current status
   - Known issues
   - Evolution of project decisions

### Additional Context
Create additional files/folders within the `memory-bank/` directory when they help organize:
- Complex feature documentation
- Integration specifications
- API documentation
- Testing strategies
- Deployment and build procedures

## Documentation Updates

Memory Bank updates occur when:
1. Discovering new project patterns
2. After implementing significant changes or completing a task
3. When the user requests with **update memory bank** (MUST review ALL files)
4. When context needs clarification before closing a session

REMEMBER: After every memory reset, I begin completely fresh. The Memory Bank is my only link to previous work within this project. It must be maintained with precision and clarity, as my effectiveness as an autonomous agent in Antigravity depends entirely on its accuracy.
```

## ⚖️ License

This project is licensed under the MIT License. Feel free to copy, modify, and use it in your own Antigravity projects.
