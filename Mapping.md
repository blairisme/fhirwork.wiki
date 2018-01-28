This text describes the mapping between FHIR and OpenEHR:

## FHIR: 
Objects in FHIR are stored using a generic resource type called
observation. Observations are used to store different types of medical data
belonging to a patient such as blood pressure, x-ray results, height, and weight.
These test results are identified by a series of pre-determined codes called
Loink codes.
Using SMART on FHIR we can make queries of the type "get me this observation
where the name of the test matches this Loink code"

## OpenEHR:
In OpenEHR there are concrete objects that are stored in tree like
structures. For example if the root of the tree/the name of the class
is "blood pressure" there can be a leaf node called "cystic blood pressure"
which is a type of blood pressure.

## Archetype Query Language (AQL):
A declarative query language developed specifically for expressing queries used for searching and retrieving the clinical data found in archetype-based EHRs. It is applied to the openEHR EHR Reference Model (RM) and the openEHR clinical archetypes, but the syntax is independent of applications, programming languages, system environment, and storage models. The minimum requirement for data to be querying with AQL (including with archetype structures and terminology) is for the data to be marked at a fine granularity with the appropriate archetype codes and terminology codes. This may be native openEHR-structured data, or legacy system data to which the relevant data markers (mainly archetype paths and terminology codes) have been added. Unlike other query languages, such as SQL or XQuery, AQL expresses the queries at the archetype level, i.e. semantic level, other than at the data instance level. This is the key in achieving sharing queries across system boundaries or enterprise boundaries.

Reference: https://www.openehr.org/releases/QUERY/latest/docs/AQL/AQL.html
## Mapping:
There is an awkward mismatch between FHIR and OpenEHR objects. We want to allow 
a mapping between these two in order to make use of FHIR's data visualization tools.
To achieve this we need to come up with a configurable and scalable mapper that 
translates FHIR queries into AQL queries in order to retrieve data from OpenEHR.


![](https://imgur.com/LNNdfra)

