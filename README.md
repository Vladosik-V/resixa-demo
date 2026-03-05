# Resixa Demo

Public demo and architecture overview of **Resixa** — a modern property management platform for residential buildings and condominium communities.

🌐 Website: https://resixa.com

---

## Overview

Resixa is a full-stack platform designed to help residential buildings manage everyday operations through a single system.

The platform includes tools for staff, residents, and building management, such as package tracking, maintenance requests, announcements, and building services.

---

## Key Features

- Package management with kiosk pickup
- Maintenance request tracking
- Resident announcements and communication
- Parking and pet registry
- Amenity reservations
- Staff task management and alerts

---

## Technology Stack

### Web Platform
- Next.js
- React
- TypeScript

### Mobile Application
- Flutter
- Dart
- CI/CD via Codemagic
- iOS distribution via TestFlight

### Backend
- Node.js
- Fastify
- Prisma

### Infrastructure
- Vercel
- Render
- Cloudflare R2
- Novu (notifications)
- Resend (email)

---

## Architecture

Resixa is built as a modern SaaS platform with separate services for:

- Web application
- Mobile application
- Backend API
- Database layer
- Notification services

The main production repository remains private while this repository provides a high-level overview.

---

## Status

Current stage: **V1 Pilot Development**

Target: **Initial building deployment**
