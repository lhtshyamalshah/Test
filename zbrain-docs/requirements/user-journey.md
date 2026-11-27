# User journeys: Leave tracker

An employee asks the leave tracker how many leave days they have left.

## Employee: find out leave days left
When: an employee wants to know how many leave days they have left.
Done when: the employee has that number.

1. Employee signs in with their work account. (FR-03)
2. Employee types a question about their leave days left. (FR-01)
3. The app takes the employee's number of leave days left from the HR system. (FR-02)
4. The app answers with that number. (FR-01)
5. Employee reads the number.

If things go differently:
- 1a. The employee is not signed in with a work account: the app gives no number; journey ends. (FR-03)
- 2a. The question is about something else: see open question Q9 in functional-requirements.md.
- 3a. The app cannot get the number from the HR system: see open question Q7 in functional-requirements.md.

```mermaid
flowchart TD
  s1["Step 1: Employee signs in with their work account"] --> s2["Step 2: Employee types a question about their leave days left"]
  s2 --> s3["Step 3: The app takes the employee's number of leave days left from the HR system"]
  s3 --> s4["Step 4: The app answers with that number"]
  s4 --> s5["Step 5: Employee reads the number"]
  s1 -.-> x1a["Step 1a: The employee is not signed in with a work account"]
  s2 -.-> x2a["Step 2a: The question is about something else"]
  s3 -.-> x3a["Step 3a: The app cannot get the number from the HR system"]
```

## Requirements not in any journey
None, because the journey above covers every requirement.
