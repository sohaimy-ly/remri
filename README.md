# Remri

## Overview

Remri is an application designed to help users who struggle
to remember to take their medications or keep track of them.
The application aims to simplify everyday medication management
through medication tracking, reminders and supply management.

## MVP Features

### Medication Management
- Add, edit and remove medications.
- Record medication name, strength, dosage and frequency.
- View a list of medications.

### Medication Reminders
- Set medication schedules and reminder times.
- Receive notifications when medication is due.
- View upcoming scheduled doses.

### Medication Tracking
- Mark scheduled doses as taken.

### User Authentication
- Register and log into a personal account.
- Securely access personal medication records.

## Future Features

### Version 2
- Track remaining medication quantities.
- Receive reminders when medication supplies are running low.
- Update medication quantities when refilled.
- View medication intake history.
- View missed doses.

### Version 3
- Notify a nominated caregiver when medication has not been
  marked as taken, with appropriate consent.
- Scan prescriptions to automatically populate medication
  details for the user to review and confirm.
- Support offline data access and synchronisation.

## Technology Stack

### Frontend
- React Native
- Expo
- TypeScript
- Expo Notifications

### Backend
- Node.js
- Express.js
- TypeScript

### Database
- PostgreSQL
- SQL
- node-postgres (pg)

### Authentication
- Supabase Auth

### Version Control
- Git
- GitHub

## Project Architecture

Remri follows a full stack architecture with a separate
mobile frontend and backend API, maintained within a single
repository.

The frontend communicates with the Express backend through
a REST API. Medication records will be stored in PostgreSQL,
with node-postgres used to establish database connections
and execute SQL queries.

Database queries and schema definitions will be written
directly in SQL without the use of an ORM or query builder.
Parameterised queries will be used to help prevent SQL
injection.

Supabase Auth will handle user authentication, while the
backend will enforce access to individual user records.

Medication notifications will be scheduled locally on the
user's device to support reminders without an internet
connection.

## Project Structure

```text
remri/
├── client/       # React Native mobile application
├── server/       # Express backend API
├── .gitignore
└── README.md
```

## Development Roadmap

- [x] Define project requirements
- [x] Define MVP features
- [x] Initialise Git repository
- [x] Select technology stack
- [x] Set up project structure
- [ ] Configure backend environment
- [ ] Configure PostgreSQL database connection
- [ ] Design database schema
- [ ] Write SQL migration scripts
- [ ] Implement database queries
- [ ] Develop medication API
- [ ] Configure React Native application
- [ ] Develop user interface
- [ ] Integrate authentication
- [ ] Implement medication reminders
- [ ] Implement medication tracking
- [ ] Testing and debugging
- [ ] Security and privacy review
- [ ] Deployment

## Project Status

Currently in early development.

## About This Project

Remri is a personal software development project focused
on solving an everyday problem while strengthening my skills
in full stack development, mobile application development,
database design and backend engineering.

One of my learning objectives is to develop a stronger
understanding of relational databases and SQL by writing
database queries directly rather than relying on an ORM
or query builder.