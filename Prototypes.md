## [TANF APP prototype](https://github.com/HHS/TANF-app)
* How was it created? 
  * 18F developed this to test and validate assumptions about if the TANF data file format could be parsed and put into a modern, open source system. 

* Current state of development
  * Allows uploading and viewing of txt files.
  * No data validation exists, but it includes the data model of TANF reports for all sections.
  * Includes configuration to be deployed to cloud.gov. 
  * Includes configuration for authorization through login.gov.  
  * Does not include code linting or tests. 
  * This new TDRS prototype was built to test assumptions about the primary goal of this project. At the time of the release of this RFQ, the prototype allows users to upload data in the TANF data reporting format and view the resulting data. It conducts limited data validation of the submissions. 

  * It is a Python/Django app with Login.gov integration, and running in Cloud.gov. The OFA team uses SQL with their existing analysis tools, so 18F developed the prototype with a Postgres SQL database. The contractor may extend, extract useful parts, or replace the prototype application entirely.

  * The prototype provided an opportunity to develop an application environment. 18F and OFA have been working together to get core technical infrastructure approved and set up so when the contractor joins the team they can immediately begin to contribute code and have it automatically roll out to their development environment. 

  

## [CSV FTANF prototype](https://github.com/HHS/TANF-app/https://github.com/HHS/TANF-app/blob/master/ftanf.py)
* How was it created? 
* Current state of development
