# **My Medication Tracker**, a SMART Patient App 

Link to app repository: https://github.com/lcruzsantiago/My-Medication-Tracker 

## Overview

**My Medication Tracker** is a demo application created to help patients avoid missing a medication dose through helping them keep track of their taken medications on a daily and weekly basis.

## Highlights

- My Medication Tracker is a patient-facing SMART application which uses synthetic patient data.
- The app uses a Patient Standalone Launch Mode.
- The app uses the SMART Health IT R4 sandbox as a server which provides demo patient resources.
- The app requests the patient, AllergyIntolerance, Condition, MedicationRequest, Immunization, and Observation resources.
- The app uses the authorized resources in order to allow patients to view their medications and create an International Patient Summary (IPS) with SMART Health Link.

## Launch instructions

- The first URL to click in order to visit the app: https://lcruzsantiago.github.io/My-Medication-Tracker/
- The app uses synthetic data from the SMART R4 FHIR sandbox, click the *Sign in* link, select a synthetic patient case, click *Login* and then *Approve* to use it in the app.
- The app is patient-facing and launches through using a patient standalone launch mode.
- Reviewers may select any synthetic test patient case to review the app, no other values or settings are required.
  
### Steps

1. Click this link to enter My Medication Tracker: https://lcruzsantiago.github.io/My-Medication-Tracker/
2. Click the Sign in button.
3. Select a synthetic patient case and click Login.
4. Click Approve.
5. If the synthetic patient which was selected had medications listed in the patient's EHR then the medication tracker will show a list of these medications.
   
### A successful launch

A successful launch will show the selected patient's name at the top of the screen after logging in using a patient case from the SMART R4 sandbox. 


## Files

| File | Purpose |
| --- | --- |
| `index.html` | The first page of the App. Shows an International Patient Summary and can create a SMART Health Link. |
|`home.html`|  Medication tracker and schedule. Also the page OAuth redirects to.|
| `launch.html` | Initiates patient standalone launch through calling `FHIR.oauth2.authorize()`. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Launch instructions and app requirement explanations |


## Requirement 1: Working app and clear purpose

### App purpose

The purpose of the app is to be a digital medication tracker which can help patients manage taking daily and weekly medications. This app aims to provide one solution to the problem of a patient accidentally missing a medication dose through helping users remember which medications they have and have not taken.

### Intended User

The intended user of the app is any patient which must manage their regularly taken medications.

### Changes from the starter app

The changes from the starter app is added functionality in being able to track medications. These functions include: 

- A way to sort which medications from the EHR are taken daily and weekly.
- A way to indicate which medications have been taken on that date.
- A way to view past taken medications.
  
Additional changes to the starter app include:

- Added graphic user interface across each page of the app through added background, buttons and boxes surrounding text. 

## Requirement 2: FHIR data retrieval and use

### Resources the app requests

The app requests to read a patient's:
- Patient
- Condition
- MedicationRequest
- Immunization
- Observation
- and AllergyIntolerance resources.

### How the app requests these resources

The app requests these resources in the scope of the app's authorization request. `FHIR.oauth2.authorize` contains each part of the authorization request: the clientid, the scope, the redirectUri and the issuer or `iss` which is the SMART health IT sandbox. 

### Relationships between app and requested resources 

The app sends the authorization request with the defined scope. Each requested resource has a `.read` after the resource which allows the app to access the requested FHIR resources without the ability to edit them, delete them, or create new resources.

### App use of returned data

The app requests resources in order to read the patient's name, read the patient's listed medications, and to create an International Patient Summary. 

## Requirement 3: SMART workflow and settings

### The SMART workflow

This app uses a SMART on FHIR workflow in order to authenticate the user's identity and authorize the app to read the user's patient resources. As this app uses a sandbox server only synthetic patient data is used for this workflow. 

### The SMART workflow configuration and authorization workflow

1. The patient opens the app and clicks *Sign in* in `index.html` through these lines of code: 

  ```html
    <ul>
        <li><a href="./launch.html">Sign in</a></li>
    </ul>
  ```

2. Once in `launch.html` the program indicates to the sandbox that this app is launching from a patient app through these lines of code: 

```js
  var launchOptions = [
      3, "", "", "AUTO",
      0, 0, 0,
      "", "", "", "", "", "", "",
      0, 1, ""
    ];
 ```

 ```js
    var sandboxIss = "https://launch.smarthealthit.org/v/r4/sim/"
      + btoa(JSON.stringify(launchOptions)).replace(/=+$/g, "").replace(/\+/g, "-").replace(/\//g, "_")
      + "/fhir";
  ```
3. The user is redirected to the SMART health IT sandbox through `FHIR.oauth2.authorize`.

This code also sends the information needed for the app's authorization request, the clientid, scope, redirectUri and iss:

  ```js
    FHIR.oauth2.authorize({
      clientId: "my_web_app",
      scope: "launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read     patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read",
      redirectUri: "home.html",
      iss: sandboxIss
})
```

4. User approves to allow the app to read the requested FHIR resources.

5. The user is redirected to the app's `home.html` page with the authorization code from the SMART sandbox. If the user chose not to allow the app authorization then an error is presented. 

6. In `home.html` the app exchanges the authorization code to receive an access token from the SMART health IT sandbox using `FHIR.oauth2.ready()` through fhirclient.

7. App uses the access token to read the patient resource to next show the patient's name and read the patient's medication request resources. 

  ```js
      FHIR.oauth2.ready()
      .then(function (client) {
        return client.patient.read()
  ```

The index.html page also uses a FHIR.oauth2.ready() function to obtain authorization. `loadSummary()` and `showSummary()` are used to read the Patient, Conditions, Allergies, MedicationRequest, Immunizations and Observations resources and display it to the user. The app can then use these resources to create an encrypted International Patient Health Summary with QR code and health link:


```js
            function loadSummary(client) {
      var id = client.patient.id;
      return Promise.all([
        client.patient.read(),
        search(client, "Condition", id),
        search(client, "AllergyIntolerance", id),
        search(client, "MedicationRequest", id),
        search(client, "Immunization", id),
        search(client, "Observation", id)
 ```

```js
      FHIR.oauth2.ready()
      .then(loadSummary)
      .then(showSummary)
```




### Diagram 

![Diagram of My_Medication_Tracker_SMART_Workflow_steps](https://github.com/user-attachments/files/36577487/My_Medication_Tracker_SMART_Workflow_Diagram.pdf)

| Component | Explanation |
| --- | --- |
| Launch type | My Medication Tracker uses the patient standalone launch flow. It starts with `FHIR.oauth2.authorize()`. Server information comes from the code starting with  ```js var sandboxIss = "https://launch.smarthealthit.org/v/r4/sim/" ``` and the code starting with`var launchOptions = [ 3, "", "", "AUTO",` defines the launch as a patient launch|
|FHIR server base URL (iss)| The FHIR server the app uses is the SMART Health IT R4 sandbox. The app discovers the server's authorization configuration through specifying the launch as a patient launch identifying the iss within  `launch.html `. |
| Client ID | The client ID is `"my_web_app"`. It differs from a client secret as it is a public ID of the app. It differs from an access token as it does not allow the app to read FHIR resources.|
| Scopes | `launch/patient` requests that the launch use patient context. `openid` requests the use of the OpenID standard for authentication of user identity.`fhirUser` is used with `openid` to request the patient's information represented with a FHIR resource. `patient/Patient.read` requests to read patient resource`patient/AllergyIntolerance.read` `patient/Condition.read` `patient/MedicationRequest.read` `patient/Immunization.read` and `patient/Observation.read` are also requested resources.|
| Redirect URI | The redirect URI is `home.html`. The link to this page is: https://lcruzsantiago.github.io/My-Medication-Tracker/home.html. This URL must match the URI specified in the authorization request as the server must have a valid address to redirect to. If the server did not have a valid redirect address the app would not function.|
| Starting authorization FHIR.oauth2.authorize() | This function within `launch.html` begins the authorization process through sending an authorization request. |
| Completing authorization | In `home.html` `FHIR.oauth2.ready()` completes the authorization workflow through exchanging the authorization code provided after redirect for an access token to read resources from patient's EHR.  `FHIR.oauth2.ready()` is also used within index.html to read the requested resources and create an International Patient Summary.|

### Library information

The app uses the SMART on FHIR JavaScript Library or [fhirclient](https://docs.smarthealthit.org/client-js/) library which is used for functions such as the ` FHIR.oauth2.authorize() ` function. 

## Requirement 4: Accurate and understandable information

### App presentation of information

The app provides descriptions of each main feature in the app.

### Handling missing data and communication of data limitations

There are several sections of the app which might handle missing information. 

- If a patient does not have any listed medications from their MedicationRequest resource the app will state: No current medications were found.

- If the app does not have prior medication tracking history for the patient this is described to the patient within the Medication history section of the app.

- A notice to users provided before the health summary which states limitations of the summary viewed within the app.

- If the app does not have data for a section of the health summary the app will state that there was no recorded information for the section with missing information.

  
## Requirement 5: Responsible development

### App use of synthetic data

The app exclusively uses synthetic patient data hosted on the SMART health IT sandbox. The app uses this data to demonstrate the app's features. 

### How the app protects secrets

The app does not currently handle any patient data which is not from the SMART health IT sandbox. The app uses SMART on FHIR for authentication and authorization of data which also ensures that the app does not receive a patient's password or login information to their EHR. The patient's International Patient Summary is encrypted within the app before being posted in the SMART Health Link demo API. The app currently stores all medication history locally in the user's browser for demo purposes.

### App implementation limitations

What the app does not currently do:

- Send medication reminders.
- Import medication dosage frequency information.
- Support personal use of the application.
- Validate the created International Patient Summary using FHIR R4 specification or HL7 IPS Implementation guide.

## Requirement 6: “Kill the Clipboard” feature

In addition to the app's medication tracking function, it also creates an International Patient Summary which can be viewed through a SMART health link and QR code. 

This summary supports CMS's *Kill the Clipboard* initiative which focuses on providing patients with the ability to share their health data with providers quickly and efficiently. You can read more about CMS's Kill the Clipboard initiative [here](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard).

### Information it uses and shares

 The app uses each requested FHIR resources: Patient, Condition, MedicationRequest, Immunizations, Observation, and AllergyIntolerance resources to create the International Patient Summary. 

### How it works 

Once the user chooses to create their International Patient Summary a SMART Health Link and QR code are created. The patient's summary is hosted on the SMART Health Link demo API for demo purposes. The user can then scan the QR code or use the link to share the IPS with a healthcare provider.

### How it reduces repeated data entry 

The International Patient Summary reduces repeated data entry through removing the need for a patient to enter their health history for each visited healthcare provider as it allows the user to quickly share their IPS with a healthcare provider through scanning the QR code created by the app. 

### What currently works and future improvements 

Currently the patient's International Patient Summary can be viewed through the SMART Health Link or QR code within the app. 

Future improvements to this feature include adding further detail within the summary viewed within the app, enhancing readability, and ensuring validation of the summary with the FHIR R4 specification and HL7 IPS Implementation guide.

## Acknowledgements 

This app was built upon the starter code Smart-App repository created by Will L [samoanGuy7](https://github.com/samoanGuy7) and can be found here:  https://github.com/samoanGuy7/Smart-App. This app was also created with the use of OpenAI's Codex. 

This app was created during HL7’s *Break The Code* 2026 Fall Build Sequence. *Break The Code* is a program led by HL7 International which helps students advance their knowledge and skills relating to HL7's FHIR standard through education and hands-on app development. Learn more about HL7’s Break The Code [here](https://info.hl7.org/break-the-code).


## References
- [fhirclient](https://docs.smarthealthit.org/client-js/)
- [Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)
- [Break the Code](https://info.hl7.org/break-the-code)
- [Additional information on app launch and authorization](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [Additional information on app launch used to explain launch/patient, openid and fhiruser scopes further](https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html)




