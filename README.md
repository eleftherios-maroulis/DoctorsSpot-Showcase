**English | [Ελληνικά](README.el.md)**

# DoctorsSpot

**Clinic management for independent doctors and their teams**

I developed DoctorsSpot independently to connect the work that happens before, during and after a patient visit. Reception can book a follow-up, the doctor can open the patient’s history from the appointment, and the team can see whether a reminder reached the patient.

**React 19 · JavaScript · Supabase · PostgreSQL · Playwright**  
Active development · English and Greek · Desktop and mobile

[View the 24-second tour](video/clinic-tour.mp4) · [Screenshots](#screenshots) · [Feature inventory](#feature-inventory) · [Architecture](#architecture) · [Verification](#verification)

![DoctorsSpot dashboard showing the daily schedule, seven-day appointment trends, quick actions and monthly calendar](screenshots/dashboard.png)

*The dashboard keeps the next appointment, the day’s workload and the weekly trend in view. All people, contact details and clinic records in this showcase are synthetic.*

## Clinic workflows

### Single-doctor practice

A doctor sets working days, hours and appointment length, then blocks unavailable slots. When a patient calls, the doctor can find the existing record, check previous visits and book a follow-up. At the end of the visit, the doctor can update its status, save notes and print a copy or export a PDF.

### Shared clinic and multi-doctor teams

An administrator can invite another doctor, a receptionist or an assistant into the clinic. Each person signs in separately. The administrator chooses which sections each member can open. For example, an assistant can work with **Patients** and **Appointments** while the administrator retains control of **Users** and **Settings**.

The current scheduling model uses **one shared clinic calendar**. Multiple doctors can participate as team members. Individual doctor calendars, assignment at booking and separate availability checks for each practitioner are planned extensions.

## Demonstration video

**[Open or download the clinic tour · MP4 · 24 seconds](video/clinic-tour.mp4)**

This silent, captioned walkthrough uses stills from the application running locally with simulated services. It follows one sample visit and then shows how the clinic manages access and availability.

| Time | What to look for |
| --- | --- |
| 00:00 | Today’s schedule and appointment trends |
| 00:04 | The next visit on the patient record |
| 00:08 | The same follow-up in the dark theme |
| 00:12 | Section permissions for an assistant |
| 00:16 | Working hours, reminders and delivery alerts |
| 00:20 | English and Greek layouts on a phone |

## Screenshots

### From patient record to appointment

| [Patient record](screenshots/patient.png) | [Appointment details](screenshots/visit.png) |
| --- | --- |
| ![Patient profile with communication and booking actions above the next visit](screenshots/patient.png) | ![Dark appointment view with patient link, fee, status and notes](screenshots/visit.png) |
| Start a booking or review communications from the record. | Review the visit and return directly to the patient’s file. |

### Clinic administration

| [Role and permissions](screenshots/permissions.png) | [Clinic settings](screenshots/settings.png) |
| --- | --- |
| ![Assistant role with Patients and Appointments selected](screenshots/permissions.png) | ![Settings for appointment availability, working hours, email and SMS](screenshots/settings.png) |
| Assign access independently of the team member’s job title. | Set availability and choose notification channels. |

### Mobile layouts

| Dashboard · EN | Appointment · EL | Team · EN |
| --- | --- | --- |
| [![Dark dashboard with stacked metrics](screenshots/mobile-dashboard.png)](screenshots/mobile-dashboard.png) | [![Greek appointment details in a single column](screenshots/mobile-visit.png)](screenshots/mobile-visit.png) | [![Team member cards with roles and activity status](screenshots/mobile-team.png)](screenshots/mobile-team.png) |

## Feature inventory

| Area | Capabilities in the reviewed version |
| --- | --- |
| Dashboard and navigation | Active patient counts, today’s visits, upcoming appointments, status summaries, trend charts, monthly calendar, global search, quick creation actions and in-app notices. |
| Patient management | Create, search, edit and archive records. Track contact information, national health identifier, address and insurance. Review the next appointment, filter visit history and open communication records. |
| Booking | Create or reschedule visits, select a date and time, and record visit type, location, fee and notes. Search, sort, filter and page through appointments. |
| Visit lifecycle | Track scheduled, completed, cancelled and missed visits. Review past appointments awaiting a status update. Cancel selected bookings together. |
| Availability | Enable or pause bookings, configure working days and hours, set slot duration and block individual times by date. |
| Notes and files | Edit formatted patient descriptions and appointment notes, attach and download files, print documents and export notes to PDF. |
| Recovery | Review deleted patients and appointments in Trash. Restore records individually or in bulk, review linked patient restoration and confirm permanent deletion. |
| Team administration | Invite members, accept invitations, resend or revoke pending invitations, edit roles and permissions, change membership status and remove members. Review team activity and last sign-in. |
| Clinic access | Switch between available clinics. Manage Doctor, Reception, Assistant and Admin roles with section-level access to Appointments, Patients, Users, Settings and Trash. |
| Authentication | Email and password sign-up, email confirmation, sign-in, Google sign-in flow, remembered sessions, password recovery, invitation onboarding and sign-out. |
| Account management | Edit profile information, specialty, contact details, profile notes and credentials. Submit an account deletion request and see its pending state. The account stays active while the request is pending. |
| Interface | Switch between English and Greek and between light and dark themes. Wide tables adapt to compact lists and cards. Detail views support resizable panels where space permits. |

### Email, SMS and delivery monitoring

The clinic can enable email and SMS separately and turn on reminders one hour before a visit. Appointment workflows support confirmations, changes to the scheduled time and cancellations.

Delivery history gives staff a way to investigate a missed message. Staff can review failures from the patient record or notification area, resolve outstanding items and retry eligible messages. SMS retries require confirmation of potential charges. The clinic can also configure delivery failure alerts.

### Live Demo

The optional **Try Live Demo** flow opens a temporary sample clinic through an anonymous session. Visitors can explore records, try simulated team invitations, preview appointment emails and simulate SMS delivery. The interface describes cleanup on sign-out or after 24 hours. Creating a regular account starts separately, without importing demo records.

This showcase provides an offline visual tour. Public demo availability, automatic cleanup and live message delivery were outside the local verification scope.

## Architecture

DoctorsSpot is a React single-page application. Each feature groups its views and interaction logic around a clinic task. A service layer handles data access, while Supabase provides identity, persistence, file storage and server-side functions.

| Layer | Technologies | Responsibility |
| --- | --- | --- |
| Application | React 19, JavaScript, React Router, Vite | Routing, onboarding, clinic selection and permission-aware navigation |
| Interaction | React Hook Form, TanStack Table, styled-components, React DayPicker, Recharts | Forms, responsive lists, calendars, themes and dashboard charts |
| Documents | Tiptap, pdfmake | Rich-text editing, printable documents and PDF output |
| Data and events | TanStack Query, Supabase Realtime | Cached server data, updates after edits and communication status changes |
| Backend | Supabase Auth, PostgreSQL, Storage, Edge Functions | Accounts, clinic-scoped records, attachments and notification processing |
| Quality | Node.js test runner, Playwright | Logic tests and repeatable browser scenarios using synthetic fixtures |

### Engineering decisions

- **Separate roles from permissions.** A role describes a person’s position. Section permissions describe their work in a particular clinic. The interface uses the active membership to guide navigation, and backend access policies govern data operations.
- **Keep delivery state separate from visit state.** A scheduled appointment can have a failed reminder. Keeping both states visible lets staff address the message without recreating the booking.
- **Preserve context during recovery.** An appointment may refer to an archived patient. The restore workflow checks related records so the user can review the impact before proceeding.

## Verification

Verification performed in December 2026. These results apply to the reviewed local build and its synthetic test environment.

| Check | Result and scope |
| --- | --- |
| Vite build | **Passed** with a warning about minified chunks over 500 kB. |
| Offline Node.js tests | **220 passed**, zero failed or skipped in the offline selection. Coverage includes appointment timing, patient identity, attachments, communication history, authentication, invitations and demo behavior. |
| Browser review | Captured the interface in Chrome with Playwright at **1440 × 900** and **390 × 844**. Reviewed English and Greek screens, both themes and the role editor. This was a targeted visual review. |
| Integration limits | The broader Node.js run had three failures. Two reminder checks lacked a running local service, and the storage test file required a separate local fixture. These two files were excluded from the offline run. |

## Development status

DoctorsSpot is an independently developed healthcare management application under active development. This portfolio documents a specific revision. It makes no claim of production readiness or regulatory compliance.

Priorities for further work include practitioner-specific scheduling, account data export, smaller frontend bundles and broader integration testing with isolated services. Public demo activation and real email and SMS delivery require separate validation.

Future development includes personalized professional websites for doctors, each with its own domain and direct integration with the DoctorsSpot application. Patients will be able to explore their doctor's services and submit appointment requests through the doctor's own website.

This repository contains documentation and synthetic media only. The application source and deployment configuration remain private.
