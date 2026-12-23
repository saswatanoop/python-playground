# LLD interviews: what they test

## Review points

- **LLD = OOD.** Low level design and Object Oriented Design.
- **HLD:** components and data flow (services, databases, caches, queues) for scale and reliability. No code.
- **LLD:** classes, methods and state for _one_ part of the system, written as pseudocode or partial code.

---

### What interviewers score

| Area                          | Strong signal                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------ |
| Communication                 | Always the king: clear narrative, adjusts when probed; think out loud          |
| Problem analysis              | Understand the problem first with a few questions, don't jump to code directly |
| Class design and code quality | Use principles, OOP concepts and design patterns                               |
| Extensibility                 | Absorbs the follow-up requirement                                              |

---

## Review questions

Answer first, then open the answer to check.

1. The prompt is "design a ride-sharing app". How do the HLD and LLD answers differ in output and in what you discuss?

   <details><summary>Answer</summary>

   - HLD: components and data flow (matching, pricing and location services, a database, a queue), talking about scale, load spikes, consistency. No code.
   - LLD: classes for one part (`Trip`, `TripState`, `PricingCalculator`), talking about methods, ownership and state transitions, in pseudocode or partial code.

   </details>

2. Your design anticipates five future features the interviewer never asked for. Which rubric area does that hurt, and why?

   <details><summary>Answer</summary>

   - Extensibility (and code quality via YAGNI/KISS). Interviewers reward a design that _adapts easily_ to the follow-up, not one that anticipates every future. Extra machinery costs time and reads as over-engineering.

   </details>
