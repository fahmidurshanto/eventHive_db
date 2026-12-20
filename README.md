# EventHive — Event Ticket Booking Database

EventHive is a PostgreSQL database project for a community event platform. Organizers create events with a fixed number of seats, and attendees book tickets for those events. One booking can cover several tickets, and a cancelled booking gives its seats back.

This repository contains the database design (ERD) and four SQL report queries in `queries.sql`: the full booking history, events that were never booked, available tech events, and a ticket sales and revenue report.

---

## Design Considerations

- The database has three tables: `users`, `events` and `bookings`.
- The same person can be an organizer of one event and an attendee of another, so both roles live in one `users` table with a `role` column.
- Roles and booking statuses use `CHECK` constraints instead of ENUM types, so the allowed values are easy to see and change later.
- Money is stored as `NUMERIC(10, 2)`, so prices and totals keep exactly two decimal places and never suffer floating point rounding.
- Event dates use `TIMESTAMPTZ`, so a start time is stored with its timezone and can be compared correctly from anywhere.
- A booking keeps its `total_price` as it was at booking time. If the organizer changes the ticket price later, earlier bookings keep their original totals.
- `available_seats` always stays between zero and `total_seats`, enforced by a `CHECK` constraint.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically, and `updated_at` is refreshed whenever a row changes.
- SQL keywords are written in UPPERCASE and every table has a short alias to keep the queries readable.

---

## Database Tables

### Users Table
Stores every account on the platform, both attendees and organizers.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password (required, stored as a hash)
- role (attendee or organizer, default attendee)
- created_at, updated_at

---

### Events Table
Stores the events that organizers publish. Different events can share the same title, so the title is not unique.

Attributes:
- id (Primary Key, auto-generated)
- title (required)
- description (required)
- category (required)
- date (required, date and time with timezone)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)
- created_at, updated_at

---

### Bookings Table
Stores every ticket booking. It links one user to one event, and a user can book the same event more than once.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (greater than 0)
- total_price (0 or more, fixed at booking time)
- status (confirmed or cancelled, default confirmed)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event belongs to exactly one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to exactly one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for exactly one event. |
| Users ↔ Events | M:N | M:N | Attendance is many-to-many: a user can attend many events, and an event can have many attendees. The `bookings` table sits in the middle and holds the extra data such as tickets booked, total price and status. The organizer relationship is separate from attendance. |

---

## Business Rules

- An event starts with all of its seats available, and its capacity must be positive.
- A confirmed booking reduces `available_seats` by the number of tickets booked. A booking is rejected if there are not enough seats left.
- Cancelling a booking restores its seats and keeps the record in the booking history. Cancelled bookings are excluded from ticket sales and revenue.
- The booking total equals the tickets booked multiplied by the ticket price at the time of booking.
- Both attendees and organizers can book tickets, but an organizer can only book tickets for events run by someone else.
- All fields are required, and every table has an `id` primary key with automatic timestamps.

---

## ERD

[EventHive ERD on diagrams.net](https://app.diagrams.net/?lightbox=1#R7VptU%2BM4DP41%2BXiQlzYNH0MJC7OlsLTc3twXxiRu4iGJe45LYX%2F9SY7T5oXSUtg9bgemM01kWZYt5XmkFMMZZo9fBJknFzyiqWGb0aPhnBi2bdmmCV8oeSolXiWIBYu00lowYT%2BoFlZqCxbRoqEoOU8lmzeFIc9zGsqGjAjBl021GU%2Bbq85JTDuCSUjSrvQ7i2RSSu3VvnDgjLI4qZZ2e3okI5W2FhQJifiyJnICwxkKzmV5lT0OaYqnVx0MKh1uGFv5JWgud1DX%2Bg8kXeidLQoqCsP0jcA2jnqGZ35efMQL04cYYmy3fCbB9bk%2F2jR69RUM5SSjLxv5078envnXhu3Z%2Fb5hH5XS8Rgm04ywdJ%2Bp9hC%2Bb76BiTkpiiUX0Wsmw7eXkCKhEYpNX%2FB09z2YK1M1V06CU%2F9mNFVC17CdR3tgOMdESppHlNZl%2BHDscPLlZ3gWDL%2FCt3bwXPu%2BdQ30aX3LRUxyAEHR1MGdh4ISSaNbIuvLTs8vgsnUv7ia%2Fv3CTseX35UvaGcxj97BTolo8qnCScEXsDVEGws8XiZM0smchDi6BGYAWSKzVA%2BTlMU5XKd0Bth1%2FECFZAC5vhZLjvoznstTkrEUmWPIF4LhqZhjutSDmiysPtwXsBbL45EyeGL11qIpGjsBOoFJLE2HPOVCuezM1B9qSsHvaW3E7rsOvVuNVMBvq1goGAWP6eNGJLZW6A68SHlGpXgCFT3B1XygGdEa6Pvlml9cT8uSGrU4A0%2Fzmua0eGW6wv1DDfwbSMDukAB9AKc%2FWeC3YYGduUAyuQ1It%2BJyzhFCFjn7B9JJYQuUaqFgc8l43rI0Df6avryWYpkQoCnm6mnZ4pBlmk2CQlTb5XA2IJ3ppxxW73q%2BCzlKLkl6WwBAF61J5%2BNp8CW43rRjha8VdQDmx1JhjIkRJw%2FAuOQupSvDrzFmHhwor5B3BQu3H8345gLSZqiOFkzZ5Q43%2BojwodxcUdZtM0V3cfYUTf5R27cqSg%2FA0Ca%2Be1%2FW%2B%2BS%2BDveZ%2FSPXPfpZ3Gf19mW%2FvvNW9nM67HfH%2BT0c0yf%2F%2FU78twP5qarndoPFvXCrrKNK4Nqdp%2BFzOVYgMwqmAaKsPxn6JwGCv%2B4V3hlUAWvuqSxuMfOxpXoLP5Wk1yGXfXmkkEQuindv7EKez5jIcLN7dnY1r1c%2BPtfePb9Ss78LSR4CLLV1jl7iu3cku0%2Bmq41ER4OB6f4sphu0iM7zdiS6Xv%2BtRNfrEJ1Vhroq1fRTNq6lhgcR81FwqAYc33ou%2FjSK6UTfciETHvOcpMFaetzMkFo2vKbJbsdd3etl0RYgo4%2FvduE25zlVNoiQLVnpPbr8cghhh5B3IW2%2BKQWDMZX1xrkbakFT6BgemvafCVs5FdwjTzWFOWfYe68tX6GgVitZZjOF7J5Xf8W7Td01a%2BqH5epV%2Bqw2sUs%2B9TflU0buP0YuDUKHoOL%2FIZec%2FyKXeq3c8Jq%2FFrS0O9hV135LJrmbMknQkMLmP0QyRaHt2u7HSyb7oyST5b0qm6xe7yel06CTTseLguW0wDwSi5RWnR3wrI%2BavqqqsQZDM6h1obNLJpAgcQJXVVN40Jo7XJd3lY466WgRqrxtv66pVZm66qtmFJILNUW%2F18Hq657SOYoShqNP7cWbtfaMPSo3VH239kWyjLYnXq5%2FUEA3yld2OAXLgWVetS7taY0KUtAZ%2BKt%2BgjG5nqLSLExIHsOSv6ZMrB48d%2F9K8K5WcPyySrD9xsNyupVg332mErSr52bvStDrPCABRvsMocE2dcChw7bNIJdMotPXCjp4XiRsjl0BI7EgWQnFV7yQsaCTbyOFwaqDIXBIV6qjU53clWAZUbv%2FSp9q%2FWg5egqJj2GtjZYvk9Xo%2BFJ1Hzej0epHw2roZnz%2B7SboJBoERb4qmzIWRYoOagmlsL6N5O8f92eivv73iHrYvddF%2FXD9HwSHjX%2FDcIJ%2FAQ%3D%3D)

![EventHive ERD](erd.png)

---

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

---

### Query 1: Booking History (INNER JOIN)
Requirement:
Show every booking with the attendee's name and the event title, including cancelled bookings, ordered by booking ID.

Explanation:
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both with `INNER JOIN`. Every booking has a valid attendee and a valid event because of the foreign keys, so no booking is lost in the join. There is no status filter, so confirmed and cancelled bookings both appear, and `ORDER BY` booking ID gives the required order. The attendee is simply the user who made the booking, which is why an organizer who booked someone else's event also shows up by name.

---

### Query 2: Events With No Booking History (NOT EXISTS)
Requirement:
Find events that have never received a booking, ordered by event ID.

Explanation:
`NOT EXISTS` checks, for each event, whether any row in `bookings` points at it. If no booking row exists at all, the event is returned. This is about booking history, not about seats: an event whose bookings were all cancelled still has booking rows, so it is correctly left out, even though all of its seats are available again.

---

### Query 3: Available Tech Events (WHERE, AND, ORDER BY)
Requirement:
Find tech events that still have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka, sorted by start time and then event ID.

Explanation:
Three conditions are combined with `AND`: the category must be `tech`, `available_seats` must be greater than zero, and the event date must be on or after the fixed cutoff `2027-02-01 09:00:00+06`. The cutoff is written as a fixed value instead of the current time, so the result is the same whenever the query runs, and an event starting exactly at the cutoff is included because of `>=`. Sorting by date first and event ID second keeps the order stable when two events start at the same time.

---

### Query 4: Ticket Sales and Revenue (GROUP BY, HAVING, COUNT, SUM)
Requirement:
For events with more than two confirmed bookings, show the number of confirmed bookings, total tickets sold and revenue, highest revenue first.

Explanation:
`WHERE` first removes cancelled bookings, so only confirmed bookings are counted. `GROUP BY` then groups the remaining bookings by event ID and title — grouping by ID as well as title keeps two different events that share a title separate. `COUNT` gives the number of confirmed bookings, and `SUM` gives the tickets sold and the revenue from the stored booking totals, so old bookings keep their original price even after a price change. `HAVING COUNT(*) > 2` filters the groups after grouping, keeping only events with more than two confirmed bookings. Finally the result is ordered by revenue descending, with the smaller event ID first when revenues are equal.
