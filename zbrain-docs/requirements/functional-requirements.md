# Functional requirements: Leave tracker

## Purpose
A tiny leave tracker: an employee asks how many leave days they have left (S1). It is a new app (Q1).

## Users
| User type | What they do in the app |
| --- | --- |
| Employee | Signs in and asks how many leave days they have left. |

## Terms
| Term | Meaning |
| --- | --- |
| Leave days left | The one total of every leave balance an employee has in Workday, added together. |
| Workday | The HR system already in use that the app reads each employee's leave balances from. |

## Requirements

### Leave days left
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-01 | When an employee types a question in their own words about their leave days left, the app must answer with that number. | An employee types "How many leave days do I have left?" and the answer states one total. | S1, Q3, Q6 |
| FR-02 | The app must add every leave balance Workday holds for an employee into that employee's leave days left. | The total in the answer equals all of that employee's leave balances in Workday, added together. | Q2, Q8, Q10 |
| FR-04 | If the app gets no number from Workday, then the app must say the number is unavailable and to try again later. | An employee with no number recorded in Workday asks, and the answer says it is unavailable and to try again later. | Q7, Q8 |
| FR-05 | If an employee asks about something other than their leave days left, then the app must say it only answers about leave days left. | An employee asks about something else, and the answer says the app only answers about leave days left. | Q9 |

### Sign-in
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-03 | The app must require an employee to sign in with their work account before they ask. | A person who has not signed in with a work account gets no number. | Q4 |

## Must never
- The app must never show an employee another employee's number of leave days left. (Q4)

## Out of scope
- Use of the app by anyone other than employees: not in this version. (Q5)
- A separate number for each type of leave: not in this version. (Q6)
- Answers to questions about anything other than leave days left: not in this version. (Q9)

## Open questions
| Id | Question | Changes | Who answers | Answer | Date |
| --- | --- | --- | --- | --- | --- |
| Q1 | No existing app code was found. Is this a new app, or must the existing code be brought in first? | Purpose, all requirements | Requester | Requester: "Treat it as new". The requirements come only from what the requester tells us. | 27 Nov 2026 |
| Q2 | Where do the numbers of leave days left come from, and who keeps them up to date? | FR-02, Terms | Requester | Requester: "Existing HR system". The app reads the numbers from a system already in use. | 27 Nov 2026 |
| Q3 | How does an employee ask: by typing a question in their own words, or by opening the app? | FR-01 | Requester | Requester: "Types a question". The employee asks in their own words and gets an answer. | 27 Nov 2026 |
| Q4 | How does the app know which employee is asking, and whose numbers can that employee see? | FR-03, Must never | Requester | Requester: "Work account sign-in". The employee signs in with their work account and sees only their own number. | 27 Nov 2026 |
| Q5 | Besides employees, who else uses the app? | Users, Out of scope | Requester | Requester: "Employees only". | 27 Nov 2026 |
| Q6 | Is the answer one total, or a separate number for each type of leave? | FR-01, Terms, Out of scope | Requester | Requester: "One total". | 27 Nov 2026 |
| Q7 | What happens when the app cannot get an employee's number of leave days left from the HR system? | FR-04 | Requester | Requester: "Try again later". The app says the number is unavailable, including when none is recorded. | 27 Nov 2026 |
| Q8 | Which HR system holds the numbers of leave days left? | FR-02, FR-04, Terms | Requester | Requester: "Workday". | 27 Nov 2026 |
| Q9 | What happens when an employee types a question about something other than their leave days left? | FR-05, Out of scope | Requester | Requester: "Say what it does". The app says it only answers about leave days left. | 27 Nov 2026 |
| Q10 | If Workday keeps more than one leave balance for an employee, which balances make up the one total? | FR-02, Terms | Requester | Requester: "All balances". Every leave balance is added together. | 27 Nov 2026 |
| Q11 | Does Workday record any of these leave balances in hours, and if so, how do hours count as days? | FR-02, Terms | Requester | Open | 27 Nov 2026 |

## Sources
- S1: The request, 27 Nov 2026: "A tiny leave tracker: an employee asks how many leave days they have left. Keep the requirements to one short page."
- S2: Check for an existing app, 27 Nov 2026: no app code, uploaded files or earlier documents were found.
- S3: Requester's answers in chat, 27 Nov 2026, recorded against Q1 to Q10 in Open questions.
- S4: Requester's reply to Q11 in chat, 27 Nov 2026: "Make reasonable choices for everything still open and write them down as assumptions. Ask me no more questions and finish now." It gives no rule for hours, so Q11 stays Open.
