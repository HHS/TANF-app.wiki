OFA's TANF grantees submit data to TDRS that they are legislatively-mandated to report. OFA then aggregates the data and uses it for descriptive analyses and program accountability, most notably through the work participation rate calculations. Work participation rates measure the degree to which families receiving TANF assistance are engaged in work activities specified under federal law. States, territories, and tribes must meet both an overall work participation rate and a two-parent work participation rate or be subject to a financial penalty. 

The existing system was developed in the late 1990s with only minor updates in the past 20 years.
The TANF grantees usually generate their data in one of the following  ways (review information about the incoming data format):
* Using a legacy tool (ftanf.exe) that exports files in a special text format 
* Using their own software to export the data
* Emailing their data to an OFA staff member to be entered for them  
The data is then uploaded using secure file transfer protocol (SFTP) into a system which then periodically attempts to process the data and import it into the database OFA staff uses for analysis. OFA staff access the data via direct read-only SQL queries using tools like python, Jupyter Notebooks, and SAS.

The database currently is around 50GB in size, though most of it is historical data which will not need to be migrated. Most of the tables contain between 700,000 to 1,300,000 rows and most of the data is stored in seven tables. These tables are renamed periodically so there is a historical record. Access to this data is extremely limited, both because the data is sensitive (contains personally identifiable information or PII) and because managing access to these aging systems is difficult.

For a more detailed view of what we observed through user research, view the [process map](https://app.mural.co/t/gsa6/m/gsa6/1593114727729/906879aaeb5467c27f0ae3dfbcf5fcfd9cf8ca89), which includes details on: includes
  * Relationship between fTANF, Extranet, etc.
  * Sample v. universe data
  * Blurb about what is in each section and who needs to submit which sections


Additional notes:
* Some bits from RFQ
* Numbers and types of users 
* Screenshots
* Links to instruction PDFs
* Links to user research


