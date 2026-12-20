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

[EventHive ERD on diagrams.net](https://app.diagrams.net/?lightbox=1&title=EventHive%20ERD#R7Z1td6I4G8c%2FjefuvNieEB59aa3dmbO2M9uHnd37TU%2BUqNyD4Aas7X76TQIoSnTU4sPdXHPmWAghhOSfi18CudIw2%2BPXXxmZjG5jn4YNjPzXhnndwNiwEOJ%2FRMhbFtK084AhC%2Fw80iLgIfiH5oFFtGng02QpYhrHYRpMlgP7cRTRfroURhiLZ8vRBnG4fNUJGdJKwEOfhNXQ74GfjvJQG6PFgc80GI7ySzet%2FMCYFJHzgGRE%2FHhWCjI7DbPN4jjNtsavbRqKwivKJTvvZs3RecYYjdJtTkiDlN%2BUPOmFhNP8%2FhrYCfnpVz2Rw%2FQtv23n76nI1tUgjtJfElkpLX4tXqtX%2FTiMGd9tYBMNDBcTHrY4gW8Nxd%2FOC8%2FV5%2BCFXxA1OrjhoUbT4tudiGfjjW%2Fc05CkQRwlo2DCd68DMmRkzLcuvsVJOmT04ffupyJz%2FKZ6RcrzDLPVkGRCop%2FehYFX78JybdtpKu%2Fi228i%2ByIp9I0FY8JEzn%2Bj4pdHIeMJjxP1EvGn4bYrQRjdLBK4iRmXSbRjAk%2B%2FzxN4ioK%2Fp3TrM%2B%2Fu5mfefX0Uv0%2Fd7tZnc13O%2FpPIbIsS4eWEDNn0%2BA%2B6vLwr1UxW7EVV4KUawCl9FeGjdBzyAEPUUsriH7Sdlf91FEdU1FAQhitBJBSlZV6HdCBSeKEsDXizbOXB48D3xUWuZqMgpQ8T0hdXnHEjxMNYPI18KnSP8uq%2FIeMgFCboMw1fqEhpnluRMn1d26iMeVPlNo7GY5pKFeQnOHnjzq2bme%2FOFqbCK9r%2FqGQlitNIbp2G84QXDZhv5G2Y76KWskn3wudpQllSadal0FJtcBM0EZsp6cmyS1LC0tzmmo5sFlFKgoiyvLJ4MwnJJAlk9CxkFIR%2Bl7zF07RIqNjjtfhK%2FfvM5BqyGmZdnlixK%2BrhIc%2BMUarhPi9rccUrRkUj7ZIkzWOUZFNWCG%2B0hm9R38sTLYUP5L%2BKzMQZ1EJkcaQw5rjIWFYKhr1JMAtdyfyzfn6WcxAxGbiqJkelJmzieuX0zJDiQbFJTPfiyXY1ilnwj5BQmDe9ssDk%2FiwYhyTiT0zirwRdxRIRULWu53W6rEYR02fx5JGwIU3zgEkcRKksBfuK%2F%2Be30UaXdsPm6bT5vrHY5%2F9FdMbVE3FJcNWLNCgX34wKAV6l8SRPNDNBcpPlpS62e3GaxmOlWeO5pph6A7Qs4q00stSoq1opLI2zpTa82qXx3K%2BqQzwp1%2BiD31sakPCe0xmJhtLu5LBGFhWpeAAoy39e5quVEfNSHYSSr0b80UCjFfOxrklXjFDZGBhVA9OzbBM1FdZst7rNW9haU1Bt%2BZa1W%2BXmSS%2BKfefUSMhLJCIpb5rc7CUVxcxzvZ%2BIjIqIeLz%2FbxHlrMKJqB9Ew252RW9FVFghnhWRlcC6TlEVlV7SgWGhOmW1VXIH1hWu6Oqhc%2F%2Bl1f2I2nLWaGueUjuesoDbNY7%2FdFYVmmlahm3XLjTDUyitgJSalLZNcgdWmllRWrmn9fHVprBcpc50nYIyjSrumKjWJ%2BJWyR1SUMYZITcdDBxA7hXkdqxTIbehQm5NgNuxXMvr7WFRDK0B21ABdkTGFBD7fYht6I7Yhgqx%2F2jdtz%2B37i%2BwbX8C0K4RtA3tQdtQgvYdAHadQtIBsDGMaZ83YDfxqQAbqwBbvHvVArHRwHUcWsOYNtYaubEKuemYBCEw9%2FuYG%2BvO3BiY%2B4jMjbVnbryOudv5N0nA3vUJSgf2NmFw%2B7zZe%2FuPjWqHbxNGt3c3KabWqG2qUHtCkmQWM%2FiI5J20bepO2ybQ9hFp29Sets11tI0uRiQZUf8TAHedmtIBuC0Y7D5z4La8UwG3BcC9u0mxtAZuSwXcLA7hc5J3wralO2xbG2EbAWvXydqW9qxtbRrZvu7ctJ66j9ksWV7Or9gVVZmmNPIpLYdl8dufO20xw%2FdiEQXJ%2BbQoZkMS8dplgO61SlQHdLdhrPzM0d092eRLG9B9d5Nia43utgrd%2B4zyq%2FnPJAWAfx%2FA27oDvK0C%2BMcvt52Hx9btt8f%2FAsDXCPC29gBvbwfwd1%2B%2FXwB716ouHdjbgWHz82ZvjE42C9MB9t7dpDhas7ejYu%2FpxAf2roW9Hd3Z2wH2Ph57O9qztwPsfTD2dvRlbyqcxVZ9WJaDP6QTS2S5nu3u4sQSOfbAcs7aiaWHtvBiqXpumm59Xiwz6YAbyxN35xYteCc%2FltZhu3NzcYAjy3c5slxqZPp18UoyAleWNfbttpPVR%2B7clZQFziwP2bHbTmofumdX0hq4s6yhN7edpJTdOVxvdw6f%2BsF4Vg4t%2BwN%2FYAN8%2F9yj5ZHgG1xa7mNVDL1RW%2BnUsrSuEdD23rRtaE%2Fb4NfyqMxtAHMb6%2Bf9RnHK%2F0zlkl%2FwKqVebWkB3%2BDs8tzhW%2BXt8kjwjQG%2B97AqWG%2F4Vrq39GnSZ8FErOQJCP5OBMfaI7jSzeVj589HQO860RsDemNwKl8LaWMgbROGuc%2BctLf%2BBOkAqA3OLfcxK6beqK10b9nnFxvGuRiBs%2FfnbFN7zt7o4NJA4HSnXt42gbdN4O1aeNsE3gbPlmfP2yrXlkfibfBtuY9ZsfTmbaV3SzFJF1j7naxtac%2FaFkzRPSJqW4DaFqB2LahtAWrbMLR97qjtnm7%2BJPii3Mes2HqjttIbZRj3CXxCUgNu29rjtg1fcR%2BTt23gbRt4uxbetoG3wfvkufO20v3kkXgb%2FE%2FuY1YcvXlb6YEyjbmxeE4o2eBeC5C7Dn3pgNxKJ5Rf7h47v3bugbbrpG0HaHujC8r5ekwN7AxTWcKafMxUK4k7QOIujHyfO4mbp5s%2F6QKJ72FWXL1J3FWROHkhQShkADReC4272tO4CzR%2BJBp3gcbdrWicNwl0ecl%2FSuMOQOX1yk0LKvdgfPzcqdw53VRLD6h8D7Pi6U3lnorKJyzow7ff72VxT3sW91Qsfvd027n%2F0r4wUIZJGD5JqRXLPcByb7dBcnEYxsnrVpoWRN6EcfJzJ3LvdJMxmyoiv9FlhR3Dt6jv1bHCTlNvRm%2BqGD1mQxLxwmfPsNbOu1G9qT2qN2HY%2FEh83gQ%2Bb27ic%2FF8RL%2BUvmCRC4Refkwrd1A%2BbwKfG7AC5tmvgGmcbgqngWDMfJ%2F1BTRf8tJQrnnZZ5Rfz38mKfD4e1fjgcUvDQSOU465HA%2BsgSklt57Lrzs3raeuXBDz6%2FcLGC2vWWF64DisiXn2OG6dcFFMWBVzL8ui%2B7KYynUxpxMfcLwmHIfVMQ0DcPyYOA7LY0rJAY4fDMc1XiSzF8c%2FeDEnFXEtH1gH5SsAbjqZplLOugJ0ZI0vM7UMGQWh3yVv8TQtEir2uP5eqc9ZP8njsnjW5YklJfmUH2wVtGI04XnpEgHYMkZZe8vU37NsEzWrSpoPzleIu4kthOj8yPe8BvGKOu1NOmei9qhf5J%2F187OcbaW7Wa12AXk5xNueXVGvi1TP0OJ79RoovhDPM4OXLift5ZVb8fp%2BnrOlQrxDCETVz%2Fumy4dRSyZorw%2BjVpqafl2%2FJSlV%2B37wSdTefb5tpfWRO31L6qr2%2Bh46919aXejw1dHh21ZuH7rHt6Q3RZfvq%2BzmPXW70MurWVbKbp5XbzfPO%2F1D0jgvIO%2FRHgD5KpA71gmB3ICZCl49QG7oDuTKlzFy1A1mKtSB5QZgOTNgtsLRuNwALpeC22HGQvaOQU5ZQBdf7%2BTbmm7nsSNmH7ce2q3rDryvqVuImpA8hqH1syf5Jj4hyWMg%2BZpIHutO8ljpsTNNaeRTCjBfB8xjgHkhM4D5I8E8BpiXgoPpx8cgdgzE%2FsxMGHs%2Fe2I3FDh3PGQ3YdbDXubF1B3QTeXiVkH%2FB00TGY0Co7%2Bf0U1gdKE0YPQjMboJjC4FB%2BtcHRzQTQD0Z2bBkPr5A7rlnRDQLQD0vcyLpTugW%2BtXnwUf%2B%2FXQuQV0LmQGfvaPD%2BoWgLrU3u6%2B9rOjctanyGnKf%2FIUgeLr1qEmFG%2FDMPv5U7x7ykmnNlD8XubF1p3ibRXFc0ORTmHB2vcDvA0ALxRWBfg%2FWvftz637C4yA3GsmdxvIXYpuG%2FdCHN15ab9iN9PWIGBjQe2LwBXUL8VBDVcc6pOozzNCfYD7uqWqCdw7MER%2F9nCP0SknsDoA93uZF0d3uHfAlf%2BBAd8BwBcqA%2B%2BhRwR8BwBfig78hx6OzB0g82fmwrD7%2BZO5ecoJqS6Q%2BV7mxdWdzF3w6n9gMneBzIXKgMyPSOYukLkUHZD54cjc1ZPM2TSkiQK1nFDUQK%2F4Butqmgjf%2Bjwmus%2FOyCLwK%2FQWEyryk9iGkA5ueKjREtdrSa8Q4j2PyE%2BSvTZavuxtw2zdqa%2BFLuQka3GWSNNpNK25F6VP4m4CokpxAb9b3UApu%2B3SO6o8Fb7FqD%2FtU2XmyQsJQtGsnhNK0n2uWLwDW7liksZMXjJPV1yajCfikvKXh%2FygdCKOjAIR%2BW3zdSo5X%2FraWFn42Td5q9MGUaNtNpquaGfZuehizfd6m7LzlQ1JxBs5y14D8t84Ct%2Fy0%2Bd1LEpiKg72xKGEy15YKn40TOiOt1vmQ%2BXdMjrgBT6SZU6m3OYRYbBCmalY5IFxW8czO%2BLNuvp99vI6DrNRkNIHbtnE0Rkjk2XbuGIChQkTl2rlwdIOrzegqw%2Fo3IKKXWtD37fSvxzYTYp6leUrjEtb4T6H4qbZW1qhwqtnhQpnZYEKRQfGbCpo0Gjau%2FdJ1eaRVnsThqj0XKJCEOjy8q5S59Qf0gLAY5aO4mEckbCzCF1Z3WMRpxvLR60I%2FB9N07e8SIXslpVCX4P0z9L2X%2BLhKytI7F2%2F5s9iuVMMfvCCZ29%2Flneys7Bd7C%2FOk3tv5bGWFmPymd65z6BABt4EYTg%2FxV9E4e03foxvSfSWHSnFq8gN245Jez9dLQX%2FVPrruzwGtRARb2C5RabhFen%2FGMoaUL2kzWpTVOFm4QqzM2V9usCJ%2FJEkDqXFyJFqGUUuNiFmtCp8RkNuWl6Wr7texVKzWzzkKVaqeEx%2BnIWC0aVrl0RsbCnhkmr%2FWhLtKSTs9k0iyuKAErZ72Og5J5TwysDhsUVsKkXMaJ%2Fyi52Hjs29dOydj4yR3XRkD%2BpwMkaOPbAOLuOFuT2xjnkIi%2BO03Efj0De6jX0qIv0L)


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
