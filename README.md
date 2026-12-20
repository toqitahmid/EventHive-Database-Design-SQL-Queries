# EventHive Database Design and SQL Queries

EventHive is a relational database design project for managing event organizers, attendees, events, and bookings. It models the event lifecycle from event creation and seat availability through ticket booking and confirmed revenue reporting.

## Entities

| Entity | Description | Constraints |
| --- | --- | --- |
| `users` | Stores account information for people who use EventHive. A user may organize events or attend them. | `id` is the primary key. `name` and `password` are required. `email` is required and should be unique. `role` is an enum that identifies the user's role in the system. |
| `events` | Stores events, including their title, category, schedule, capacity, price, and organizer. | `id` is the primary key. `title`, `category`, `date`, `total_seats`, `available_seats`, `price`, and `organizer_id` are required. `organizer_id` is a foreign key to `users(id)`. `total_seats` and `available_seats` should be non-negative, and `available_seats` should not exceed `total_seats`. `price` should be non-negative. |
| `bookings` | Stores a user's tickets for a specific event and the resulting booking status and price. | `id` is the primary key. `event_id`, `attendee_id`, `ticket_booked`, `total_price`, and `status` are required. `event_id` references `events(id)`; `attendee_id` references `users(id)`. `ticket_booked` should be at least 1, `total_price` should be non-negative, and `status` should use the application's defined enum values. |

### Column Summary

| Entity | Column | Type | Key / constraint |
| --- | --- | --- | --- |
| `users` | `id` | `int` | Primary key |
| `users` | `name` | `varchar` | Required |
| `users` | `email` | `varchar` | Required; unique |
| `users` | `password` | `text` | Required |
| `users` | `role` | `enum` | Required |
| `events` | `id` | `int` | Primary key |
| `events` | `title` | `varchar` | Required |
| `events` | `description` | `text` | Optional |
| `events` | `category` | `varchar` | Required |
| `events` | `date` | `timestamp` | Required |
| `events` | `total_seats` | `int` | Required; non-negative |
| `events` | `available_seats` | `int` | Required; 0 to `total_seats` |
| `events` | `price` | `decimal` | Required; non-negative |
| `events` | `organizer_id` | `int` | Foreign key to `users(id)` |
| `bookings` | `id` | `int` | Primary key |
| `bookings` | `event_id` | `int` | Foreign key to `events(id)` |
| `bookings` | `attendee_id` | `int` | Foreign key to `users(id)` |
| `bookings` | `ticket_booked` | `int` | Required; at least 1 |
| `bookings` | `total_price` | `decimal` | Required; non-negative |
| `bookings` | `status` | `varchar` | Required; application-defined booking status |

## Entity Relationships

| Relationship | Cardinality | Foreign key | Description |
| --- | --- | --- | --- |
| `users` → `events` | One user may organize zero or many events; each event has one organizer. | `events.organizer_id` → `users.id` | An organizer creates and manages events. |
| `users` → `bookings` | One user may make zero or many bookings; each booking belongs to one attendee. | `bookings.attendee_id` → `users.id` | Attendees record ticket purchases through bookings. |
| `events` → `bookings` | One event may have zero or many bookings; each booking is for one event. | `bookings.event_id` → `events.id` | Events receive and track tickets sold by bookings. |

![EventHive entity relationship diagram](https://raw.githubusercontent.com/toqitahmid/EventHive-Database-Design-SQL-Queries/main/README.png)
