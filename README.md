# EventHive Database Design and SQL Queries

EventHive is a relational database design project for managing event organizers, attendees, events, and bookings. It models the event lifecycle from event creation and seat availability through ticket booking and confirmed revenue reporting.

## Live Demo

[View the EventHive demo](https://ssr.delowarhusain.com)

## Entity Relationship Diagram

[View the EventHive ERD](https://drawsql.app/teams/toqi/diagrams/eventhive)

## Entities

| Entity | Description |
| --- | --- | 
| `users` | Stores account information for people who use EventHive. A user may organize events or attend them. | 
| `events` | Stores events, including their title, category, schedule, capacity, price, and organizer. | 
| `bookings` | Stores a user's tickets for a specific event and the resulting booking status and price. |

### Column Summary

#### `users`
| Column | Type | Key / constraint |
| --- | --- | --- |
| `id` | `int` | Primary key |
| `name` | `varchar` | Required |
| `email` | `varchar` | Required; unique |
| `password` | `text` | Required |
| `role` | `enum` | Required |
#### `events`
| Column | Type | Key / constraint |
| --- | --- | --- |
| `id` | `int` | Primary key |
| `title` | `varchar` | Required |
| `description` | `text` | Optional |
| `category` | `varchar` | Required |
| `date` | `timestamp` | Required |
| `total_seats` | `int` | Required; non-negative |
| `available_seats` | `int` | Required; 0 to `total_seats` |
| `price` | `decimal` | Required; non-negative |
| `organizer_id` | `int` | Foreign key to `users(id)` |
#### `bookings`
| Column | Type | Key / constraint |
| --- | --- | --- |
| `id` | `int` | Primary key |
| `event_id` | `int` | Foreign key to `events(id)` |
| `attendee_id` | `int` | Foreign key to `users(id)` |
| `ticket_booked` | `int` | Required; at least 1 |
| `total_price` | `decimal` | Required; non-negative |
| `status` | `varchar` | Required; application-defined booking status |

## Entity Relationships

| Relationship | Cardinality | Foreign key | Description |
| --- | --- | --- | --- |
| `users` → `events` | One user may organize zero or many events; each event has one organizer. | `events.organizer_id` → `users.id` | An organizer creates and manages events. |
| `users` → `bookings` | One user may make zero or many bookings; each booking belongs to one attendee. | `bookings.attendee_id` → `users.id` | Attendees record ticket purchases through bookings. |
| `events` → `bookings` | One event may have zero or many bookings; each booking is for one event. | `bookings.event_id` → `events.id` | Events receive and track tickets sold by bookings. |

## Queries

### 1. Booking details

Returns every booking with its attendee and event information.

- **Fields:** Booking ID, attendee name, event ID, event title, tickets booked, total price, and status
- **Joins:** Bookings with their events and attendees
- **Sort:** Booking ID, ascending

### 2. Events without bookings

Finds events that have no matching booking records, regardless of booking status.

- **Fields:** Event ID, title, and category
- **Logic:** Excludes events with a matching row in `bookings` using `NOT EXISTS`
- **Sort:** Event ID, ascending

### 3. Upcoming tech events with available seats

Finds tech events with more than one available seat, scheduled on or after 1 February 2027 at 09:00.

- **Fields:** Event ID, title, available seats, and price
- **Sort:** Event date, earliest first; then event ID, ascending

### 4. Ticket sales and revenue for popular events

Summarizes confirmed bookings for each event. Only events with at least three confirmed bookings are included.

- **Fields:** Event ID, title, number of confirmed bookings, tickets sold, and revenue
- **Sort:** Revenue, highest first; then event ID, ascending