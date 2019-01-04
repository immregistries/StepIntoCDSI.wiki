The Step Into provides a reference and demonstration implementation of the Clinical Decision Support for Immunizations (CDSi) developed by the CDC. CDSi supports clinicians and patients understand what immunizations were given at the correct time and which vaccines doses are due next and when. [CDC provides](https://www.cdc.gov/vaccines/programs/iis/cdsi.html) three critical resources to support this process:
* Logic Specification
* Supporting Data
* Test Cases

The Step Into software is designed to be a exact implementation of the Logic Specification in Java. It is intended that it will use the CDC supplied Supporting Data and then be able to meet the expectations of the CDC supplied Test Cases. However the system was built to an earlier version of the CDSi logic and has not been kept up-to-date. 

A demonstration of the current version in operation can be seen here: [http://florence.immregistries.org/step/step](http://florence.immregistries.org/step/step) 

The next development steps are to:
* Update to latest CDSi logic
* Import latest CDS Supporting Data
* Connect to the [Forecast for Immunization Testing (FITS) ](https://fits.nist.gov/) 
* Verify that test cases pass 
