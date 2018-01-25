To successfully run the Growth Charts Application on the FHIR server, we need to expose:
	1. Expose clinical data using FHIR patient and observation resources.
	2. Protect our clinical data through the SMART on FHIR Authorisation protocol.
One way of achieving this is by running the Growth Chart App in the debugging mode which does not require any authorisation protocols from the SMART on FHIR by pointing it to our FHIR base URL as shown below:

https://fhir.smartplatforms.org/apps/growth-chart/launch.html?
Where:
•	fhirServiceUrl={FHIR base URL of your unprotected server}
•	patientId={patient ID from your server}

When the Growth Chart App is launched successfully, it will fetch all the patient’s demographics and observations following the URL formats as shown below:

curl 'https://fhir-open-api.smartplatforms.org/Patient/1482713' -H 'Accept: application/json' and 

curl 'https://fhir-open-api.smartplatforms.org/Observation?subject%3APatient=1482713&name=3141-9%2C8302-2%2C8287-5%2C39156-5&_count=50' -H 'Accept: application/json' 
respectively.

The patient demographics displayed include the first and family name, postal address, email address, home and mobile phone numbers and sex. Other details/information of the patient are obtained through observation. Each component has a unique observation code and a unique code used in identifying each component is /are called LOINC code.

Logical Observation Identifiers Names and Codes (LOINC) are series of pre-determined codes used to store different types of medical data belonging to a patient is a generic resource type known as observation. The Growth Charts App uses these codes to query the SMART on FHIR to fetch and display patient’s medical data. Below are the lists of the LOINC codes and their corresponding component names.

**LOINC Codes** 	             

3141-9	                      Body Weight

8302-2	                      Body Height

8287-5	                      Head circumference

39156-5	                      Body Mass Index (BMI)

18185-9	                      gestAge

37362-1                       Bone Age

8306-3	                      Body Height Lying




