# EventHive

## Project Overview
EventHive is a postgreSQL database project for an event booking platform. It stores users, events and bookings, and answers practical questions such as which events have never received a booking, which tech events still have seats and how much revenue each popular event has earned.
The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: join, existence checks, filtering and grouping.

## Business rules and Design decisions
* The db has three tables: users, events and bookings.
* Organizers and attendee share one users table, and the `role` column tells them apart.
* One user can book the same event more than once, and one event can be booked by many users.
* Roles and booking statuses use CHECK constraints instead of ENUM types, so the allowed values are easy to change later.
* A booking keeps its total price as it was at the time of booking. A later change to an event's ticket price does not change old bookings.
* The number of available seats of an event always stays between zero and the total number of seats.
* A cancelled booking is kept as history, but it is not counted in ticket sales or revenue.
* Money is stored as `NUMERIC(10, 2)`, so anounts are exact to two decimal places.
* Dates and times use `TIMESTAMPTZ`, so events are compared correctly across time zones.
* passwords are ment to be stored as hashes, never as plain text.
* Every table has `created_at` and `updated_at` timestamps that fill in automatically when a row is created.

## DB Tables

### Users Table:
Stores the people who use the platform, both attendee and organizers.

Attributes:
* id (primary key, auto generated)
* name (required)
* email (unique, required)
* password (required, hashed)
* role ('attendee' or 'organizer', default 'attendee')
* created_at, updated_at

### Events Table:
Stores the events created by organizers.

Attributes:
* id (primary key, auto generated)
* title (required, not unique because different events can share a title)
* description (required)
* category (required)
* date (required, date and time with time zone)
* location (required)
* total_seats (greater than 0)
* available_seats (between 0 and total_seats)
* price (0 or more, two decimal places)
* organizer_id (foreign key referencing users)
* created_at, updated_at

### Bookings Table:
Stores every time a user books tickets for an event. It links users and events.

Attributes:
* id (primary key, auto generated)
* event_id (foreign key referencing events)
* attendee_id (foreign key referencing users)
* tickets_booked (at least 1)
* status ('confirmed' or 'cancelled', default 'confirmed')
* created_at, updated_at

## Table relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User -> Events | 1:N | N:1 | An organizer can run zero or more events. Each event belongs to one organizer. |
| User -> Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event -> Bookings | 1:N | N:1 | An event can make zero or more bookings. Each booking belongs to one event. |
| Users <-> Events | M:N | M:N | A user can attend many events and an event can have many attendees. The bookings table sits in the middle and hold the extra data such as ticket quantity, total price and status. |

## ERD
[EventHive ERD design](https://drawsql.app/teams/ayesha-noor-2/diagrams/event-hive-erd-design)

## queries.sql explanation

All four queries are written in the [queries.sql](./queries.sql) file, in order and each one is labelled with a comment.

### QUERY-1 (INNER JOIN)

**REQUIREMENTS:** Show every booking with the attendee's name and the event's title, odered by booking ID from lowest to highest.

**EXPLANATION:** 
- The bookings table is joined to users through attendee_id and to events through event_id, both with INNER JOIN.
- Every booking has a valid user and a valid event because of the requires foreign keys, so no booking is lost.
- Confirmed and cancelled booking both appear, and ORDER BY booking id gives the required order.

### QUERY-2 (NOT EXISTS)

**REQUIREMENTS:** Find events that have never received a booking.
**EXPLANATION:**
- For each event, the inner SELECT looks for any row in bookings that points to it.
- NOT EXISTS keeps the event only when that search finds nothing.
- An event whose only bookings were cancelled still has booking history, so it is not listed.

### QUERY-3 (WHERE)

**REQUIREMENTS:** List tech events that still have at least one available seat and start on or after 1 february 2027 at 09:00 in Dhaka.

**EXPLANATION:** 
- Three cinditions are joined with AND (the category is tech, available_seats is atleast 1, the date is on or after 2027-02-01 09:00:00+06).
- A later tech event with no seats left is filtered out.
- The result is sorted by start time, then by event_id.

### QUERY-4 (GROUP BY and HAVING)

**REQUIREMENTS:** Find events with more than two confirmed bookings and show how many confirmed bookings eech has, the tickets sold and the revenue earned.

**EXPLANATION:** 
- WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.
- GROUP BY event id and title makes one group per event, which keeps two events with the same title separate.
- COUNT gives the number of confirmed bookings, and SUM give the tickets sold and revenue.
- HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after they are formed.
- The result is sorted by revenue (highest first), then by event_id.

## Key Features

* Three table design with proper keys and constraints
* Price snapshot stored at booking time
* Booking history kept event after a cancellation
* Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM
* Queries tested in postgreSQL against a small sample dataset (5 users, 7 events, 15 bookings)

## Viva Video
[question-1]()

## Conclusion
EventHive shows how an event booking platform can be modelled with three related tables and queried with joins, existence checks, filters and group reports.
