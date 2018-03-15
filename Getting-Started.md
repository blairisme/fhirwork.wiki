The FHIRWork system is designed to implement portions of the FHIR protocol,
routing calls to either an OpenEHR server or an EMPI server. To run the system
both of these servers are required.

## Remote servers

To make the system as easy to use as possible, the FHIRWork server makes use of
permanently running OpenEHR and EMPI servers.

`gradlew appStart`

* FHIRWork Server: http://localhost:8090/fhir
* EMPI Server: http://blairbutterworth.com:8080
* OpenEHR Server: https://test.operon.systems/rest/v1

## Local servers

If either of these services are unavailable, or network access isnt possible,
the FHIRWork build script can be used to start local instances of these two
servers.

1. Install and run [Docker](https://www.docker.com).
1. Execute the following command `gradlew envStart`.

This will download, install and start an EHR and an EMPI server. This setup may
take some time, but future calls will run the previously provisioned service
instances, making subsequent calls much faster. Once setup is complete the
servers can be found at the following addresses.

  * __EthercisEHR REST API__: http://localhost:8888
  * __OpenEMPI REST API__: http://localhost:8080
  * __OpenEMPI Admin__: http://localhost:8080/openempi-admin

When the services are no longer needed, run the following.

1. Open a terminal and change directory to the directory containing this file.
1. Run `gradlew envStop`
