# *My Medication Tracker*, a SMART Patient App 

My Medication Tracker is an application created for patients to help them avoid missing a medication dose through helping them keep track of their taken medications on a daily and weekly basis.

## 💡 Highlights

- My Medication Tracker is currently a demo
- The app uses a Patient Standalone Launch Mode 
- The app uses the SMART Health IT R4 sandbox as a server which provides demo patient resources
- The app requests the patient, AllergyIntolerance, Condition, Medication Request, Immunization, and Observation resources
- The app uses the authorized resources in order to allow patients to view their medications and create a International Patient Summary with SMART Health Link.

## 📌 Launch instructions

- Visit the app through opening this URL: https://lcruzsantiago.github.io/My-Medication-Tracker/
- The app uses synthetic data from the SMART R4 FHIR sandbox, click the *Sign in* link, select a synthetic patient case, click *Login* and then *Approve* to use it in the app.
- The app is patient facing and launches through using a patient standalone launch mode.
- Reviewers may select any synthetic test patient case to review the app, no other values or settings are required.
  
### ✅ Steps

1. Click this link to enter My Medication Tracker: https://lcruzsantiago.github.io/My-Medication-Tracker/
2. Click the Sign in button
3. Select a synthetic patient case and click Login
4. Click Approve
5. If the synthetic patient which was selected had medications listed in the patient's EHR then the medication tracker will show a list of these medications.
   
### 🎉 A successful launch

A successful launch will show the selected patient's name at the top of the screen after logging in using a patient case from the SMART R4 sandbox. 

## Requirement 1

### App purpose

The purpose of the app is to be a digital medication tracker which can help patient's manage taking daily and weekly medications. This app aims to provide one solution to the problem of a patient accidentally missing a medication dose through helping users remember which medications they have and have not taken.

### Intended User

The intended user of the app is any patient which must manage their regularly taken medications.

### Changes from the starter app

The changes from the starter app is added functionality in being able to track medications. These functions include: 

- A way to sort which medications from the EHR are taken daily and weekly.
- A way to indicate which medications have been taken on that date.
- A way to view past taken medications.
  
Additional Changes to the starter app include:

- Added graphic user interface across each page of the app through added background, buttons and boxes surrounding text. 

## Requirement 2

### The resources the app requests

The app requests to read a patient's:
- Condition
- MedicationRequest
- Immunizations
- Observation
- and AllergyIntolerance resources.

### How the app requests these resources

The app requests these resources in the scope of the app's authorization request. FHIR.oauth2.authorize contains each part of the authorization request: the clientid, the scope, the redirectUri and the issuer or iss which is the SMART health IT sandbox. 

### The relationships between the app and requested resources 

The app sends the authorization request with the defined scope. Each requested resource has a .read after the resource which shows that the app will only view the requested resources without editing them. 

### App use of returned data

The app requests resources in order to read the medications listed in a patient's record and to create an international health summary. 

## Requirement 3

## Requirement 4

## Requirement 5

## Requirement 6


## 📂 Files

| File | Purpose |
| --- | --- |
| `index.html` | The first page of the App and OAuth redirect target. Shows an International Patient Summary and can create a SMART Health Link. |
|`home.html`|  Medication tracker and schedule. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## How to publish and verify:

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://lcruzsantiago.github.io/My-Medication-Tracker/` |
| Medication tracker home | `https://lcruzsantiago.github.io/My-Medication-Tracker/home.html` |
| Patient sign-in | `https://lcruzsantiago.github.io/My-Medication-Tracker/launch.html` |

## Patient sign-in details

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
