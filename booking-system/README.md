# Tutor Booking System

## 1. Problem Statement

Design a platform where students can find tutors, view their lesson availability, and book lessons. The system should prevent double-booking while keeping tutor schedules and student reservations up to date.

## 2. Functional Requirements

- Tutors can create profiles with subjects, lesson formats, and availability.
- Tutors can cancel lessons where they are the tutor.

- Students can search for tutors by subject, price and availability.
- Students can book, reschedule, and cancel their own lessons.
- Students and tutors can view their upcoming and past lessons.

## 3. Non-Functional Requirements

### Non-Functional Requirements (NFR) Discovery

| Area | Key Question |
|---|---|
| Performance | How quickly should the system respond, and what user volumes are expected? |
| Availability | What uptime is required, and when can downtime be tolerated? |
| Scalability | What growth in users, transactions or data should we anticipate? |
| Security | What authentication, access control and encryption requirements apply? |
| Compliance | Are there regulatory, data protection or data retention requirements? |
| Usability | What accessibility, device and browser requirements must be supported? |
| Integration | Which external systems must we integrate with, and what happens if they fail? |
| Reliability | What are the backup, recovery and disaster recovery expectations? |
| Support | What monitoring, support hours and incident response SLAs are required? |
| Maintainability | Who will maintain the solution, and how frequently will it be updated? |

### Performance

- Response time: All endpoints respond within 300 ms at p95 under normal load
- Freshness: Data changes appear in search results within 5 seconds.
- Peak throughput: see "Back-of-the-Envelope Estimation"

### Availability 

-  Availability target: The platform must maintain 99.95% availability, excluding approved maintenance windows. 
- RTO: Core read and write APIs must recover within 15 minutes of a P1 incident.
- RPO: Loss of committed data must not exceed 5 minutes after a regional failure.

### Scalability 

- Concurrent users: Support 100,000 concurrent users with no degradation in response time.
- User growth:	Scale to 10 million registered users and support a 3× increase in active users over 3 years.
- Data growth: TO BE ANSWERED LATER

### Security 

- Authentication: support login via google/apple/facebook
- Authorization:	Access must follow least privilege and enforce RBAC or ABAC for every API operation.
- Passwords:	Passwords must meet the organization’s policy and be stored using a modern salted password-hashing algorithm
- API security: All public APIs must enforce authentication, rate limits, schema validation, and request-size limits.
- Encryption in transit: All external and internal traffic must use TLS 1.2 or newer.
- Encryption at rest: Databases, backups, and secrets must be encrypted using approved keys managed through a KMS or vault.

## 4. Back-of-the-Envelope Estimation

### Assumptions

- 20,000 tutors who each do 6 lessons with a unique student per day.
- 120,000 lessons conducted per day (20,000 tutors * 6 lessons per day).
- Each tutor has an average of 20 active students per week (400,000 active students).
- Perspective students perform 1 million searches per day.
- 150,000 lessons booked per day.
- Peak traffic 5x average.

### Write traffic

#### Average

- 150,000 lessons booked per day * 1.5 safety factor = 225,000 writes per day.
(Safety factor allows for cancellations, user creation, time edits etc.)

- Seconds per day = 24* 60 * 60 = 86,400 seconds

- 225,000 / 86,400 = 2.6 writes per sec

#### Peak

- Peak tarffic 5x average taffic = 2.6 * 5 = 13 writes per sec

### Search traffic

#### Average

- 1,000,000 searches per day.
- 1,000,000 / 86,400 = 12 searches per second.

#### Peak

- Peak tarffic 5x average taffic = 12 * 5 = 60 searches per sec

### Read traffic

```
Daily reads =
  searches
  + tutor profile views
  + availability views
  + lesson schedule/dashboard views
  + reads needed during booking
```

- Search requests: 1,000,000/day
- Assume 1 in 5 searches leads to a tutor profile view: 200,000/day
- Assume 2 availability views per profile view: 400,000/day
- Assume 1 additional authoritative availability check per booking: 150,000/day

That gives 1.75 million modeled read requests/day, or about 20 reads/second on average. At a 5× peak, that’s about 101/second; with 1.5× headroom, provision for about 152/second.

## 5. API Design

### POST /users

Creates a user.

Request:

```json
{
  "display_name": "mr_teacher",
  "email": "teacher@gmail.com",
  "role": "teacher"
}
```

Responses:

User created successfully - 201 Created

```json
{
  "id": "87e5c378-4d49-44b9-ac78-a61ba829cac3",
  "display_name": "mr_teacher",
  "email": "teacher@gmail.com",
  "role": "teacher",
  ...audit fields
}
```

Authenticated non-admin tries to create an admin — 403 Forbidden

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to create users with the admin role."
  }
}
```

Public sign-up should not allow clients to assign privileged roles; assign permitted roles on the server.

Invalid input — 400 Bad Request

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "email",
        "issue": "Must be a valid email address."
      }
    ]
  }
}
```

Email already registered — 409 Conflict

```json
{
  "error": {
    "code": "EMAIL_ALREADY_EXISTS",
    "message": "An account with this email already exists."
  }
}
```

### GET /users

Lists users. Admin access required. Results are paginated.

Query parameters: `limit`, `cursor`, and optional filters such as `role`.

Response — `200 OK`

```json
{
  "data": [
    {
      "id": "87e5c378-4d49-44b9-ac78-a61ba829cac3",
      "display_name": "mr_teacher",
      "email": "teacher@gmail.com",
      "role": "teacher",
      "created_at": "2026-12-30T16:22:52Z"
    }
  ],
  "page": {
    "next_cursor": null
  }
}
```

Possible errors: `401 Unauthorized`, `403 Forbidden`.

### GET /subjects

Lists subjects that teachers can offer.

Response — `200 OK`

```json
{
  "data": [
    {
      "id": "58d8e16f-0f30-4c50-9bb2-36a2e218f51a",
      "name": "Mathematics"
    }
  ]
}
```

### GET /teachers

Lists tutor profiles for discovery. Authentication is required. Results are paginated and can be filtered by subject, price, and availability. Price filters must include `currency`.

Query parameters: `subject_id`, `min_hourly_rate_minor`, `max_hourly_rate_minor`, `currency`, `available_from`, `available_to`, `limit`, `cursor`.

Response — `200 OK`

```json
{
  "data": [
    {
      "id": "87e5c378-4d49-44b9-ac78-a61ba829cac3",
      "display_name": "mr_teacher",
      "offerings": [
        {
          "id": "1b4f7457-3d97-4e50-a461-72b4aa2c6d6f",
          "subject": {
            "id": "58d8e16f-0f30-4c50-9bb2-36a2e218f51a",
            "name": "Mathematics"
          },
          "hourly_rate_minor": 4000,
          "currency": "GBP",
          "lesson_formats": ["online", "in_person"]
        }
      ]
    }
  ],
  "page": {
    "next_cursor": null
  }
}
```

Possible errors: `400 Bad Request` (invalid filters), `401 Unauthorized`.

### GET /teachers/{teacherId}

Gets a teacher's public profile and active offerings. Authentication is required.

Response — `200 OK`; includes teacher profile fields and active offerings in the same shape as `GET /teachers`.

Possible errors: `401 Unauthorized`, `404 Not Found` (teacher does not exist or has no public profile).

### GET /teachers/{teacherId}/offerings

Lists a teacher's active offerings and their subject-specific rates. Authentication is required.

Response — `200 OK`; returns an `offerings` array in the same shape as `GET /teachers`.

Possible errors: `401 Unauthorized`, `404 Not Found` (teacher does not exist).

### GET /teachers/me

Gets the authenticated teacher's profile. Only users with the `teacher` role may use this endpoint.

Response — `200 OK`

```json
{
  "user_id": "87e5c378-4d49-44b9-ac78-a61ba829cac3"
}
```

Possible errors: `401 Unauthorized`, `403 Forbidden` (user is not a teacher).

### GET /teachers/me/offerings

Lists all offerings owned by the authenticated teacher, including inactive offerings. Only users with the `teacher` role may use this endpoint.

Response — `200 OK`; returns an `offerings` array in the same shape as `GET /teachers`.

Possible errors: `401 Unauthorized`, `403 Forbidden` (user is not a teacher).

### POST /teachers/me/offerings

Creates an offering for the authenticated teacher. Only users with the `teacher` role may use this endpoint. A teacher may have at most one offering per subject.

Request:

```json
{
  "subject_id": "58d8e16f-0f30-4c50-9bb2-36a2e218f51a",
  "hourly_rate_minor": 4000,
  "currency": "GBP",
  "lesson_formats": ["online", "in_person"]
}
```

Response — `201 Created`; returns the created offering.

Possible errors: `400 Bad Request` (invalid rate, currency, or lesson format), `401 Unauthorized`, `403 Forbidden` (user is not a teacher), `404 Not Found` (subject does not exist), `409 Conflict` (offering for subject already exists).

### PATCH /teachers/me/offerings/{offeringId}

Updates the authenticated teacher's offering rate, currency, supported lesson formats, or active state.

Request:

```json
{
  "hourly_rate_minor": 4500,
  "currency": "GBP"
}
```

Response — `200 OK`; returns the updated offering.

Possible errors: `400 Bad Request` (invalid fields), `401 Unauthorized`, `403 Forbidden` (offering is not owned by this teacher), `404 Not Found`.

### DELETE /teachers/me/offerings/{offeringId}

Deactivates the authenticated teacher's offering so it cannot be booked. Existing bookings remain unchanged.

Response — `204 No Content` (no response body).

Possible errors: `401 Unauthorized`, `403 Forbidden` (offering is not owned by this teacher), `404 Not Found`.

### GET /teachers/{teacherId}/offerings

Lists all offerings for a teacher, including inactive offerings. Admin access required.

Response — `200 OK`; returns an `offerings` array in the same shape as `GET /teachers`.

Possible errors: `401 Unauthorized`, `403 Forbidden`, `404 Not Found` (teacher does not exist).

### PATCH /teachers/{teacherId}/offerings/{offeringId}

Updates a teacher's offering. Admin access required; the offering must belong to the teacher in the URL. Request and response fields follow `PATCH /teachers/me/offerings/{offeringId}`.

Possible errors: `400 Bad Request` (invalid fields), `401 Unauthorized`, `403 Forbidden`, `404 Not Found`.

### GET /users/me

Gets the authenticated user's profile. Return only the current user's data.

Response — `200 OK`; response fields follow `GET /users/{id}`.

Possible errors: `401 Unauthorized`.

### PATCH /users/me

Updates selected fields on the authenticated user's profile. Users cannot change privileged fields such as `role` through this endpoint.

Request and response fields follow `PATCH /users/{id}`.

Possible errors: `400 Bad Request`, `401 Unauthorized`, `409 Conflict` (for example, email already in use).

### GET /users/{id}

Gets a user's profile. The user or an admin may access it; expose only fields appropriate for the requester.

Response — `200 OK`

```json
{
  "id": "87e5c378-4d49-44b9-ac78-a61ba829cac3",
  "display_name": "mr_teacher",
  "role": "teacher",
  "created_at": "2026-12-30T16:22:52Z"
}
```

Possible errors: `401 Unauthorized`, `403 Forbidden`, `404 Not Found`.

### PATCH /users/{id}

Updates selected user fields. Users may update their own profile. Only admins may change privileged fields such as `role`.

Request:

```json
{
  "display_name": "Mr Teacher"
}
```

Response — `200 OK`

```json
{
  "id": "87e5c378-4d49-44b9-ac78-a61ba829cac3",
  "display_name": "Mr Teacher",
  "email": "teacher@gmail.com",
  "role": "teacher",
  "updated_at": "2026-12-30T16:30:26Z"
}
```

Possible errors: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict` (for example, email already in use).

### DELETE /users/{id}

Deletes or deactivates a user. Users may delete their own account; admins may delete other accounts.

Response — `204 No Content` (no response body).

Possible errors: `401 Unauthorized`, `403 Forbidden`, `404 Not Found`.

### POST /users/me/auth-identities

Links a Google, Facebook, or Apple login identity to the authenticated user's account. Verify the provider's identity token on the server; do not trust a client-supplied provider user ID.

Possible errors: `400 Bad Request`, `401 Unauthorized`, `409 Conflict` (identity already linked to another user).

### DELETE /users/me/auth-identities/{identityId}

Unlinks a login identity from the authenticated user's account. Prevent unlinking the last usable sign-in method.

Response — `204 No Content` (no response body).

Possible errors: `401 Unauthorized`, `404 Not Found`, `409 Conflict` (would leave the account without a sign-in method).

### POST /bookings

Books a lesson from a teacher's active offering. The authenticated user must have the `student` role; the student ID is taken from the authenticated session, not from the request. The server verifies the offering is active, checks the teacher's availability, prevents overlapping bookings, calculates the cost from the offering's hourly rate and lesson duration, and snapshots the cost and currency.

Request:

```json
{
  "offering_id": "1b4f7457-3d97-4e50-a461-72b4aa2c6d6f",
  "lesson_format": "online",
  "start_at": "2027-01-15T16:00:00Z",
  "end_at": "2027-01-15T17:00:00Z",
  "timezone": "Europe/London"
}
```

Response — `201 Created`

```json
{
  "id": "e312c893-c0ed-4a7f-aa7e-a835099ef1b8",
  "student_id": "2247bc97-e212-4073-87e7-03195663c1b3",
  "teacher_id": "87e5c378-4d49-44b9-ac78-a61ba829cac3",
  "offering_id": "1b4f7457-3d97-4e50-a461-72b4aa2c6d6f",
  "subject_name_snapshot": "Mathematics",
  "lesson_format": "online",
  "start_at": "2027-01-15T16:00:00Z",
  "end_at": "2027-01-15T17:00:00Z",
  "timezone": "Europe/London",
  "cost_minor": 4000,
  "currency": "GBP",
  "status": "pending",
  "created_at": "2026-12-30T17:06:22Z"
}
```

Possible errors: `400 Bad Request` (invalid time range), `401 Unauthorized`, `403 Forbidden` (user is not a student), `404 Not Found` (offering does not exist), `409 Conflict` (offering is inactive, teacher is unavailable, or already booked).

### GET /bookings/me

Lists bookings for the authenticated student or teacher. The server uses the authenticated user ID to return bookings where they are the student or teacher; clients cannot request another user's bookings.

Query parameters: `timeframe` (`upcoming` or `past`, required), `status` (optional), `limit`, `cursor`. Upcoming bookings have a `start_at` in the future; past bookings have a `start_at` in the past. Cancelled bookings are included in the appropriate timeframe.

Response — `200 OK`

```json
{
  "data": [
    {
      "id": "e312c893-c0ed-4a7f-aa7e-a835099ef1b8",
      "student": {
        "id": "2247bc97-e212-4073-87e7-03195663c1b3",
        "display_name": "student_456"
      },
      "teacher": {
        "id": "87e5c378-4d49-44b9-ac78-a61ba829cac3",
        "display_name": "mr_teacher"
      },
      "offering_id": "1b4f7457-3d97-4e50-a461-72b4aa2c6d6f",
      "subject_name_snapshot": "Mathematics",
      "lesson_format": "online",
      "start_at": "2027-01-15T16:00:00Z",
      "end_at": "2027-01-15T17:00:00Z",
      "timezone": "Europe/London",
      "cost_minor": 4000,
      "currency": "GBP",
      "status": "confirmed"
    }
  ],
  "page": {
    "next_cursor": null
  }
}
```

Possible errors: `400 Bad Request` (invalid timeframe or status), `401 Unauthorized`, `403 Forbidden` (user is not a student or teacher).

### PATCH /bookings/{bookingId}/reschedule

Reschedules an upcoming booking owned by the authenticated student. The teacher and duration stay the same; the new time must fit the teacher's availability and not overlap another booking. The existing cost and currency snapshot are retained.

Request:

```json
{
  "start_at": "2027-01-16T16:00:00Z",
  "end_at": "2027-01-16T17:00:00Z",
  "timezone": "Europe/London"
}
```

Response — `200 OK`; returns the updated booking, following the `POST /bookings` response shape.

Possible errors: `400 Bad Request` (invalid time range), `401 Unauthorized`, `403 Forbidden` (booking belongs to another user), `404 Not Found`, `409 Conflict` (booking cannot be rescheduled or teacher is unavailable at the new time).

### POST /bookings/{bookingId}/cancellation

Cancels an upcoming booking where the authenticated user is either the student or the assigned teacher. The server records the cancelling user's ID; clients cannot set `cancelled_by_user_id` directly. Cancellation eligibility and any refund or fee are determined by the platform's cancellation policy.

Request:

```json
{
  "cancellation_reason": "Schedule changed"
}
```

Response — `200 OK`

```json
{
  "id": "e312c893-c0ed-4a7f-aa7e-a835099ef1b8",
  "status": "cancelled",
  "cancelled_at": "2026-12-30T17:06:22Z",
  "cancelled_by_user_id": "2247bc97-e212-4073-87e7-03195663c1b3",
  "cancellation_reason": "Schedule changed"
}
```

Possible errors: `401 Unauthorized`, `403 Forbidden` (requester is neither the student nor the assigned teacher), `404 Not Found`, `409 Conflict` (booking is already cancelled or can no longer be cancelled).

## 6. Data Model

### User

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Unique user identifier |
| `display_name` | string | Username |
| `email` | string |  |
| `role` | `student \| teacher \| admin` | |
| `...audit fields` | created_at, created_by, updated_at, updated_by | |

### Teacher profile

| Field | Type | Notes |
|---|---|---|
| `user_id` | UUID | Primary key and foreign key to the teacher’s user record |

### Subject

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Unique subject identifier |
| `name` | String | Subject name, such as `Mathematics`; unique |

### Teacher offering

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Unique offering identifier |
| `teacher_id` | UUID | Foreign key to the teacher's user record |
| `subject_id` | UUID | Foreign key to the subject |
| `hourly_rate_minor` | Integer | Hourly rate in the currency's minor unit, such as pence; avoids floating-point rounding |
| `currency` | String | ISO 4217 currency code, such as `GBP` |
| `lesson_formats` | Array of strings | Formats offered, such as `online` or `in_person` |
| `is_active` | Boolean | Whether students can currently book this offering |
| `created_at` | Timestamp | When the offering was created |
| `updated_at` | Timestamp | When the offering was last changed |

Constraint: unique `(teacher_id, subject_id)` so a teacher has at most one offering per subject.

### Auth identity

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Unique identifier for this linked login identity |
| `user_id` | UUID | Foreign key to the user this identity belongs to |
| `provider` | Enum (`google`, `facebook`, `apple`) | Login provider |
| `provider_user_id` | String | Stable user ID assigned by the provider; for Google, this is the `sub` claim |
| `linked_at` | Timestamp | When the identity was linked to the user |

### Availability

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Unqiue availability identifier |
| `user_id` | UUID | FK to the user who this availability belogns to  |
| `day_of_week` | string |   |
| `start_time` | timestamp |   |
| `end_time` | timestamp |   |
| `effective_from` | date |   |
| `effective_to` | date |   |

### Booking 

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Unique booking identifier |
| `student_id` | UUID | Foreign key to the student’s user record |
| `teacher_id` | UUID | Foreign key to the teacher’s user record |
| `offering_id` | UUID | Foreign key to the offering used to create the booking |
| `subject_name_snapshot` | String | Subject name at booking time, retained if the subject is later renamed |
| `lesson_format` | String | Selected format from the offering, such as `online` or `in_person` |
| `start_at` | Timestamp | Scheduled start time, stored in UTC |
| `end_at` | Timestamp | Scheduled end time, stored in UTC |
| `timezone` | String | IANA timezone for displaying local time, such as `Europe/London` |
| `cost_minor` | Integer | Total agreed booking cost in the currency's minor unit, such as pence; snapshot the amount when the booking is created |
| `currency` | String | ISO 4217 currency code for the booking cost, such as `GBP` |
| `status` | Enum (`pending`, `confirmed`, `cancelled`, `completed`, `no_show`) | Current booking state |
| `created_at` | Timestamp | When the booking was created |
| `updated_at` | Timestamp | When the booking was last changed |
| `cancelled_at` | Timestamp, nullable | When it was cancelled, if applicable |
| `cancelled_by_user_id` | UUID, nullable | Student or assigned teacher who cancelled it, if applicable |
| `cancellation_reason` | String, nullable | Optional explanation for cancellation |

This model contains the fields needed to list and distinguish upcoming and past bookings. Participant names can be fetched from the related user records; the subject name is stored as a snapshot. If users must still see historical participant names after profiles change or accounts are deleted, add student and teacher name snapshots. If online lessons need a join link, add meeting details to the booking or a related meeting entity.

## 7. High-Level Architecture

## 8. Detailed Design

## 9. Scaling Strategy

## 10. Reliability & Failure Handling

## 11. Security Considerations

## 12. Observability

## 13. Trade-offs

## 14. Future Improvements
