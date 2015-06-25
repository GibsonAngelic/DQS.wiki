#DuPont Feed Automation  

###Audience  

This document is intended to serve as reference material for the Technekes internal development
team.  

###Objectives  

The intent of this document is to capture the specifics of how to fully automate the data feed
process for the TCA and TCOL DuPont applications. This document does not reflect how
individual steps in the process could be better optimized or made more robust. The focus of this
document is to fully define all of the steps currently required to update data for DuPont and to
determine a definitive and automatable workflow with the work that has already been done.  

###Process  

Kadro Solutions spent two days on-site with Technekes’ primary developer and current
maintainer of the systems to walk through each step in the process. Each step was analyzed at a
high-level to better understand data dependencies and unscripted work that would need to be
built to achieve automation.  

During the analysis a sequenced timeline was revised from earlier discovery to reflect a better
understanding of timing and dependencies and data flow diagrams were created to capture the
logical flow.  

Kadro Solutions and Technekes then met with a work flow automation company, Control-M, to
discuss the feasibility of using their tools to implement the automation. The findings from that
discovery call were then captured in this document.  

###Summary  

The analysis sessions uncovered several sequencing issues and duplicate re-processing between
the steps but overall the pieces are in place to achieve automation with the exception of one step
that is currently run manually using RedGate software. The evaluated tool, Control-M, meets
and/or exceeds all known requirements for workflow automation for Technekes.   

##Data Sources  

Technekes provided a spreadsheet identifying 32 data sources that currently make up the DuPont
system. Technekes identifies each data set as a source so a single data feed from one source is
currently viewed as multiple data sources. Transaction-oriented communications are also listed
as data sources. For the purposes of automation, it is important to make the distinction between
data sources, transactions and data sets. This section identifies each data source, the data sets
associated with that source, the purpose of that data, and the downstream systems that take
advantage of it.  

###AgData  

AgData delivers full DuPont data on a daily basis. The source contact is David McCollum.  

####DCP Retailer Hierarchy  
This data describes the organizational hierarchy for DuPont retailers.
####DCP Retailer Master  
This data describes the complete list of DuPont retailers. The retailers are standardized with a
SAS job and sent to both TCA and TCOL.  
####DCP Retailer EBID Merges  
This data describes how retailer accounts have been modified from their original setup. This data
could be used to keep retailer information up-to-date but is not currently used by any system or
process.  
####Distributer-to-Retailer EDI Sales (Detail + Header)  
The distributor-to-retailer sales data is not currently used by any system and is not processed.
End User Purchase Transactions (EDI/DD/etc). This is line item sales information that is feed to TCA for calculating program rebates. The sales information must feed through a SAS job to align the sales data with known grower accounts.  
####DCP Product Master
This is the list of DuPont products. This data feeds directly to TCOL.
####DCP Product End Use Assignments
This data is not currently used and during discovery its purpose was not discussed.
####DCP TSA Territory Alignment
This data represents the sales rep territory alignment for seeds sales. This data feeds into TCA
and GES.
####DCP Land Mgmt Territory Alignment
This data is not currently used as none of the applications are currently considered with the land
management aspect of DuPont's business.
####DCP Sales Representative Master
This data links individual sales reps to the respective territories and is used in TCOL and TCA.
####DCP RAM Territory Alignment
This data represents the sales rep territory alignment for chemical sales. This data feeds into
TCOL, TCA, and GES.  
###FIS  
FIS delivers full Pioneer data on a weekly basis and incremental data on a daily basis. The source
contact is Jim Thrasher.  

####Pioneer Retailer Master  
This data is the list of retailers that are selling seeds. This data must be combined with the
DuPont data to get a single list of retailers. Currently there is duplication between Pioneer and
DuPont. To resolve duplications, DuPont currently calls Technekes and Technekes performs a
manual merge process to combine the records. The additional retailers picked from this data are
fed into TCOL.
####Pioneer Customer Account Master (US)  
This data is the list of US growers. A job pulls End User Purchase Transactions from
AgData, matches the grower information on sales transactions against the customer information
in this data set, and supplies the data to TCOL, TCA, and GES.
####Pioneer Customer Account Master (Canada)  
This data is the list of Canadian growers and currently sent to TCOL. 
####Pioneer Product Master  
This data is the list of Pioneer products. These products could be potentially used in all systems
as the source master for PHI products, but are not currently required and have thus not been
integrated.  
###SAP  
SAP delivers complete retailer payment information on a weekly basis and incremental data on a
daily basis. The source contact is Jim Thrasher.  
####SAP R3 Retailer Payments  
This data is the list of payments made by growers. This data is used to determine if growers still
have available financing for additional purchases within the TCOL system.  
###NA Market Information  
NA Market Information delivers full Pioneer data weekly. The source contact is Ben Ensor.  
####Pioneer Operation-to-BP Hierarchy  
This data describes how growers are connected into operations and is used to determine if
growers qualify for rebates in TCA and for marketing campaigns in GES.  
####PHI Operation Seed Unit Sales Summary  
This data is the list of product sales by operation. This data is provided at the operation level and
fed into the TCA system. A separate Ruby process extracts this data from TCA and imports it
into GES.  
####Pioneer Sales Representative Master  
This is the list of Pioneer sales reps and feeds directly into the TCA system.  
####Pioneer Agent Master  
This is the list of Pioneer agents and feeds directly into the TCA system.  
####Pioneer Sales Organization Hierarchy  
This is the hierarchy of the agents and sales reps and feeds directly into the TCA system.  
###TCA  
Data that is sourced within the TCA system is not systematically made available to the other
systems.  
####TCA Payment Groupings  
Operations/payment groupings can be created directly in TCA. When created in the TCA they
are never overridden by incoming data feeds. These operation groupings are not currently
represented in any other system.  
####TCA Payments  
The TCA system allows for administrators to adjust which operations the purchases are assigned
to. The alignment of the purchases feeds into the payments to operations. The Payments
information is currently manually pulled directly from TCA into GES through a Ruby
application.  
####TCA Paper Submissions  
In addition to the automated payment feeds received, TCA administrators can key faxed/emailed
payment records into the system.  
####TCA Composite Sales Information  
TCA combines the automated payment and operation data with administrative operation
overrides and paper submissions to create composite sales information. This information is
currently manually pulled from TCA by GES through a Ruby application.  
###TCOL  
Data that is sourced within the TCOL system is not systematically made available to other
systems.  
####TCOL Product Information  
The TCOL system allows administrators to create products on the fly to complete a sale. TCOL
products are manually pulled into TCA as TCA requires additional products or when TCOLcreated
products are not properly mapped into TCA products.  
####TCOL End User Transactions  
The TCOL system allows administrators to complete financing requests directly in the system.
The corresponding sales information is fed to TCA via a set of scripts run manually.  
####TCOL Retailer Information  
The TCOL system has a combination of DuPont and Pioneer retailers. The DuPont retailers are
fed to TCA via a set of scripts run manually.  
###Call Center  
The Call Center Application makes a web service call to GES to update outreach call results.
This communication is real-time.  
####Demand Creation/Outreach Call Results  
This data set represents the result & data collected during an outreach campaign call. Data is fed
into GES database via real-time call back from Call Center.  
####Data Source Exclusions  
The following list of data sources are actually transaction-oriented interactions between systems
and not originators of data.  
####AGIIS Entities - End Users  
This is a potential 3rd party provider data source for grower information; not currently
implemented.  
####salesforce.com - End Users  
Global DuPont uses sf.com for CRM activities. This data has been discussed on several
occasions as a potential source and destination for data, but to date has not been integrated.  
####SSC Product Information  
This is an integration for Southern States that allows DuPont financing to appear as an option for
tender/payment in Southern States POS systems.  

##System Analysis  
DuPont feed processing has two cycles, one that runs daily Tuesday – Sunday and a second that
runs each Monday. Each step in the process was analyzed to determine when it can run based on
data received from the customer and dependencies on other steps in the process.  
###Step Definitions  
This section defines each step in the process, where the step is executing and what exact
jobs/scripts are being run. These steps are then identified in the subsequent timeline and data
flow diagrams.  
####Received AgData File  
Data upload to the FTP server begins at 11:30pm and generally finishes around midnight. This
file is an Access database.  
####Load AgData  
This process assumes a new AgData file has finished uploading and is in place on the FTP
server. The process does not currently move the processed file to an archive directory or rename
it.  
There is a SQL Agent Job called Import_AgData_Tables that has a single step which executes
an SSIS Job with the same name. The SSIS Job opens the AgData access database and writes
into the Sources database on the TCOL Prod DB server.  
####AgData Address Standardization  
This process standardizes retailer addresses sourced from the AgData and then generates the
latitude and longitude for each address.
This is a SAS job called SAS_AgData_Retailer_Standardization_V2 that runs on the Dataflux
server.  
####AgData Load to TCOL  
This process loads the AgData into the TCOL application database. The process currently runs at
5:45am daily. In the list of sub steps for this process, one step refreshes Pioneer data that is only
updated on a weekly basis. The Pioneer data is later updated as part of a weekly process and
could be struck from this step.  
This is a SQL Agent Job called Refresh_Post_AgData_Load that runs on the TCOL Prod DB
server and executes five separate stored procedures:  
 refresh_retailers  
 refresh_dupont_sales_structure  
 refresh_pioneer_sales_structure  
 refresh_loan_structure  
 refresh_chemical_products   