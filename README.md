# Tzaad Kadima | Service Analytics \& Process Automation

B.Sc. Capstone Project · Industrial Engineering \& Management · Azrieli College of Engineering Jerusalem · 2026

I developed Tzaad Kadima, an accessible event registration system for the **Jerusalem Institute for the Blind**, a nonprofit organization serving people who are blind or have low vision. Participants register through WhatsApp. Staff use a web portal to manage registrations, track payment status and respond to requests.

In a single-event pilot, registration averaged **2.51 minutes** across 21 completed WhatsApp sessions, **about 75% less time** than the estimated 10 minutes by phone.

[**Watch Tzaad Kadima in action (MP4, \~90 seconds)**](Tzaad-Kadima-Service-Analytics-and-Process-Automation.mp4)

[!\[Open the project video showing the WhatsApp menu and the dashboard in the staff portal](preview.png)](Tzaad-Kadima-Service-Analytics-and-Process-Automation.mp4)

## My Contribution

* Analyzed service data using R to identify operational inefficiencies and recurring inquiry patterns.
* Collaborated with organizational stakeholders to gather requirements and define measurable KPIs.
* Developed the management platform and WhatsApp chatbot using AI-assisted development tools.
* Conducted end-to-end testing, evaluated pilot results and prepared system documentation.

## What the data revealed

Staff announced events on WhatsApp, took registrations by phone and recorded bookings in Excel or messages. With records spread across several places, staff struggled to track payments and confirm availability.

We analyzed **241 incoming calls in R** and mapped the registration process with staff.

* **95.2%** of the 211 answered calls lasted three minutes or less.
* **69.1%** of the 136 inquiries with a recorded subtopic concerned opening hours or prices.

Even when participants had all the information they needed, they still had to call to reserve a place. Tzaad Kadima brings event details and registration into the same WhatsApp conversation.

## How registration works

1. **Choose an event.** Participants browse events and enter their details using short Hebrew menus designed for screen readers.
2. **Reserve a place.** The system checks availability and prevents duplicate bookings. If an event is full, the participant joins the waiting list.
3. **Confirm payment.** For paid events, the bot sends an external payment link. Staff verify payment and update the booking. The bot then confirms registration.
4. **Get help when needed.** Participants can ask for help through WhatsApp. Staff review the request on the portal’s Requests page and record how they resolved it.

The staff portal includes a **dashboard** that summarizes events, registrations, payment status and open requests. Staff use separate pages to manage events, update registrations and handle requests. The portal and chatbot share a PostgreSQL database, so both show the same booking and payment status.

## Pilot results

The pilot covered **23 bookings for 28 people**, including companions. We evaluated five operational KPIs against targets set before the event.

|Metric|Target|Pilot result|
|-|-|-|
|Average registration time|5 minutes or less|**2.51 minutes** across 21 complete chats|
|Payment records updated within one business day|At least 95%|**23 of 23**|
|Referred requests handled by staff|At least 95%|**8 of 8**, all on the same day|
|Requests open at day’s end|5 or fewer on average|**0** on each of the 10 pilot days|
|Data categories available and up to date|100%|**5 of 5** — event details, bookings, payments, capacity and requests|

We measured time from the start of registration to the confirmation message in 21 chats with both timestamps. The previous phone process had no comparable time logs, so the estimated saving is preliminary.

### Participant and staff feedback

Twenty people rated the chatbot on a five-point scale.

|Ease of use|Accessibility|Overall satisfaction|
|:-:|:-:|:-:|
|**4.85 / 5**|**4.80 / 5**|**4.75 / 5**|

Thirteen respondents reported full task completion and seven reported partial success. This highlighted the need to keep human support available. Three staff members reported less manual work.

## Project team and tools

**Shir Yitzhak and Matan Moshe**

We worked with staff to define requirements and tested the menus with users who are blind or have low vision. Their feedback helped us refine the wording. After end-to-end testing and the pilot, we handed the system and maintenance guide over to the nonprofit.

|Area|Tools and implementation|
|-|-|
|Service analytics|Google Forms for call logging, R for call patterns, pilot KPIs and survey analysis|
|Data management|PostgreSQL on Supabase for registration records, SQL for measuring completion times|
|Participant interface|WhatsApp Cloud API with rule-based menus and automated registration checks|
|Staff interface|React web portal deployed on Vercel, with a dashboard, role-based access and CSV exports|
|Development and testing|Cursor for AI-assisted development and testing|

## Confidentiality

This portfolio includes a case study and a project video with personal details removed. The source code, participant records and internal documentation remain private.

