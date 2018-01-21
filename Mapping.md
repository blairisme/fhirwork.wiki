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

## Annotation Query Language (AQL):
A query language used for building extractors that pull structured information from unstructured or semistructured text.

The syntax of AQL is similar to that of SQL, but there are several important differences:
- AQL is case-sensitive
- AQL currently does not support advanced SQL features such as correlated subqueries and recursive queries.
- AQL has a new statement type, extract, which is not present in SQL.
- AQL does not allow keywords (reserved words) as view, column, or function names.
- AQL allows, but does not require, regular expressions to be expressed in Perl syntax.
Regular expressions begin with a slash (/) and end with a slash (/), as in Perl syntax.
AQL also allows regular expressions that start with a single quotation mark (')
and end with a single quotation mark ('). For example, you can use /regex/ instead
of 'regex' as the regular expression in AQL.

## Mapping:
