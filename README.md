# Electronic Staff Evaluation System — Backend
A scalable and secure backend service for the Electronic Staff Evaluation System, built with NestJS, Prisma ORM, and PostgreSQL. This API powers staff evaluations, user management, analytics, and reporting with a clean architecture and production-ready tooling.

## Overview
This backend handles all core business logic for the Electronic Staff Evaluation System, including authentication, evaluation workflows, data validation, and reporting. It is designed with modular architecture, strong typing, and database efficiency in mind.

## Features

- **Authentication & Authorization**
  - JWT-based authentication
  - Role-based access control (Admin, Student, Staff)

- **User Management**
  - Create and manage users
  - Assign roles and permissions

- **Staff Management**
  - CRUD operations for staff profiles
  - Department/course associations

- **Evaluation System**
  - Dynamic evaluation forms
  - Rating and feedback submission
  - Duplicate submission prevention

- **Evaluation Sessions**
  - Time-bound evaluation periods (e.g., semesters)
  - Control when evaluations are open/closed

- **Analytics & Reporting**
  - Aggregated scores
  - Performance metrics
  - Evaluation summaries

- **Database Layer (Prisma)**
  - Type-safe queries
  - Optimized relations and indexing

- **Containerization**
  - Docker support for consistent environments

## Tech Stack
- **Framework:** NestJS  
- **ORM:** Prisma  
- **Database:** PostgreSQL  
- **Containerization:** Docker  
- **Authentication:** JWT  
