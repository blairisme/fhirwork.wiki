# **openEMPI RESTful Web Services Interface**

The openEMPI provides a web service interface which is useful in integrating the openEMPI into an existing health IT infrastructure. this interface complies with the Representational State Transfer (REST) architectural style.
Currently, the Person Manager Resource and the Person Query Resource are the two different resources that are exposed to the Web service interface.
The Person Manager Resource provides person data management capabilities such as modifying existing records, adding new records, and creating links between records and the Person Query Resource provides various querying capabilities against the system. The HL7 model is used to manage person information in the repository.

## **The Person Manager Resource**
The Web Application Description Language (WADL) (which is a machine-readable XML description of HTTP-based web services)
document for the Person Manager Resource. Below is the high level documentation of all the methods exposed via the Person Manager Resource in XML format:

 <resource path="/person-manager-resource">
            <resource path="/addPerson">
                <method id="addPerson" name="PUT">
                    <request>
                        <ns2:representation element="person" mediaType="*/*" />
                    </request>
                    <response>
                        <ns2:representation element="person" mediaType="application/xml" />
                        <ns2:representation element="person" mediaType="application/json" />
                    </response>
                </method>
            </resource>
            <resource path="/deletePerson">
                <method id="deletePerson" name="PUT">
                    <request>
                        <ns2:representation element="personIdentifier"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/updatePerson">
                <method id="updatePerson" name="PUT">
                    <request>
                        <ns2:representation element="person" mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/unlinkPersons">
                <method id="unlinkPersons" name="PUT">
                    <request>
                        <ns2:representation element="personLink"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/addIdentifierDomain">
                <method id="addIdentifierDomain" name="PUT">
                    <request>
                        <ns2:representation element="identifierDomain"
                            mediaType="*/*" />
                    </request>
                    <response>
                        <ns2:representation element="identifierDomain"
                            mediaType="application/xml" />
                        <ns2:representation element="identifierDomain"
                            mediaType="application/json" />
                    </response>
                </method>
            </resource>
            <resource path="/updateIdentifierDomain">
                <method id="updateIdentifierDomain" name="PUT">
                    <request>
                        <ns2:representation element="identifierDomain"
                            mediaType="*/*" />
                    </request>
                    <response>
                        <ns2:representation element="identifierDomain"
                            mediaType="application/xml" />
                        <ns2:representation element="identifierDomain"
                            mediaType="application/json" />
                    </response>
                </method>
            </resource>
            <resource path="/deleteIdentifierDomain">
                <method id="deleteIdentifierDomain" name="PUT">
                    <request>
                        <ns2:representation element="identifierDomain"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/deletePersonById">
                <method id="deletePersonById" name="PUT">
                    <request>
                        <ns2:representation element="person" mediaType="*/*" />
                    </request>
                </method>
            </resource>

            <resource path="/removePersonById">
                <method id="removePersonById" name="POST">
                    <request>
                        <param name="personId" style="query" type="xs:int"/>
                    </request>
                </method>
            </resource>
            <resource path="/updatePersonById">
                <method id="updatePersonById" name="PUT">
                    <request>
                        <ns2:representation element="person" mediaType="*/*" />
                    </request>
                    <response>
                        <ns2:representation element="person" mediaType="application/xml" />
                        <ns2:representation element="person" mediaType="application/json" />
                    </response>
                </method>
            </resource>
            <resource path="/matchReviewRecordPair">
                <method id="matchReviewRecordPair" name="PUT">
                    <request>
                        <ns2:representation element="reviewRecordPair"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/addIdentifierDomainAttribute">
                <method id="addIdentifierDomainAttribute" name="PUT">
                    <request>
                        <ns2:representation element="identifierDomainAttributeRequest"
                            mediaType="*/*" />
                    </request>
                    <response>
                        <ns2:representation element="identifierDomainAttribute"
                            mediaType="application/xml" />
                        <ns2:representation element="identifierDomainAttribute"
                            mediaType="application/json" />
                    </response>
                </method>
            </resource>
            <resource path="/updateIdentifierDomainAttribute">
                <method id="updateIdentifierDomainAttribute" name="PUT">
                    <request>
                        <ns2:representation element="identifierDomainAttribute"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/removeIdentifierDomainAttribute">
                <method id="removeIdentifierDomainAttribute" name="PUT">
                    <request>
                        <ns2:representation element="identifierDomainAttribute"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/addReviewRecordPair">
                <method id="addReviewRecordPair" name="PUT">
                    <request>
                        <ns2:representation element="reviewRecordPair"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/linkPersons">
                <method id="linkPersons" name="PUT">
                    <request>
                        <ns2:representation element="personLink"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/mergePersons">
                <method id="mergePersons" name="PUT">
                    <request>
                        <ns2:representation element="mergePersonsRequest"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/importPerson">
                <method id="importPerson" name="PUT">
                    <request>
                        <ns2:representation element="person" mediaType="*/*" />
                    </request>
                    <response>
                        <ns2:representation element="person" mediaType="application/xml" />
                        <ns2:representation element="person" mediaType="application/json" />
                    </response>
                </method>
            </resource>
            <resource path="/obtainUniqueIdentifierDomain">
                <method id="obtainUniqueIdentifierDomain" name="PUT">
                    <request>
                        <representation mediaType="*/*" />
                    </request>
                    <response>
                        <ns2:representation element="identifierDomain"
                            mediaType="application/xml" />
                        <ns2:representation element="identifierDomain"
                            mediaType="application/json" />
                    </response>
                </method>
            </resource>
            <resource path="/deleteReviewRecordPair">
                <method id="deleteReviewRecordPair" name="PUT">
                    <request>
                        <ns2:representation element="reviewRecordPair"
                            mediaType="*/*" />
                    </request>
                </method>
            </resource>
            <resource path="/deleteReviewRecordPairs">
                <method id="deleteReviewRecordPairs" name="PUT" />
            </resource>
        </resource>
    </resources>

For example, the resource path "AddPerson" will add a person record to the EMPI. However, the system checks whether or not the identifier is already known to the system. If the person is new, the system will add the person first before invoking the matching algorithm to find out if the person is already known through other aliases. In the situation whereby the person is already know to the system nothing further will be done. For more information on the lists of all the identifies visit: http://www.openempi.org/confluence/display/openempi/Person+Manager+Resource+Documentation

## **The Person Query Resource**
