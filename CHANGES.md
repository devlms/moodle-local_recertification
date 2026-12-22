# Changes

## Unreleased

- In a right-to-left language the timeline's dots now sit on the right dates. They used to run the other way from the chart.
- On a phone, each learner reads as a card, so no column is cut off.
- Colours follow the site theme on Moodle 5.x.
- The pages follow a dark theme: greys, highlights and warnings use the theme's colours.

## 1.2.0 (2026-12-18)

Renamed from local_recertify to local_recertification, because an older project already used that name and a Moodle site can hold only one plugin per name. Features are the same. To Moodle this is a new plugin: it does not take over data or settings from local_recertify.

## 1.1.0 (2026-11-08)

Redesigned pages, same features.

- The status page has an expiry timeline: expired learners on the left, then today to a full period ahead, with the reminder window shaded.
- The counts are one sentence of filter links, and the due warning is a quiet line.

## 1.0.0 (2026-11-08)

First stable release.

- A reset that fails rolls back cleanly. Before, the open transaction swallowed every later reset in the same run and failed again every night.
- The snapshot of what a reset removes is taken inside the same transaction.
- Courses whose completion can come back by itself (a date, an enrolment duration or another course is enough) cannot be turned on, and the task skips them with a message.
- At most 200 resets per run across the site.
- Deleting a course removes its settings, history and reminder records.
- Course names with "&" show correctly in reminder and expiry messages.
- Privacy: the completion time on reminder records is declared.
- The README says which activities are not reset.
- CI covers Moodle 4.5, 5.0, 5.1, 5.2 and 5.3 on PostgreSQL and MariaDB.

## 0.1.0 (2026-11-04)

First alpha.
