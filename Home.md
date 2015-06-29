##DuPont Feed Automation  

####Audience  

This document is intended to serve as reference material for the Technekes internal development
team.  

####Objectives  

The intent of this document is to capture the specifics of how to fully automate the data feed
process for the TCA and TCOL DuPont applications. This document does not reflect how
individual steps in the process could be better optimized or made more robust. The focus of this
document is to fully define all of the steps currently required to update data for DuPont and to
determine a definitive and automatable workflow with the work that has already been done.  


###Data Sources  

Technekes provided a spreadsheet identifying 32 data sources that currently make up the DuPont
system. Technekes identifies each data set as a source so a single data feed from one source is
currently viewed as multiple data sources. Transaction-oriented communications are also listed
as data sources. For the purposes of automation, it is important to make the distinction between
data sources, transactions and data sets. This section identifies each data source, the data sets
associated with that source, the purpose of that data, and the downstream systems that take
advantage of it.  

####AgData  

AgData delivers full DuPont data on a daily basis. The source contact is David McCollum.  

| Data set | TCOL | TCA | GES |
|----------|:------:|:-----:|:---:|:---:|
|DCP Retailer Hierarchy | x |   |   |
|DCP Retailer Master    | x | x | x |
|DCP Retailer EBID Merges |   |   |   |
|Distributor-to-Retailer EDI Sales (Header)|   |   |   |
|Distributor-to-Retailer EDI Sales (Detail)|   |   |   |
|End User Purchase Transactions|   | x | via TCA  |
|DCP Product Master| x | x |   |
|DCP Product End Use Assignments|   |   |   |
|DCP TSA Territory Alignment|   | x | x |
|DCP Land Mgmt Territory Alignment|   |   |   |
|DCP Sales Representative Master| x | x | x |
|DCP RAM Territory Alignment| x | x | x |
#####*DCP Retailer Hierarchy*  
This data describes the organizational hierarchy for DuPont retailers.
#####*DCP Retailer Master*  
This data describes the complete list of DuPont retailers. The retailers are standardized with a
SAS job and sent to both TCA and TCOL.  
#####*DCP Retailer EBID Merges*  
This data describes how retailer accounts have been modified from their original setup. This data
could be used to keep retailer information up-to-date but is not currently used by any system or
process.  
#####*Distributer-to-Retailer EDI Sales (Detail + Header)*  
The distributor-to-retailer sales data is not currently used by any system and is not processed.
#####*End User Purchase Transactions (EDI/DD/etc)*  
This is line item sales information that is feed to TCA for calculating program rebates. The sales information must feed through a SAS job to align the sales data with known grower accounts.  
#####*DCP Product Master*
This is the list of DuPont products. This data feeds directly to TCOL.
#####*DCP Product End Use Assignments*
This data is not currently used and during discovery its purpose was not discussed.
#####*DCP TSA Territory Alignment*
This data represents the sales rep territory alignment for seeds sales. This data feeds into TCA
and GES.
#####*DCP Land Mgmt Territory Alignment*
This data is not currently used as none of the applications are currently considered with the land
management aspect of DuPont's business.
#####*DCP Sales Representative Master*
This data links individual sales reps to the respective territories and is used in TCOL and TCA.
#####*DCP RAM Territory Alignment*
This data represents the sales rep territory alignment for chemical sales. This data feeds into
TCOL, TCA, and GES.  
####FIS  
FIS delivers full Pioneer data on a weekly basis and incremental data on a daily basis. The source
contact is Jim Thrasher.  

| Data set | TCOL | TCA | GES |
|----------|:------:|:-----:|:---:|:---:|
|Pioneer Retailer Master | x |   |   |
|Pioneer Customer Account Master (US)    | x | x | x |
|Pioneer Customer Account Master (Canada) | x |   |   |
|Pioneer Product Master|   |   |   |
#####*Pioneer Retailer Master*  
This data is the list of retailers that are selling seeds. This data must be combined with the
DuPont data to get a single list of retailers. Currently there is duplication between Pioneer and
DuPont. To resolve duplications, DuPont currently calls Technekes and Technekes performs a
manual merge process to combine the records. The additional retailers picked from this data are
fed into TCOL.
#####*Pioneer Customer Account Master (US)*  
This data is the list of US growers. A job pulls End User Purchase Transactions from
AgData, matches the grower information on sales transactions against the customer information
in this data set, and supplies the data to TCOL, TCA, and GES.
#####*Pioneer Customer Account Master (Canada)*  
This data is the list of Canadian growers and currently sent to TCOL. 
#####*Pioneer Product Master*  
This data is the list of Pioneer products. These products could be potentially used in all systems
as the source master for PHI products, but are not currently required and have thus not been
integrated.  
####SAP  
SAP delivers complete retailer payment information on a weekly basis and incremental data on a
daily basis. The source contact is Jim Thrasher.  

| Data set | TCOL | TCA | GES |
|----------|:------:|:-----:|:---:|:---:|
|SAP R3 Retailer Payments | x |   |   |
#####*SAP R3 Retailer Payments*  
This data is the list of payments made by growers. This data is used to determine if growers still
have available financing for additional purchases within the TCOL system.  

####NA Market Information  
NA Market Information delivers full Pioneer data weekly. The source contact is Ben Ensor.  

| Data set | TCOL | TCA | GES |
|----------|:------:|:-----:|:---:|:---:|
|Pioneer Operations-to-BP Hierarchy |   | x | x |
|PHI Operations Seed Units Sales Summary|   | x | Via TCA |
|Pioneer Sales Representative Master|   | x |   |
|Pioneer Agent Master|   | x |   |
|Pioneer Sales Organization Hierarchy|   | x |   |

#####*Pioneer Operation-to-BP Hierarchy*  
This data describes how growers are connected into operations and is used to determine if
growers qualify for rebates in TCA and for marketing campaigns in GES.  
#####*PHI Operation Seed Unit Sales Summary*  
This data is the list of product sales by operation. This data is provided at the operation level and
fed into the TCA system. A separate Ruby process extracts this data from TCA and imports it
into GES.  
#####*Pioneer Sales Representative Master*  
This is the list of Pioneer sales reps and feeds directly into the TCA system.  
#####*Pioneer Agent Master*  
This is the list of Pioneer agents and feeds directly into the TCA system.  
#####*Pioneer Sales Organization Hierarchy*  
This is the hierarchy of the agents and sales reps and feeds directly into the TCA system.  
####TCA  
Data that is sourced within the TCA system is not systematically made available to the other
systems.  

| Data set | TCOL | TCA | GES |
|----------|:------:|:-----:|:---:|:---:|
|TCA Payment Groupings |   |   |   |
|TCA Payments|   |   | x |
|TCA Paper Submissions|   |   |   |
|TCA Composite Sales Information|   |   | x |
#####*TCA Payment Groupings*  
Operations/payment groupings can be created directly in TCA. When created in the TCA they
are never overridden by incoming data feeds. These operation groupings are not currently
represented in any other system.  
#####*TCA Payments*  
The TCA system allows for administrators to adjust which operations the purchases are assigned
to. The alignment of the purchases feeds into the payments to operations. The Payments
information is currently manually pulled directly from TCA into GES through a Ruby
application.  
#####*TCA Paper Submissions*  
In addition to the automated payment feeds received, TCA administrators can key faxed/emailed
payment records into the system.  
#####*TCA Composite Sales Information*  
TCA combines the automated payment and operation data with administrative operation
overrides and paper submissions to create composite sales information. This information is
currently manually pulled from TCA by GES through a Ruby application.  
####TCOL  
Data that is sourced within the TCOL system is not systematically made available to other
systems.  

| Data set | TCOL | TCA | GES |
|----------|:------:|:-----:|:---:|:---:|
|TCOL Product Information |   | x |   |
|TCOL End User Transactions|   | x |   |
|TCOL Retailer Information|   | x |   |
#####*TCOL Product Information*  
The TCOL system allows administrators to create products on the fly to complete a sale. TCOL
products are manually pulled into TCA as TCA requires additional products or when TCOLcreated
products are not properly mapped into TCA products.  
#####*TCOL End User Transactions*  
The TCOL system allows administrators to complete financing requests directly in the system.
The corresponding sales information is fed to TCA via a set of scripts run manually.  
#####*TCOL Retailer Information*  
The TCOL system has a combination of DuPont and Pioneer retailers. The DuPont retailers are
fed to TCA via a set of scripts run manually.  
####Call Center  
The Call Center Application makes a web service call to GES to update outreach call results.
This communication is real-time.  

| Data set | TCOL | TCA | GES |
|----------|:------:|:-----:|:---:|:---:|
|Demand Creation/Outreach Call Results |   |   | x |
#####*Demand Creation/Outreach Call Results*  
This data set represents the result & data collected during an outreach campaign call. Data is fed
into GES database via real-time call back from Call Center.  

####Data Source Exclusions  
The following list of data sources are actually transaction-oriented interactions between systems
and not originators of data.  
#####*AGIIS Entities - End Users*  
This is a potential 3rd party provider data source for grower information; not currently
implemented.  
#####*salesforce.com - End Users*  
Global DuPont uses sf.com for CRM activities. This data has been discussed on several
occasions as a potential source and destination for data, but to date has not been integrated.  
#####*SSC Product Information*  
This is an integration for Southern States that allows DuPont financing to appear as an option for
tender/payment in Southern States POS systems.  

###System Analysis  
DuPont feed processing has two cycles, one that runs daily Tuesday – Sunday and a second that
runs each Monday. Each step in the process was analyzed to determine when it can run based on
data received from the customer and dependencies on other steps in the process.  
####Step Definitions  
This section defines each step in the process, where the step is executing and what exact
jobs/scripts are being run.  

#####AgData Process Summary  
DCP data is all sourced from AgData. Truncates and Reloads.    
Server - Prod_TK_Truchoice  
SQL Server Instance - 107.23.40.241  
Database - TruChoice Sources  

#####Received AgData File  
Data upload to the FTP server begins at 11:30pm and generally finishes around midnight. This
file is an Access database.  
#####Load AgData  
This process assumes a new AgData file has finished uploading and is in place on the FTP
server. The process does not currently move the processed file to an archive directory or rename
it.  
There is a SQL Agent Job called Import_AgData_Tables (SSIS Package) that has a single step which executes
an SSIS Job with the same name. The SSIS Job opens the AgData access database and writes
into the Sources database on the TCOL Prod DB server.  

Process Summary:  
- FTP performed to copy data  
- Unzip  
- Truncate - Sources  
- Import data  
- Left and right trim of columns in each table  
- Replace char(9)  
- Replace "Null" with ""  
- Replace "" with Null  

  
#####AgData Address Standardization  
This process standardizes retailer addresses sourced from the AgData and then generates the
latitude and longitude for each address.
This is a SAS job called SAS_AgData_Retailer_Standardization_V2 that runs on the Dataflux
server.  
#####AgData Load to TCOL  
This process loads the AgData into the TCOL application database. The process currently runs at
5:30am daily. In the list of sub steps for this process, one step refreshes Pioneer data that is only
updated on a weekly basis. The Pioneer data is later updated as part of a weekly process and
could be struck from this step.  
This is a SQL Agent Job called Refresh_Post_AgData_Load that runs on the TCOL Prod DB
server and executes five separate stored procedures:  
- refresh_retailers  
- refresh_dupont_sales_structure  
- refresh_pioneer_sales_structure  
- refresh_loan_structure  
- refresh_chemical_products   

#####AgData Process Summary  
Pioneer data from FIS is received weekly (full refresh) and daily (incremental). 
pgp encrypted  
fixed width  
UTF - 16LE  
tc_customer_account_active_FULL_20150617.dat  
inactive  
active_ca  
inactive_ca  

#####Received Pioneer Data  
Pioneer (FIS) uploads four CSV files to the FTP server: Active US, Inactive US, Active
Canadian, Inactive Canadian. Further discovery is required to determine exactly when the
Pioneer files are dropped.  
#####Full Refresh of Pioneer Data  
This process imports and loads the Pioneer growers into the TCOL application database and runs
weekly on Monday’s at 5:30am on the TCOL Prod DB server.  
This process is a SQL Agent Job called Import_NFIS_Growers. This job removes the Pioneer
files from the FTP server and archives them locally on the TCOL Prod DB server. The Job
consists of three steps:  
- SSIS job called import_pioneer_us_customers  
- SSIS job called import_pioneer_ca_customers  
- Stored Procedure named refresh_growers  

#####Delta Refresh of Pioneer Data  
This process imports and loads the Pioneer growers into the TCOL application database that
have been updated from the previous day. The step runs on the TCOL Prod DB server all days
except Monday at 6:00am. As with the full import, the delta files are removed and archived
locally on the TCOL Prod DB server as part of the process.  
This process is a SQL Agent Job called Import_NFIS_Growers_Deltas with one step, an SSIS
job called Import_pioneer_customer_deltas.  
  
Process Summary:  
- SSIS pulls down from FTP to TruChoice Server  
- Decrypt with NPGP  
- Loads into TruChoiceSources - unmodified  
- Loads to target tables (active only) into 3 tables  
- Truncates and copies full for US and CA in separate tables  
- Truncates and copies deltas for both US and CA into one table  
- SQL Agent Job (Full Refresh) calls two packages and a stored procedure - Refresh_Growers-TruChoice Database to TruChoice.Grower  
- SQL Agent Job (Delta) calls on SSIS package to invoke procedure - Refresh_Growers_Delta to TruChoice.Grower  
- In parallel, standardization is performed for a distinct list of BPs pulled from TruChoiceSources to dbo.Pioneer_CustomerAccount_US. Association from operations to BPs are removed in this step to obtain a list of distinct BPs to standardize for use in TCA.  

#####Pioneer Grower Standardization  
This process standardizes grower names and addresses. After standardization, addresses are
geocoded. This process is currently run ad-hoc on the Dataflux server.  
The SAS job executed is called Pioneer_Customer_Standardization  
#####Received Pioneer Retailer File  
Pioneer (FIS) uploads a CSV file Monday’s at 7am.  
#####Import Pioneer Retailers  
This process runs on Monday’s at 7:30am on the TCOL Prod DB server and loads the received
Pioneer retailer file into the Sources database. This process does not remove or archive the
processed feed file.  
The process is a single SQL Agent Job import_pioneer_retailers that has one step that executes
an SSIS package with the exact same name.  
#####Pioneer Retailer Standardization  
This process runs on Monday’s on the Dataflux server to standardize and geocode retailer
addresses. The standardized retailer information is stored in the DuPont_Staging database on the
IgnitionNet server.  
This process is a SAS job named Pioneer_Retailer_Standardization_V2.  

#####Load SAP Retailer Payments  
This process imports complete payment data into the TC_Sources database and then loads the
payment data into the TCOL application database. The process runs on the TCOL Prod DB and
executes every Sunday at 2:00am. The imported file is not removed or archived.  
This process is a SQL Agent Job called import_r3_payment_weekly that has two separate
steps:  
- SSIS Job named import_r3_payments  
- Stored procedure named refresh_r3_payments  

#####Load SAP Retailer Payments Incremental  
This process imports daily payment data changes into the TC_Sources database and then loads
the updated payment data into the TCOL application database. This process runs on the TCOL
Prod DB and executes Tuesday through Saturday. The imported file is not removed or archived.  
This process is a SQL Agent Job called import_r3_payment_daily that has two separate steps.  
- SSIS Job named import_r3_payments  
- Stored procedure named refresh_r3_payments  

#####Load Pioneer Retail Data  
This process loads Pioneer retailers and agents into the TCOL application database. The process
expects the retailers to already be standardized and that the Pioneer sales structure has been
imported. This process currently runs on Monday’s at 8am on the TCOL Prod DB server.  
This process is a SQL Agent Job called refresh_post_pioneer_retail_load that has two separate
steps:  
- Stored procedure named refresh_retailers  
- Stored procedure named refresh_pioneer_sales_structure  

#####Receive Pioneer Seed Sales  
Pioneer (FIS) uploads a CSV file weekly. Need to determine exactly when the file is dropped.  
#####Import Pioneer Seed Sales  
This process imports the sales data into the TC_Sources database. The process runs on the TCOL
Prod DB server every Monday at 8:15am. The imported file is not removed or archived.  
The process is a SQL Agent Job called import_phi_sales_data that executes a single step that is
a SSIS job with the same name.  
#####Import Pioneer Hierarchy  
This process imports the operation hierarchy into the TC_Sources database. The process runs on
the TCOL Prod DB server every Monday at 8:30am. The imported file is not removed or
archived.  
The process is a SQL Agent Job called import_phi_operation_hierarchy that executes a single
step that is a SSIS job with the same name.  

#####Import Pioneer Sales Structure  
This process imports three separate Pioneer files (phi_sales_master, phi_sales_hierarchy, and
phi_agent_master) into the TC_Sources database. The process runs on the TCOL Prod DB server
every Monday at 8:00am. The imported files are not removed or archived.  
The process is a SQL Agent Job called import_phi_sales_structure that executes a single step
that is a SSIS job with the same name.  
#####Pioneer Operation Hierarchy Standardization  
This process standardizes the operation hierarchies loaded in TC_Sources and saves them into
the DuPont_Staging database on IgnitionNet. This process runs on the DataFlux server and is
currently ad hoc.  
The process is a SAS job called pioneer_operation_hierarchy_standardization  
#####Load Pioneer Grower Operations  
This process loads the standardized growers and operations from DuPont_Staging and loads
them into the TCA application database. This process runs on IgnitionNet and is currently ad
hoc.  
The process is a stored procedure called load_pioneer_grower_operations_v7  
#####AgData Grower Sales Processing Part 1  
This process standardizes the grower sales data from TC_Sources and saves the standardized
results into the DuPont_Staging database. The process runs on the Dataflux server and is
currently ad hoc. The process currently also calls customer and operation hierarchy
standardization but when properly sequenced is unnecessary and can be removed.  
Location: Dataflux  
Job Name: agdata.grower_sales_processing_part_1  
#####AgData Grower Sales Processing Part 2  
This process loads the standardized data from DuPont_Staging to the TCA application database
(dupont_incentives_v15). This process runs on IgnitionNet and is currently ad hoc. The first step
should be removed as it is a duplicate of a previous step.  
This process currently involves some analysis after each step to ensure that the step has executed
“properly”. The manual checks currently in place need to be documented and converted into
automated data checks that can be added to the automation workflow.  
The process is a series of stored procedures.  
#####Load_PioneerGrowerOperations_v7  
This procedure runs in the TCA application database that can be removed that ensures operation
data has been loaded.  
#####create_participants_for_unmatched_growers  
This procedure runs in the DuPont_Staging database that finds all unmatched growers and
creates new identities into the system. There is a manual quality check to make sure that “too
many” would not be created as that would indicate a data problem. This analysis is performed
state-by-state.  
#####participant_territory_refresh_for_latest_batch  
This procedure runs in the DuPont_Staging database and assigns the newly created growers into
territories.  
#####populate_incentives_lookups  
This procedure runs in the DuPont_Staging database and cross-references raw sales source
versus how TCA identifies the sales (e.g. product, UOM, retailer, grower).  
#####set_incentives_batch_number  
This procedure runs in the DuPont_Staging database and creates a batch number for all
matched/valid sales. Unmatched sales stay unmatched.  
#####Reprocess_Snapshot_Tables  
This procedure runs in the TCA application database and takes a snapshot of current TCA sales
table for later comparison with new data.  
#####load_pos_transaction_chemical  
This procedure runs in the DuPont_Staging database and loads chemical sales into the table  
#####TCA_pos_transaction_chemical in the TCA application database.  
#####load_pos_transaction_seed_agdata  
This procedure runs in the DuPont_Staging database and loads seed sales into the
tableTCA_pos_transaction_seed_agdata in the TCA application database.  
#####Load_POS_Transactions_Chemical_v3  
This procedure runs in the TCA application database and loads chemical sales from TCOL into
the table TCA_pos_transaction_chemical.  
#####Load_POS_Transactions_Seed_v2  
This procedure runs in the TCA application database and loads seed sales from phi_seed_sales
into the table TCA_pos_transaction_seed.  
#####Set_SeedRequirement_OverrideFlag  
This procedure runs in the TCA application database and executes some TCA-specific program
logic for a specific DuPont program. Not sure why done here versus with other rules engine stuff
in TCA already.  
#####Archive_POSTransactionReprocess  
This procedure runs in the TCA application database and moves data from application staging to
clear out the list of participants to be processed so that the new data in the tables
TCA_pos_transaction_chemical and TCA_pos_transaction_seed_agdata can be processed.  
#####Reprocess_StageIncentivesBatch  
This procedure runs in the TCA application database and loads the list of participants to be
processed from the specified batch. The batches are created as part of the earlier process. This
procedure will be run for each batch.  
#####Reprocess_StageTCOLParticipants  
This procedure runs in the TCA application database and loads the list of participants to be
processed based on TCOL transactions that were added  
#####Reprocess_StageSeedParticipants  
This procedure runs in the TCA application database and loads the list of participants to be
processed based on phi_seed_sales that were added  
#####Stage_POS_ParticipantIdsToUpdate  
This procedure runs in the TCA application database and partitions the participants into smaller
batches for use when executing the import from the console .NET application instead of the
single threaded operation within TCA.  
#####Multi-threaded TCA Processing App  
This process takes the staged participants in the TCA database and completes their import into
the TCA application tables. This process runs on IgnitionNet and is ad hoc.  
This process is a .NET application that is executed from a batch file process-incentives.bat. The
batch file calls one executable named incentives_initialization.exe.  
#####Territory Rep Standardization  
This process combines DuPont and Pioneer sales territory structures into a single territory
schema called territory in the TC_Sources database. This process runs on the Dataflux server and
is ad hoc.  
The process is a SAS job named territory.representative.standardization.  
#####Territory and Representative Master Refresh  
This process is currently using a developer tool called RedGate to compare the territory data
from the staged on DuPont_Staging with the TCA application database. The tool generates the
necessary add, delete, and update statements to synchronize the TCA application database with
the incoming changes. This step must be rewritten as a stored procedure so it can be added to the
workflow automation.  
#####Participant Territory Refresh  
This process rebuilds the assignments of participants to territories. The process is run on
IgnitionNet and is ad hoc. The process currently consists of two stored procedures.  
#####terrdimension_refresh  
This procedure refreshes a set of hierarchy helper tables based on hierarchy changes.  
#####participant_territory_refresh  
This procedure wipes out current assignments and reassigns based on hierarchy changes.  
#####Pioneer Agent Master Standardization  
This process standardizes agents names and addresses and then geocodes all addresses. The
process runs on the Dataflux server and is ad hoc.  
The process is a SAS job named pioneer_agent_master_process.  
#####Datamart Refresh  
This process wipes out the current datamart and repopulates it with data from TCA and
TC_Sources. This process runs on IgnitionNet and is ad hoc. This process is a series of SQL
scripts, the details of which have not yet been reviewed.  
The series of sql scripts are executed within a single batch file named execrefresh.bat.  
#####Tableau Extract  
This process creates a data export to be loaded into Tableau. The process runs on IgnitionNet and
is currently ad hoc. Once Tableau has direct access to the Datamart, this process can be replaced
by executing a Tableau command line application that can refresh its dataset.  
Information on how to update your data set can be found at:  
http://onlinehelp.tableausoftware.com/current/pro/online/en-us/extracting_TDE.html  