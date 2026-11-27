# User journeys: Leave tracker

An employee asks the leave tracker how many leave days they have left.

## Employee: find out leave days left
When: an employee wants to know how many leave days they have left.
Done when: the employee has that number.

1. Employee signs in with their work account. (FR-03)
2. Employee types a question about their leave days left. (FR-01)
3. The app adds together every leave balance Workday holds for the employee. (FR-02)
4. The app answers with that total. (FR-01)
5. Employee reads the total.

If things go differently:
- 1a. The employee is not signed in with a work account: the app gives no number; journey ends. (FR-03)
- 2a. The question is about something else: the app says it only answers about leave days left; back to step 2. (FR-05)
- 3a. The app gets no number from Workday: the app says it is unavailable and to try again later; journey ends. (FR-04)
- 3b. The app finds a leave balance recorded in hours: see open question Q11 in functional-requirements.md.

```mermaid
flowchart TD
  s1["Step 1: Employee signs in with their work account"] --> s2["Step 2: Employee types a question about their leave days left"]
  s2 --> s3["Step 3: The app adds together every leave balance Workday holds for the employee"]
  s3 --> s4["Step 4: The app answers with that total"]
  s4 --> s5["Step 5: Employee reads the total"]
  s1 -.-> x1a["Step 1a: The employee is not signed in with a work account"]
  s2 -.-> x2a["Step 2a: The question is about something else"]
  x2a -.-> s2
  s3 -.-> x3a["Step 3a: The app gets no number from Workday"]
  s3 -.-> x3b["Step 3b: The app finds a leave balance recorded in hours"]
```

## Requirements not in any journey
None, because the journey above covers every requirement.
