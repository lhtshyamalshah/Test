# User journeys: Leave tracker

An employee asks the leave tracker how many leave days they have left.

## Employee: find out leave days left
When: an employee wants to know how many leave days they have left.
Done when: the employee has that number.

1. Employee asks how many leave days they have left. (FR-01)
2. The app answers with that employee's number of leave days left. (FR-01)
3. Employee reads the number.

If things go differently:
- 1a. The app cannot tell which employee is asking: see open question Q4 in functional-requirements.md.
- 2a. The app has no number for the employee: see open question Q7 in functional-requirements.md.

```mermaid
flowchart TD
  s1["Step 1: Employee asks how many leave days they have left"] --> s2["Step 2: The app answers with that employee's number of leave days left"]
  s2 --> s3["Step 3: Employee reads the number"]
  s1 -.-> x1a["Step 1a: The app cannot tell which employee is asking"]
  s2 -.-> x2a["Step 2a: The app has no number for the employee"]
```

## Requirements not in any journey
None, because the journey above covers FR-01.
