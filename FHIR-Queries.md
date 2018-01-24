
## **Introduction**
Even though FHIR only supports Level 2 of the RSET Maturity model, it is described as a RESTful specification based on common industry level of the term REST. FHIR is reliant on the standardisation of interfaces and resource structures which important in ensuring the consistent interoperability across different systems. 
The FHIR resources are describe as set of operations which are referred as interactions by the API on resources where each resource instances are manged in collection of their type. These interactions are defined in three categories namely Instant Level Interactions, Type Level Interactions and the Whole System Interactions. Below are the examples of each Interactions:

**Instance Level Interactions**

update:		update an existing resource by it ID (or create it if it is new).

read:		Read the current state of the resource.

vread:		Read the state of a specific version of the resources.

patch:		update an existing resource by posting a set of changes to it.

delete:		delete a resource.

**Type Level Interactions**

Create:		create a new resource with a server assigned ID.

Search :	search the resource type based on some filter criteria.

History:	retrieve the change history for a particular resource type.

**Whole System Interactions**
***

Capabilities:		get capability statement for the system.

Batch/transaction:	update, create or delete a set of resources in a single interaction.

### **Style Guide**
The above mentioned interactions are presented in a standard URL style. This is defined as shown below:

VERB [base]/[type]/[id] {?_format=[mime-type]}

The possible insertion values are:

VERB:		HTTP

base:		the service base URL

mime-type:	the mime type

type:		the name of s resource type (eg Patient)

id:		the logical Id of a resource

vid:		the version ID of a resource

compartment:	the name of a compartment

parameters 	URL parameters as defined for the particular interaction.

Content surrounded by [] is mandatory and content surrounded by {} is optional. The mime-type for the FHIR resources is application/fhir+xml   or application/fhir+json.

**CREATE**

To create a new resource in a server-assigned location, the “create” interaction is used. However, if the client wants to have control of the newly submitted id resource, then the “update” interaction should rather be used. The create interaction is performed by an HTTP POST command as shown:
  POST [base]/[type] {?_format=[mime-type]}
 
**VARIANT SEARCHES**

The compartment can be searched for either all possible resources or for a particular resource type, respectively:

  GET [base]/[Compartment]/[id]/{*?[parameters]{&_format=[mime-type]}}

  GET [base]/[Compartment]/[id]/[type]{?[parameters]{&_format=[mime-type]}}

For example, to retrieve all the observation resources for a particular LOINC code associated with a particular encounter:

  GET [base]/Encounter/23423445/Observation?code=2951-2  {&_format=[mime-type]}

It is also possible to search across multiple resource types:

  GET [base]?_type=Condition,Observation&[parameters]{&_format=[mime-type]}


The FHIR RESTful API is been demonstrated below for patient demographics observations given the patient ID as ABDUL.

For patient demographics, the URL will be: https://api.hspconsortium.org/hspcdemo/open/Patient/ABDUL.

And for the observation is https://api.hspconsortium.org/hspcdemo/open/Observation?patient=ABDUL&code=58941


The code below is for the SMART on FHIR JavaScript Client which is used in obtaining the patient's demographics and observations respectively:


function getPatientName (pt) {  

  if (pt.name) {

    var names = pt.name.map(function(name) {

      return name.given.join(" ") + " " + name.family.join(" ");

    });

    return names.join(" / ")

  } else {

    return "anonymous";

  }

}

function displayPatient (pt) {

  document.getElementById('patient_name').innerHTML = getPatientName(pt);

}

function displayObservation (observation) {

  var table = document.getElementById("obs_table");

  var row = table.insertRow(1);

  var cell1 = row.insertCell(0);

  var cell2 = row.insertCell(1);

  cell1.innerHTML = observation.code.coding[0].code;

  cell2.innerHTML = observation.valueQuantity.value;

}

var demo = {

    serviceUrl: "https://api.hspconsortium.org/hspcdemo/open",

    patientId: "BILIBABY"

};


// Create a FHIR client (server URL, patient id in `demo`)

var smart = FHIR.client(demo),

    pt = smart.patient;

// Create a patient banner by fetching + rendering demographics

smart.patient.read().then(function(pt) {

  displayPatient (pt);

});


// A more advanced query: search for active Prescriptions, including med details

smart.patient.api.fetchAll({type: "Observation"})

.then(function(results, refs) {

  results.forEach(function(observation){

    displayObservation(observation);

  });

});



**Reference:** https://www.hl7.org/fhir/http.html

           https://healthservices.atlassian.net/wiki/spaces/HSPC/pages/63799341/How+to+query+for+Observations






***
