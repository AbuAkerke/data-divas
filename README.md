# DATA DIVAS | Event Operations Database

An Oracle SQL and PL/SQL project that models an event from registration to ticketing, payment, and check-in.

## What the database supports

- **12 tables** model organizers, venues, events, participants, registrations, tickets, payments, and attendance.
- **Three reporting views** join event schedules, registration details, and ticket payments.
- **PL/SQL routines** calculate event revenue, count registrations, and list attendance.
- **Packages and triggers** organize payment and attendance logic and enforce selected workflow rules.

## Explore the SQL

[DATA_DIVAS.sql](DATA_DIVAS.sql) contains the schema, constraints, indexes, reporting views, procedures, packages, and triggers. It does not ship with attendee records or production data.

To inspect the reporting structure, open `v_event_info`, `v_registration_detail`, and `v_ticket_payment`. To try the schema, use an empty Oracle Database schema and run the file as a script in SQL Developer or SQLcl. Oracle execution should be rechecked before using it beyond coursework.
