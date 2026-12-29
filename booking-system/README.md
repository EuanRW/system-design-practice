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

Define the system qualities that matter.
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




## 4. Back-of-the-Envelope Estimation

### Assumptions

- 20,000 tutors who each do 6 lessons with a unique student per day.
- 120,000 lessons conducted per day (20,000 tutors * 6 lessons per day).
- Each tutor has an average of 10 active students per week (200,000 active students).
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

## 6. Data Model

User - type: student/teacher/admin
Availability -
Booking -


## 7. High-Level Architecture

## 8. Detailed Design

## 9. Scaling Strategy

## 10. Reliability & Failure Handling

## 11. Security Considerations

## 12. Observability

## 13. Trade-offs

## 14. Future Improvements
