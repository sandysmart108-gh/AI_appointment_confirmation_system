# CareFirst Health - AI Appointment Confirmation System

## Overview

This project demonstrates an AI-powered healthcare appointment workflow built using Make.com, Google Gemini AI, Gmail, and a custom HTML form.

Patients can submit an appointment request through a web form, and the system automatically:

1. Receives the form submission
2. Performs AI-based spam validation
3. Generates a personalized appointment confirmation email
4. Sends the email to the patient
5. Sends a notification email to the clinic administrator

---

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Make.com
- Google Gemini AI
- Gmail

---

## Form Fields

- Full Name
- Email Address
- Age
- Primary Concern
  - General Checkup
  - Dental
  - Ortho
  - Mental Health
- Preferred Appointment Slot

---

## Workflow

```text
Patient Form
     |
     v
Make Webhook
     |
     v
Gemini AI Spam Detector
     |
     v
Filter (VALID Only)
     |
     v
Gemini AI Email Generator
     |
     v
Patient Confirmation Email
     |
     v
Admin Notification Email
```

---

## AI Features

### 1. Spam Detection

Gemini AI analyzes:

- Fake names
- Disposable email domains
- Unrealistic age values
- Nonsensical submissions

Only valid submissions continue through the workflow.

### 2. Personalized Email Generation

Gemini AI generates appointment confirmation emails using:

- Patient name
- Appointment concern
- Preferred slot
- Concern-specific pre-visit instructions

---

## Admin Notification

For every valid appointment request, the clinic administrator receives an email containing:

- Patient Name
- Email Address
- Age
- Concern
- Preferred Appointment Slot

---

## Production Improvements

If this solution were deployed in production, the following enhancements would be added:

### 1. Database Storage

Store patient submissions in a secure database for reporting and appointment management.

### 2. Authentication & Security

Implement:

- CAPTCHA
- Rate limiting
- Input sanitization
- HIPAA-compliant data handling

### 3. Calendar Integration

Integrate with:

- Google Calendar
- Outlook Calendar
- Clinic scheduling software

to automatically reserve appointment slots.

---

## Demo Flow

1. Open the CareFirst Health form.
2. Submit appointment details.
3. AI validates the submission.
4. AI generates a personalized confirmation email.
5. Patient receives the email.
6. Administrator receives a notification email.

---

## Author

Built as part of an AI Automation Workshop using Make.com and Google Gemini AI.
