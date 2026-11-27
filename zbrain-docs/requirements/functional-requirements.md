# Functional requirements: Leave tracker

## Purpose
A tiny leave tracker: an employee asks how many leave days they have left (S1). No existing app code was found, so these requirements rest on the request alone (S2).

## Users
| User type | What they do in the app |
| --- | --- |
| Employee | Asks how many leave days they have left. |

## Terms
| Term | Meaning |
| --- | --- |
| Leave days left | The number of leave days an employee still has. |

## Requirements

### Leave days left
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-01 | When an employee asks how many leave days they have left, the app must answer with that number. | An employee asks, and the app answers with that employee's number of leave days left. | S1 |

## Must never
None, because no source states a prohibition. Q4 asks whose numbers an employee can see.

## Out of scope
None, because nobody has excluded anything.

## Open questions
| Id | Question | Changes | Who answers | Answer | Date |
| --- | --- | --- | --- | --- | --- |
| Q1 | No existing app code was found. Is this a new app, or must the existing code be brought in first? | Purpose, all requirements | Requester | Open | 27 Nov 2026 |
| Q2 | Where do the numbers of leave days left come from, and who keeps them up to date? | FR-01, Users | Requester | Open | 27 Nov 2026 |
| Q3 | How does an employee ask: by typing a question in their own words, or by opening the app? | FR-01 | Requester | Open | 27 Nov 2026 |
| Q4 | How does the app know which employee is asking, and whose numbers can that employee see? | FR-01, Must never | Requester | Open | 27 Nov 2026 |
| Q5 | Besides employees, who else uses the app? | Users, requirements | Requester | Open | 27 Nov 2026 |
| Q6 | Is the answer one total, or a separate number for each type of leave? | FR-01, Terms | Requester | Open | 27 Nov 2026 |
| Q7 | What happens when the app has no number of leave days left for an employee? | FR-01, requirements | Requester | Open | 27 Nov 2026 |

## Sources
- S1: The request, 27 Nov 2026: "A tiny leave tracker: an employee asks how many leave days they have left. Keep the requirements to one short page."
- S2: Check for an existing app, 27 Nov 2026: no app code, uploaded files or earlier documents were found.
