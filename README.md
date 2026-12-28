# Palmcrest Dental Clinic: Appointment Reminder and Feedback Automation
![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?logo=n8n&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-Emails-EA4335?logo=gmail&logoColor=white)
![Google Forms](https://img.shields.io/badge/Google%20Forms-Feedback-7248B9?logo=googleforms&logoColor=white)

Two n8n workflows that remind patients about appointments and ask for feedback after their visit.

## 🩺 Business problem

Palmcrest is a family dental practice in Ibadan, Nigeria, seeing about 120 patients a week. About 16% of booked patients do not show up, partly because reminder calls are skipped on busy days. Feedback is rarely collected, so complaints can reach the public before the clinic hears them.

## ⚙️ Solution

```mermaid
flowchart LR
  A[(Appointments sheet)] --> R[Reminder workflow, 9am]
  R --> E1[Reminder email]
  R -->|reminder_sent = Yes| A
  A --> F[Feedback workflow, 10am]
  F --> E2[Feedback request email]
  F -->|feedback_sent = Yes| A
  E2 --> G[Google Form]
  G --> S[(Responses sheet)]
```

**Tools:** n8n Cloud, Google Sheets, Gmail, Google Forms.

## 🎬 Demo video

[Watch the demo](https://drive.google.com/file/d/15x_dbUktVB_tikMAS35Bnf3EKgPFFzV4/view?usp=sharing)

## 📸 Screenshots

### Appointment reminder workflow
![Appointment reminder workflow](screenshots/01-reminder-workflow.png)

### Feedback request workflow
![Feedback request workflow](screenshots/02-feedback-workflow.png)

### Successful Feedback scheduled run
![Successful Feedback scheduled run](screenshots/03-feedback-scheduled-run.png)

### Successful Reminders scheduled run
![Successful Reminder scheduled run](screenshots/03-reminders-scheduled-run.png)

### Reminder email
![Reminder email](screenshots/04-reminder-email.png)

## ✔️ Workflows

Both run daily on Africa/Lagos time.

| | Appointment reminders | Feedback requests |
|---|---|---|
| Runs | 9:00 | 10:00 |
| Selects | Tomorrow, Booked or Confirmed | Yesterday, Completed |
| Skips | `reminder_sent` = Yes | `feedback_sent` = Yes |
| Sends | Date, time, dentist, address | Booking ID and form link |
| Records | `reminder_sent` = Yes | `feedback_sent` = Yes |

Rows are updated by `booking_id`, and only after Gmail accepts the email.

## 🔍 Error handling

- Missing email: staff receive an alert to call the patient.
- Failed send: staff receive an alert and the row is not marked as sent.
- Google Sheets steps retry on failure.
- A separate error workflow emails staff if a scheduled run fails.

## Data

Appointment columns: `booking_id`, `patient_name`, `email`, `phone`, `treatment`, `dentist`, `appointment_date`, `appointment_time`, `status`, `reminder_sent`, `feedback_sent`.

The feedback form collects Booking ID, a rating from 1 to 5 and an optional comment. All patient data and the clinic street address are test values.

## Testing

| Test | Result |
|---|---|
| Correct patients selected for each workflow | Passed |
| Cancelled appointments receive no reminder | Passed |
| Second run sends no duplicate patient emails | Passed |
| Missing and invalid email addresses | Passed |
| Form response saved to its sheet | Passed |
| Scheduled (not manual) runs | Passed |
| Error workflow on a real failure | Not yet tested |

## 🚧 Limitations

- The n8n Cloud trial ends around 10 January 2027. The workflows stop then unless upgraded.
- A failed daily run is not automatically caught up the next day.
- Bookings made for the next day after 9:00 get no reminder.
- An email Gmail accepts can still bounce later.
- The front desk alert for a missing email repeats if the workflow is run again that day.

## 💡 Lessons learned

- Check what n8n actually receives from a sheet before building date filters.
- Test one step at a time, especially before anything sends email.
- Run a workflow twice to prove it will not send duplicates.
- Publishing and a real scheduled run are different checks from a manual test.

## Future improvements

- SMS or WhatsApp reminders.
- Confirm or reschedule links in the reminder.
- Alerts to staff for low ratings.

## Credits

Built by ORKEGHEN FRANKLYN FANEN, with step-by-step guidance from an AI assistant (Claude).

## 📬 Contact

**ORKEGHEN FRANKLYN FANEN**

- ✉️ Email: (orkeghenfranklyn@gmail.com)
- 💼 LinkedIn: (http://www.linkedin.com/in/franklyn-orkeghen-34bb40441)
