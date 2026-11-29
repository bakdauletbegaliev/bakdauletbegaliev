![Bakdaulet Begaliev · Frontend developer](assets/profile-banner.png)

# Bakdaulet Begaliev

I build web applications with React and TypeScript. I like working on the details that make an interface dependable, from preserving a draft between visits to keeping one user's records private.

## Selected projects

| Project                                                | What you can explore                                                                            | Stack                                 |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------- |
| [AI Translate Studio](projects/ai-translate-studio.md) | A translation desk with tone controls, a server-side AI integration, and local history.         | Next.js, TypeScript, OpenAI API       |
| [BugFlow](projects/bugflow.md)                         | A four-stage issue board with keyboard-accessible editing and private, synchronized workspaces. | React, Vite, Firebase                 |
| [Developer Portfolio](projects/developer-portfolio.md) | A responsive portfolio with implementation notes and walkthroughs for both applications.        | Next.js App Router, React, TypeScript |

## Engineering details

- **State that survives a refresh.** The translation desk restores previous language pairs and drafts. BugFlow keeps its local board between sessions.
- **A clear data boundary.** Translation credentials stay on the server. Firestore rules scope reads and writes to the signed-in owner.
- **A working first run.** Each application includes an offline preview alongside the source code.

[Find my repositories on GitHub](https://github.com/bakdauletbegaliev?tab=repositories)
