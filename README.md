# KhedmaPass

KhedmaPass is an early-stage project for organizing and verifying professional identity information.

The repository currently contains a class diagram that describes a possible domain model for a platform where users maintain professional profiles, document their experience and skills, submit verification requests, and receive notifications. The application code and database implementation have not yet been added.

> **Project status:** Design / pre-development  
> **Current repository contents:** One class-diagram image  
> **Implemented application features:** None yet

## Project idea

The diagram suggests a platform built around a professional "passport" for work-related identity:

- A user owns a professional profile.
- A profile can contain work experiences, skills, and supporting documents.
- Documents may go through a verification workflow.
- Verification requests can be reviewed by an authorized reviewer.
- A passport-like record can summarize or carry the user's verified professional information.
- Audit logs can record important system activity.
- Notifications can inform users about changes or review outcomes.

This is a conceptual description based on the diagram, not a statement that these features are currently implemented.

## Current repository

```text
KhedmaPass/
├── Diagrams/
│   └── Capture d'écran 2026-12-29 094809.png
└── README.md
```

The diagram is the project's current source of design context. It is written largely in French and presents the proposed entities and relationships for KhedmaPass.

## Domain model overview

The class diagram includes the following major areas:

| Area | Purpose |
| --- | --- |
| User | Represents a person using the platform and holds account-level information. |
| Professional profile | Groups a user's public or professional information. |
| Experience | Records employment or work history associated with a profile. |
| Skill | Captures a professional capability and its level. |
| Document | Represents an uploaded file or evidence used for verification. |
| Verification request | Tracks a request to verify profile or document information. |
| Passport | Represents a passport-like professional record or verified identity summary. |
| Audit log | Records significant actions for traceability. |
| Notification | Sends updates to users about account, profile, or verification events. |

The diagram also shows relationships between these areas, including profile ownership, experience and skill association, document submission, verification review, audit tracking, and notifications.

## Class diagram

![KhedmaPass class diagram](<Diagrams/Capture d'écran 2026-12-29 094809.png>)

The diagram is intentionally kept as the current design artifact. It should be updated whenever the domain model changes.

## Development status

There is currently no:

- Application source code
- API or backend implementation
- Frontend implementation
- Database schema or migration
- Dependency manifest
- Build or run configuration
- Automated test suite
- Deployment configuration

Because there is no executable project yet, there are no setup or run commands to provide.

## Planned next steps

A likely development sequence is:

1. Define the product scope and primary user journeys.
2. Confirm the domain model shown in the diagram.
3. Choose the application architecture and technology stack.
4. Add a backend API and persistence layer.
5. Add a frontend or client application.
6. Implement authentication and authorization.
7. Implement document upload and verification workflows.
8. Add audit logging, notifications, and privacy controls.
9. Add automated tests, CI, deployment, and monitoring.

These steps are proposed direction, not a committed roadmap.

## Contributing

Contributions should begin by reviewing the class diagram and agreeing on changes to the domain model.

For a model change:

1. Create a branch from `main`.
2. Update the diagram and keep it readable.
3. Explain the new entity, relationship, or workflow in the pull request.
4. Add implementation code only when the corresponding design is agreed.

When application code is added, this README should also be updated with:

- Required tools and versions
- Installation commands
- Environment variables
- Database setup
- Development and production run commands
- Test and lint commands
- Architecture and API documentation
- Deployment instructions

## License

No license has been declared for this repository. All rights are therefore reserved by the repository owner unless a license is added.

## Repository

- GitHub repository: [`ezraidimariam/Khedma-Pass`](https://github.com/ezraidimariam/Khedma-Pass)
- Default branch: `main`
