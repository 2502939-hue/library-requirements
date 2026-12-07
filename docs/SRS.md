# Software Requirements Specification (SRS)
## Online Library System

## 1. Introduction

The Online Library System is designed to help university students and staff search the library catalogue, borrow and return books, reserve books, receive reminders and manage overdue fines. Librarians will manage book records and borrowing activities.

## 2. Version History

| Version | Date | Author | Approver | Change |
|---|---|---|---|---|
| 0.1 | 07-Dec-2026 | Neha Qamar | — | Initial draft of 13 requirements |
| 1.0 | 07-Dec-2026 | Neha Qamar | Library Director | Baseline approved |

## 3. Requirements

| ID | Requirement | Type | MoSCoW | Source | Acceptance Criteria | Status |
|---|---|---|---|---|---|---|
| REQ-001 | The system shall allow a visitor to register as a member using name, member ID and email. | Functional | Must | Librarian interview | A duplicate member ID is rejected; a confirmation email is sent. | Approved |
| REQ-002 | The system shall allow a registered member to log in with email and password. | Functional | Must | Student survey | After 3 failed attempts the account is locked for 15 minutes. | Approved |
| REQ-003 | The system shall allow a member to search the catalogue by title, author or ISBN. | Functional | Must | Student survey | A partial title returns matching books; no match shows "No results found". | Approved |
| REQ-004 | The system shall allow a registered member to borrow up to 5 books at a time. | Functional | Must | Librarian interview | A 6th borrow is refused with a message. | Approved |
| REQ-005 | The system shall allow a librarian to record the return of a book and mark it available. | Functional | Must | Issue-desk observation | After return, the book shows as Available in search. | Approved |
| REQ-006 | The system shall set a loan period of 14 days and display the due date. | Functional | Must | Library policy document | Due date = borrow date + 14 days and is shown on the borrow confirmation. | Approved |
| REQ-007 | The system shall charge a fine of Rs. 20 per day for each day a book is overdue beyond a 3-day grace period. | Functional | Should | Workshop (conflict resolved) | Fine = Rs. 20 × (days late − 3), minimum 0. A book 5 days late costs Rs. 40. | Approved |
| REQ-008 | The system shall email a reminder to the member 2 days before the due date. | Functional | Should | Student survey | Email is sent 48 hours before the due date. | Approved |
| REQ-009 | The system shall allow a member to reserve a book that is currently on loan. | Functional | Should | Student survey | Member is notified when the book is returned; reservation is held for 2 days. | Approved |
| REQ-010 | The system shall allow a librarian to add, edit and remove catalogue records. | Functional | Must | Librarian interview | A new record appears in search results immediately after saving. | Approved |
| REQ-011 | The system shall display search results within 3 seconds for 95% of queries on a catalogue of up to 50,000 records. | Non-functional | Should | Workshop with IT team | A load test shows the 95th percentile response time is 3 seconds or less. | Approved |
| REQ-012 | The system shall suggest up to 5 books based on a member's borrowing history. | Functional | Could | Workshop | Suggestions exclude books the member already borrowed. | Approved |
| REQ-013 | The system shall provide a native mobile app. | Functional | Won't (this release) | Student survey | Not applicable: deferred to a later release. | Deferred |

## 4. Scope

The system will provide online library services including member registration, login, catalogue search, book borrowing, book returns, reservations, overdue fines, email reminders and book suggestions.

The native mobile application is excluded from the current release and deferred to a future release.

## 5. Stakeholders

| Stakeholder | Interest |
|---|---|
| Students and staff (members) | Easy search, fair fines and reminders |
| Librarians | Strict control of loans and fines, simple catalogue management |
| Library Director | Approves the baseline and controls cost and schedule |
| IT Team | Feasible and maintainable design |

## 6. Baseline Approval

Version 1.0 represents the approved requirements baseline for the Online Library System. Any changes to the approved requirements after baselining must follow the change control process.

**Baseline Version:** 1.0

**Approver:** Library Director

**Project:** Online Library System
