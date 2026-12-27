# CampusFix

An AI-assisted campus issue reporting and resolution portal.

CampusFix helps students report campus problems, lets staff manage assigned issues, and gives administrators a central view of issue progress.

## Project status

**Stage:** Week 1 — project setup and planning  
**Status:** Initial repository structure

## User roles

- **Student:** Submit issues and track their status.
- **Staff:** View assigned issues and update their progress.
- **Admin:** Assign issues to departments and review issue analytics.

## Planned MVP features

- Submit an issue with a category, campus block/location, description, and optional image.
- Role-based dashboards for students, staff, and admins.
- Issue lifecycle: Open → In Progress → Resolved.
- Comments and status-change history.
- Basic summaries by campus building and issue category.

## Planned AI features

- Suggest the department for an issue based on its description.
- Suggest an urgency level.
- Generate weekly issue summaries for administrators.

AI suggestions will be reviewed by users or administrators; they will not replace human decisions.

## Planned technology stack

| Layer | Technology |
|---|---|
| Frontend | React, Tailwind CSS |
| Backend | Node.js, Express |
| Database | MongoDB |
| Authentication | JWT, bcrypt |
| Image storage | Cloudinary |
| AI integration | Gemini API |
| Deployment | Vercel (frontend), Render (backend) |

## Repository structure

```text
CampusFix/
├── frontend/
├── backend/
├── .gitignore
└── README.md
```

## Setup

Development setup instructions will be added when the frontend and backend foundations are created.

## Scope

This is a basic MVP. Real-time chat, push notifications, GPS tracking, and payment features are outside the initial scope.

## License

No license has been selected for this project yet.
