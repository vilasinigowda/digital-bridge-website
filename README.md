# DIGITAL BRIDGE – ಡಿಜಿಟಲ್ ಬ್ರಿಡ್ಜ್

A bilingual English/Kannada front-end prototype for a village services portal.

## Features in this starter
- Four role choices: Citizen, Job Provider, Hospital Staff, Panchayat Officer.
- Employment: providers post jobs; citizens apply; provider dashboard can accept/reject.
- Healthcare: hospital staff add hospital/doctor/ambulance information; citizens request appointments; hospital staff accept/reject.
- Panchayat: officers publish schemes/notices; citizens submit applications; officers accept/reject.
- English/Kannada language toggle.
- Demo data is stored in the browser using localStorage.

## Run the website
1. Extract `digital_bridge_website.zip`.
2. Open the extracted `digital_bridge_website` folder.
3. Double-click `index.html` to open it in Chrome, Edge or Firefox.
4. Click Login, choose a role, and enter any non-empty username and password (Hospital Staff and Panchayat Officer also require a staff access code — see below).
5. Open the three sections from the dashboard.

You can also use Visual Studio Code:
1. Install Visual Studio Code.
2. Open the extracted folder (File → Open Folder).
3. Install the **Live Server** extension.
4. Right-click `index.html` and select **Open with Live Server**.

## Version 4 changes
- Renamed to Digital Bridge. Kannada now works on the whole Panchayat page (schemes, notices, applications). Hospital staff no longer see a "Send SMS" button.

## Version 3 changes
- **Role-based access:** Job Provider sees only Employment, Panchayat Officer only Panchayat, Hospital Staff only Healthcare. Citizens see all three. Other sections are blocked, even from the home page buttons.
- **Panchayat:** 16 sample schemes in 8 categories (including Gruha Lakshmi), a notice board, search and category filter, last dates with "days left" and automatic closing.
- **Scheme applications:** document confirmation, tracking ID (DB-XXXXXX), "Under review / Approve / Reject" with a reason, shown to the citizen under "My scheme applications".
- **Dashboards:** summary counts for providers, hospital staff and officers; CSV download of applications; job search; login stays active when the page is refreshed (until the tab is closed).
- Scheme amounts and rules are sample information: confirm with the Panchayat office before relying on them.

## Login and staff access codes
- **Citizen / Job Provider:** any non-empty username and password.
- **Hospital Staff / Panchayat Officer:** username, password **and an access code**.
  - Hospital Staff code: `HOSP@2026`
  - Panchayat Officer code: `PANCH@2026`
  - Change them at the top of `app.js` (`ACCESS_CODES`). After 5 wrong codes the login locks for 60 seconds.
- These codes live in front-end code, so anyone who opens the browser developer tools can read them. For real use, check codes on a server (Firebase Authentication + security rules).

## What is new
- **Sample data on first run:** 4 hospitals/health centres, 16 government schemes and 2 notices, 4 jobs, 4 blood donors (marked SAMPLE; replace with real local details; staff can Remove them). "Reset demo data" in the footer restores them.
- **Job eligibility criteria:** providers set minimum education, age range, experience and required skills. Citizens fill an application form; it is checked automatically and only people who meet every criterion can apply. Providers see each applicant's details.
- **Blood donor module:** donors register with consent (age 18–65, weight 45 kg+, 90-day gap after last donation); directory search by blood group and area; blood requests that list compatible available donors; hospital staff can verify/remove donors and mark requests fulfilled.

## Important limitations before real-world use
This starter stores information only in the current browser. Different users/devices will NOT share data. Login is not secure, and there is no server-side role protection. Do not enter real patient details, phone numbers, addresses, identity documents or other sensitive information.

Before deploying for a real village:
1. Create a Firebase project.
2. Add Firebase Authentication and Cloud Firestore.
3. Replace the demo login with real email/phone authentication.
4. Add server-side/security rules so each role can only manage its own records.
5. Add consent-based, verified blood donor records; do not publish donor personal details without permission.
6. Connect ambulance requests to verified local emergency contacts and clearly state service availability.
7. Test Kannada text, forms, accessibility and mobile layouts with local users.
8. Publish only verified government scheme information and official contact details.

## Suggested database collections
- users: uid, name, role, preferredLanguage
- jobs: title, description, location, wage, providerId, status
- jobApplications: jobId, citizenId, status, createdAt
- hospitals: name, address, phone, ambulancePhone
- doctors: hospitalId, name, availableDays, timings
- appointments: patientId, doctorId, requestedTime, pickupAddress, status
- bloodDonors: donorId, bloodGroup, area, consentStatus, verifiedBy
- schemes: title, details, eligibility, deadline, publishedBy
- schemeApplications: schemeId, citizenId, status
- notices: title, details, publishedBy, publishedAt

## Recommended next step
Build and test the front-end prototype first. Then connect Firebase before using it with real citizens or real health information.
YOU CAN CHECK THE LIVE WORKING WEBSITE HERE-https://vilasinigowda.github.io/digital-bridge-website/
