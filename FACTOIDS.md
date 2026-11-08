# 1. When would I migrate to microservices?

I'd consider extracting services when:

1. Independent scaling: Tutor search has significantly different traffic characteristics from booking.
2. Team ownership: Different teams own different business domains.
3. Deployment independence: Changes to notifications shouldn't require deploying the booking application.
4. Performance isolation: Search workloads shouldn't affect booking transactions.
5. Organizational complexity: The monolith becomes difficult to maintain and deploy.