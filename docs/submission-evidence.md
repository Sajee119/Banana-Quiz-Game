# Submission Evidence Checklist

Use this page for the final evidence checklist from
[ASSIGNMENT_BRIEF.md](../ASSIGNMENT_BRIEF.md). It does not replace the video or
source-code submission.

## Required deliverables

- [ ] One authentic video, no longer than 10 minutes, with the student's own voice.
- [ ] The video starts with a short demonstration of the working game.
- [ ] The video discusses version control, event-driven programming,
  interoperability, and virtual identity with specific code evidence.
- [ ] The full source code is submitted independently of the video.
- [ ] External code, libraries, services, examples, and AI-generated material
  are acknowledged in source comments or documentation.
- [ ] A Week 8 or earlier tutor presentation is evidenced.

## Week 8 presentation evidence

Complete this entry only if it records an actual meeting:

| Field | Evidence |
| --- | --- |
| Student | |
| Tutor | |
| Date | |
| Format / location | |
| Work demonstrated | |
| Tutor feedback | |
| Follow-up completed | |

Attach a calendar entry, screenshot, email, or tutor sign-off as separate
supporting evidence. Do not add an invented presentation record.

## Code evidence

Capture these items without exposing `.env`, database credentials, OAuth
secrets, passwords, OTP codes, or private account data:

- terminal output or screenshots from `git log --oneline` and branch history;
- successful client `npm run lint` and `npm run build`;
- successful server `npm run lint` and `npm test`;
- working game: puzzle, timer, answer, feedback, and result;
- registration or email-verification flow;
- a protected API response and an unauthenticated rejection;
- Banana API integration evidence or server log;
- MongoDB records demonstrating state changes;
- profile, logout, or session-revocation behavior;
- a failure path: wrong OTP, malformed input, timeout, or duplicate answer.

## Theme traceability

| Theme | Implemented evidence | Video point |
| --- | --- | --- |
| Version control | Git history, branches/merges, component folders | Traceable changes and component organization |
| Event-driven programming | React handlers, timers, HTTP callbacks, routes, persistence | Trace one action from UI to JSON response and back |
| Interoperability | Axios/HTTP, MongoDB, Banana API, Passport, SMTP | Explain a contract and integration trade-off |
| Virtual identity | Account, session cookie, password hashing, OTP, OAuth, 2FA | Explain authentication, authorization, and limitations |

## Final quality gate

- [ ] Screenshots and logs are readable.
- [ ] The video is no longer than 10 minutes.
- [ ] Spoken terms are accurate and tied to code.
- [ ] External code is marked in source comments or attribution documents.
- [ ] Source tree and documentation match the demonstrated application.
- [ ] Deadline and submission package follow the university instructions.
