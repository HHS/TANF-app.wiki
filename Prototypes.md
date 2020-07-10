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

  

## [CSV FTANF prototype](https://github.com/HHS/TANF-app/blob/master/ftanf.py)
* How was it created? 
  * Created by OFA and 18F to explore how CSV data could be converted to the flat txt file format. 
* Current state of development
  * Initial Excel template and converter script built for [Section 3](https://drive.google.com/drive/folders/18EQ_pQLV257YELWgRg86k9DJRy8ToxFT) and Section 4.
  * Usability tested the Excel template with grantees in Spring 2020.
  * Paused for now


## [Error page mock ups](https://gsa.invisionapp.com/share/Y5WTQ1XK947#/screens/413210493_tdrs2--section-1-w-errors)
* How was it created
  * Design concept in Invision to guide user research conversations about how grantees troubleshoot data errors
* Current state of development
  * Exists in Invision
