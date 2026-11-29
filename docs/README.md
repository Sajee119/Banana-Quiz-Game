# Banana Quiz Assignment Documentation

This folder contains supporting evidence for CIS046-3 Assignment 1:
"Artifact submission (video based on code)." The documents describe code present
in this repository; they do not replace the 10-minute video or source submission.

## Document map

| Document | Purpose |
| --- | --- |
| [Architecture](./architecture.md) | Distributed components, persistence, request paths, and repository structure |
| [Version control](./version-control.md) | Git structure, workflow, history evidence, and change-management reflection |
| [Events](./events.md) | Browser, HTTP, timer, and domain event flow |
| [Interoperability](./interoperability.md) | JSON contracts and integrations with MongoDB, Banana API, OAuth, and SMTP |
| [Virtual identity](./virtual-identity.md) | Accounts, password handling, OTP, sessions, OAuth, 2FA, and revocation |
| [Testing](./testing.md) | Automated checks and repeatable manual acceptance evidence |
| [Submission evidence](./submission-evidence.md) | Assignment checklist and evidence capture |
| [Video script](./video-script.md) | Time-coded recording plan and speaking prompts |
| [References](./references.md) | External services, libraries, standards, and attribution notes |

## Quick evidence links

- [Assignment brief](../ASSIGNMENT_BRIEF.md)
- [Project setup](../README.md)
- [Browser client](../client/src/)
- [Axios API contracts](../client/src/api/client.js)
- [Express application](../server/src/app.js)
- [Authentication routes](../server/src/routes/auth.routes.js)
- [Game routes](../server/src/routes/game.routes.js)
- [Game business logic](../server/src/services/game.service.js)
- [Banana API adapter](../server/src/services/banana.service.js)

Only claim Git workflow, contribution, or implementation details that the
source and Git history prove. Record actual tutor presentation evidence in
[submission-evidence.md](./submission-evidence.md).
