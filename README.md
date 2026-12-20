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

[EventHive ERD on diagrams.net](https://app.diagrams.net/?lightbox=1#R7Z1td6I4G8c%2FjefuvNieEB59aa3dmbO2M9uHnd37TU%2BUqNyD4Aas7X76TQIoSnTU4sPdXHPmWAghhOSfi18CudIw2%2BPXXxmZjG5jn4YNjPzXhnndwNiwEOJ%2FRMhbFtIsAoYs8PNIi4CH4B%2BaBxbRpoFPk6WIaRyHaTBZDuzHUUT76VIYYSyeLUcbxOHyVSdkSCsBD30SVkO%2FB346ykNtjBYHPtNgOEpX7m9Mish5QDIifjwrBZmdhtlmcZxmW%2BPXNg1F4RXlkp13s%2BboPGOMRuk2J6RBym9KnvRCwml%2Bfw3shPz0q57IYfqW37bz91Rk62oQR%2BkviayUFr8Wr9WrfhzGjO82sIkGhosJD1ucwLeG4m%2Fnhefqc%2FDCL4gaHdzwUKNp8e1OxLPxxjfuaUjSII6SUTDhu9cBGTIy5lsX3%2BIkHTL68Hv3U5E5flO9IuV5htlqSDIh0U%2FvwsCrd2G5tu00lXfx7TeRfZEU%2BsaCMWEi579R8cujkPGEx4l6ifjTcNuVIIxuFgncxIzLJNoxgaff5wk8RcHfU7r1mXd38zPvvj6K36dud%2BuzuS5n%2F0lktkWJ8HJChmx6%2FAddXt6VaiYr9qIq8FIN4JS%2BivBROg55gCFqKWXxD9rOyv86iiMqaigIw5UgEorSMq9DOhApvFCWBrxZtvLgceD74iJXs1GQ0ocJ6YsrzrgR4mEsnkY%2BFbpHefXfkHEQChP0mYYvVKQ0z61Imb6ubVTGvKlyG0fjMU2lCvITnLxx59bNzHdnC1PhFe1%2FVLISxWkkt07DecKLBsw38jbMd1FL2aR74fM0oSypNOtSaKk2uAmaiM2U9GTZJSlhaW5zTUc2iyglQURZXlm8mYRkkgQyehYyCkK%2FS97iaVokVOzxWnyl%2Fn1mcg1ZDbMuT6zYFfXwkGfGKNVwn5e1uOIVo6KRdkmS5jFKsikrhDdaw7eo7%2BWJlsIH8l9FZuIMaiGyOFIYc1xkLCsFw94kmIWuZP5ZPz%2FLOYiYDFxVk6NSEzZxvXJ6ZkjxoNgkpnvxZLsaxSz4R0gozJteWWByfxaMQxLxJybxV4KuYokIqFrX8zpdVqOI6bN48kjYkKZ5wCQOolSWgn3F%2F%2FPbaKNLu2HzdNp831js8%2F8iOuPqibgkuOpFGpSLb0aFAK%2FSeJInmpkgucnyUhfbvThN47HSrPFcU0y9AVoW8VYaWWrUVa0UlsbZUhte7dJ47lfVIZ6Ua%2FTB7y0NSHjP6YxEQ2l3clgji4pUPACU5T8v89XKiHmpDkLJVyP%2BaKDRivlY16QrRqhsDIyqgelZtomaCmu2W93mLWytKai2fMvarXLzpBfFvnNqJOQlEpGUN01u9pKKYua53k9ERkVEPN7%2Ft4hyVuFE1A%2BiYTe7orciKqwQz4rISmBdp6iKSi%2FpgHfQ6pTVVskdWFe4oquHzv2XVvcjastZo615Su14ygJu1zj%2B01lVaKZpGbZdu9AMT6G0AlJqUto2yR1YaWZFaeWe1sdXm8JylTrTdQrKNKq4Y6Jan4hbJXdIQRlnhNx0MHAAuVeQ27FOhdyGCrk1AW7Hci2vt4dFMbQGbEMF2BEZU0Ds9yG2oTtiGyrE%2FqN13%2F7cur%2FAtv0JQLtG0Da0B21DCdp3ANh1CkkHwMYwpn3egN3EpwJsrAJs8e5VC8RGA9dxaA1j2lhr5MYq5KZjEoTA3O9jbqw7c2Ng7iMyN9aeufE65m7n3yQBe9cnKB3Y24TB7fNm7%2B0%2FNqodvk0Y3d7dpJhao7apQu0JSZJZzOAjknfStqk7bZtA20ekbVN72jbX0Ta6GJFkRP1PANx1akoH4LZgsPvMgdvyTgXcFgD37ibF0hq4LRVwsziEz0neCduW7rBtbYRtBKxdJ2tb2rO2tWlk%2B7pz03rqPmazZHk5v2JXVGWa0sintByWxW9%2F7rTFDN%2BLRRQk59OimA1JxGuXAbrXKlEd0N2GsfIzR3f3ZJMvbUD33U2KrTW62yp07zPKr%2BY%2FkxQA%2Fn0Ab%2BsO8LYK4B%2B%2F3HYeHlu33x7%2FCwBfI8Db2gO8vR3A3339fgHsXau6dGBvB4bNz5u9MTrZLEwH2Ht3k%2BJozd6Oir2nEx%2FYuxb2dnRnbwfY%2B3js7WjP3g6w98HY29GXvalwFlv1YVkO%2FpBOLJHlera7ixNL5NgDyzlrJ5Ye2sKLpeq5abr1ebHMpANuLE%2FcnVu04J38WFqH7c7NxQGOLN%2FlyHKpkenXxSvJCFxZ1ti3205WH7lzV1IWOLM8ZMduO6l96J5dSWvgzrKG3tx2klJ253C93Tl86gfjWTm07A%2F8gQ3w%2FXOPlkeCb3BpuY9VMfRGbaVTy9K6RkDbe9O2oT1tg1%2FLozK3AcxtrJ%2F3G8Up%2FzOVS37Bq5R6taUFfIOzy3OHb5W3yyPBNwb43sOqYL3hW%2Bne0qdJnwUTsZInIPg7ERxrj%2BBKN5ePnT8fAb3rRG8M6I3BqXwtpI2BtE0Y5j5z0t76E6QDoDY4t9zHrJh6o7bSvWWfX2wY52IEzt6fs03tOXujg0sDgdOdennbBN42gbdr4W0TeBs8W549b6tcWx6Jt8G35T5mxdKbt5XeLcUkXWDtd7K2pT1rWzBF94iobQFqW4DataC2Bahtw9D2uaO2e7r5k%2BCLch%2BzYuuN2kpvlGHcJ%2FAJSQ24bWuP2zZ8xX1M3raBt23g7Vp42wbeBu%2BT587bSveTR%2BJt8D%2B5j1lx9OZtpQfKNObG4jmhZIN7LUDuOvSlA3IrnVB%2BuXvs%2FNq5B9quk7YdoO2NLijn6zE1sDNMZQlr8jFTrSTuAIm7MPJ97iRunm7%2BpAskvodZcfUmcVdF4uSFBKGQAdB4LTTuak%2FjLtD4kWjcBRp3t6Jx3iTQ5SX%2FKY07AJXXKzctqNyD8fFzp3LndFMtPaDyPcyKpzeVeyoqn7CgD99%2Bv5fFPe1Z3FOx%2BN3Tbef%2BS%2FvCQBkmYfgkpVYs9wDLvd0GycVhGCevW2laEHkTxsnPnci9003GbKqI%2FEaXFXYM36K%2BV8cKO029Gb2pYvSYDUnEC589w1o770b1pvao3oRh8yPxeRP4vLmJz8XzEf1S%2BoJFLhB6%2BTGt3EH5vAl8bsAKmGe%2FAqZxuimcBoIx833WF9B8yUtDueZln1F%2BPf%2BZpMDj712NBxa%2FNBA4TjnmcjywBqaU3Houv%2B7ctJ66ckHMr98vYLS8ZoXpgeOwJubZ47h1wkUxYVXMvSyL7stiKtfFnE58wPGacBxWxzQMwPFj4jgsjyklBzh%2BMBzXeJHMXhz%2F4MWcVMS1fGAdlK8AuOlkmko56wrQkTW%2BzNQyZBSEfpe8xdO0SKjY4%2Fp7pT5n%2FSSPy%2BJZlyeWlORTfrBV0IrRhOelSwRgyxhl7S1Tf8%2ByTdSsKmk%2BOF8h7ia2EKLzI9%2FzGsQr6rQ36ZyJ2qN%2BkX%2FWz89ytpXuZrXaBeTlEG9bVehzkeoZWnyvXgPFF%2BJ5ZvDS5aS9vHIrXt%2FPc7ZUiHcIgaj6ed90%2BTBqyQTt9WHUSlPTr%2Bu3JKVq3w8%2Bidq7z7ettD5yp29JXdVe30Pn%2FkurCx2%2BOjp828rtQ%2Ff4lvSm6PJ9ld28p24Xenk1y0rZzfPq7eZ5p39IGucF5D3aAyBfBXLHOiGQGzBTwasHyA3dgVz5MkaOusFMhTqw3AAsZwbMVjgalxvA5VJwO8xYyN4xyCkL6OLrnXxb0%2B08dsTs49ZDu3Xdgfc1dQtRE5LHMLR%2B9iTfxCckeQwkXxPJY91JHis9dqYpjXxKAebrgHkMMC9kBjB%2FJJjHAPNScDD9%2BBjEjoHYn5kJY%2B9nT%2BwGRidEdhNmPexlXkzdAd1ULm4V9H%2FQNJHRKDD6%2BxndBEYXSgNGPxKjm8DoUnCwztXBAd0EQH9mFgypnz%2BgW94JAd0CQN%2FLvFi6A7q1fvVZ8LFfD51bQOdCZuBn%2F%2FigbgGoS%2B3t7ms%2FOypnfYqcpvwnTxEovm4dakLxNgyznz%2FFu6ecdGoDxe9lXmzdKd5WUTw3FOkUFqx9P8DbAPBCYVWA%2F6N13%2F7cur%2FACMi9ZnK3gdyl6LZxL8TRnZf2K3YzbQ0CNhbUvghcQf1SHNRwxaE%2Bifo8I9QHuK9bqprAvQND9GcP9xidcgKrA3C%2Fl3lxdId7B1z5HxjwHQB8oTLwHnpEwHcA8KXowH%2Fo4cjcATJ%2FZi4Mu58%2FmZunnJDqApnvZV5c3cncBa%2F%2BByZzF8hcqAzI%2FIhk7gKZS9EBmR%2BOzF09yZxNQ5ooUMsJRQ30im%2BwrqaJ8K3PY6L77IwsAr9CbzGhIj%2BJbQjp4IaHGi1xvZb0CiHe84j8JNlro%2BXL3jbM1p36WuhCTrIWZ4k0nUbTmntR%2BiTuJiCqFBfwu9UNlLLbLr2jylPhW4z60z5VZp68kCAUzeo5oSTd54rFO7CVKyZpzOQl83TFpcl4Ii4pf3nID0on4sgoEJHfNl%2BnkvOlr42VhZ99k7c6bRA12maj6Yp2lp2LLtZ8r7cpO1%2FZkES8kbPsNSD%2FjaPwLT99XseiJKbiYE8cSrjshaXiR8OE7ni7ZT5U3i2jA17gI1nmZMptHhEGK5SZikUeGLd1PLMj3qyr32cvr%2BMwGwUpfeCWTRydMTJZto0rJlCYMHGpVh4s7fB6A7r6gM4tqNi1NvR9K%2F3Lgd2kqFdZvsK4tBXucyhumr2lFSq8elaocJYXqLCa1Q6M2VTQoNG0d%2B%2BTqs0jrfYmDFHpuUSFINDl5V2lzqk%2FpAWAxywdxcM4ImFnEbqyusciTjeWj1oR%2BD%2Bapm95kQrZLSuFvgbpn6Xtv8TDV1aQ2Lt%2BzZ%2FFcqcY%2FOAFz97%2BLO9kZ2G72F%2BcJ%2FfeymMtLcbkM71zn0GBDLwJwnB%2Bir%2BIwttv%2FBjfkugtO1KKV5Ebth2T9n66Wgr%2BqfTXd3kMaiEi3sByi0zDK9L%2FMZQ1oHpJm9WmqMLNwhVmZ8r6dIET%2BSNJHEqLkSPVMopcbMIOoVXhMxpy0%2FKyfN31Kpaa3eIhT7FSxWPy4ywUjC5duyRiY0sJl1T715JoTyFht28SURYHlLDdw0bPOaGEVwYOjy1iUyliRvuUX%2Bw8dGzupWPvfGSM7KYje1CHkzFy7IF1cBkvzO2JdcxDWByn5T4ah77RbexTEelf)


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
