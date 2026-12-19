# MediMinder

## Overview

MediMinder is an application designed to help users who struggle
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
- Knex.js
- node-postgres (pg)

### Authentication
- Supabase Auth

### Version Control
- Git
- GitHub

## Project Architecture

MediMinder follows a full stack architecture with a separate
mobile frontend and backend API, maintained within a single
repository.

The frontend communicates with the Express backend through
a REST API. Medication records are stored in PostgreSQL,
with Knex used to manage database queries and migrations.

Supabase Auth handles user authentication, while the backend
enforces access to individual user records.

Medication notifications are scheduled locally on the user's
device to support reminders without an internet connection.

## Project Structure

```text
mediminder/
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
- [ ] Design database schema
- [ ] Implement database migrations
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

MediMinder is a personal software development project focused
on solving an everyday problem while strengthening my skills
in full stack development, mobile application development,
database design and backend engineering.