
### **OVERVIEW**
OpenEHR is an “open standard to create really flexible, gutter-proof (maintainable in the long term at large scale with low cost), interoperable EHRs”. It is an open source that supports many technologies including Java, Python, .Net among others.
The openEHR uses Archetypes to facilitate data querying using the Archetype Querying Language (AQL) which is defined in the Archetype Definition Language (ADL). The archetypes contain important elements that are useful in the database design and implementation. These include multi-axial identifier (openEHR-EHR-OBSERVATION.blood_pressure.v1), node path eg path to systolic BP (/data[at0001]/events[at0006]/data[at0003]/items[at0004]/value) and node identifier ( atNNNN ). Additionally, the archetype ID and the node path can be combined to create a unique semantic identifier. 
The openEHR combines archetypes that are useful in representing clinical documents. The openEHR is defined in XML and it can be used directly used by EHR software for indexing data, querying, generating UIs and validating data among other things.

### **DATA STORAGE DESIGN**

OpenEHR is very flexible and therefore does not define how it users store their data. However, it more concerned with the structural and semantic consistency as defined by the archetypes which will lead to the storage of data this easy to access, process and query. Elements such as the path, template id, node id and archetype id are important for data querying.

### **DATA QUERYING**

Archetype Query Language (AQL): “This is a declarative query language developed specifically for expressing queries used for searching and retrieving the clinical data found in archetype-based EHRs.” AQL uses similar syntax like that of Structured Query Language (SQL) and therefore is considered as the SQL for EHRs. Below is the brief description of the most frequently used causes in the AQL syntax which are used to locate data values or nodes within archetypes:

**SELECT** clause uses openEHR path syntax to point at the expected archetypes, elements, or data values that need to be returned.

 **FROM** clause uses containment mechanisms indicating the scope of the query data source. 

**WHERE** clause utilises archetype path to set query criteria on archetypes or any node within the archetypes.
Using archetype ID and node path, high BP data can be obtained through this query:

`SELECT
 obs/data[at0001]/events[at0006]/data[at0003]/items[at0004]/value/magnitude, obs/data[at0001]/events[at0006]/data[at0003]/items[at0005]/value/magnitude 
FROM 
EHR [ehr_id/value=$ehrUid] CONTAINS  COMPOSITION [openEHR-EHR-COMPOSITION.encounter.v1] CONTAINS   OBSERVATION obs [openEHR-EHR-OBSERVATION.blood_pressure.v1] 
WHERE 
obs/data[at0001]/events[at0006]/data[at0003]/items[at0004]/value/magnitude >= 140 OR obs/data[at0001]/events[at0006]/data[at0003]/items[at0005]/value/magnitude >= 90`


### **EHRServer Queries**

Another way of obtaining data from the openEHR is the use of the EHRServer queries also known as path-based queries. This achieved by using the query builder to specify the details of the data required. The name and the composition of the data must be specified whilst the attribute with the corresponding values must be selected from the dropdown list and after selecting the criteria and conditions, the server will provide all the data needed in either an XML or Jason format. 
To obtain clinical documents with BP, the following is generated when using the EHRServer query builder:

{  "uid": "9c5da334-4b81-4d60-92e2-aa96a722b4ac", 
 "name": "Documents with high BP", 
 "format": "xml", 
 "type": "composition", 
 "criteriaLogic": "OR",  
"criteria": [    
  {      
         "archetypeId": "openEHR-EHR-OBSERVATION.blood_pressure.v1",      
         "path": "/data[at0001]/events[at0006]/data[at0003]/items[at0004]/value",      
         "conditions": {        
"magnitude": { "gt": [ 140 ] },        
"units": { "eq": "mm[Hg]" }    
  }   
    },     
    {      
           "archetypeId": "openEHR-EHR-OBSERVATION.blood_pressure.v1",     
           "path": "/data[at0001]/events[at0006]/data[at0003]/items[at0005]/value",      
           "conditions": {       
 "magnitude": { "gt": [ 90 ] },       
 "units": { "eq": "mm[Hg]" }     
 }   
             }  
          ]
    }

The above code will produce a result in an XML format as shown below:

`<list>  
<compositionIndex id="8">    
<archetypeId>openEHR-EHR-COMPOSITION.signos.v1</archetypeId>    
<category>event</category>     
<dataIndexed>true</dataIndexed>     
<ehrId>11111111-1111-1111-1111-111111111111</ehrId>      
<startTime>2015-08-14 03:06:44.0 EDT</startTime>     
<subjectId>11111111-1111-1111-1111-111111111111</subjectId>     
<templateId>Signos</templateId>     
<uid>e152b2c2-7dbe-44b6-9ec6-2cd698561140</uid>   
</compositionIndex>   <compositionIndex id="9">    
<archetypeId>openEHR-EHR-COMPOSITION.signos.v1</archetypeId>    
<category>event</category>    
<dataIndexed>true</dataIndexed>    
<ehrId>11111111-1111-1111-1111-111111111111</ehrId>     
<startTime>2015-08-14 03:07:06.0 EDT</startTime>    
<subjectId>11111111-1111-1111-1111-111111111111</subjectId>     
<templateId>Signos</templateId>   
 <uid>f0a8d192-0f68-4501-8373-f954a47a7385</uid>  
 </compositionIndex>  
... 
</list>`




Reference:   
https://www.slideshare.net/pablitox/design-and-implementation-of-clinical-databases-using-openehr?from_action=save
http://www.openempi.org/confluence/display/openempi227/Query+Client+Registry+for+Patient+Information+By+Demographic+Attributes   
https://openehr.atlassian.net/wiki/spaces/spec/pages/4915244/Archetype+Query+Language+Description

