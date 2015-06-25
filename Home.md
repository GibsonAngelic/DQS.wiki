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
End User Purchase Transactions (EDI/DD/etc)  
This is line item sales information that is feed to TCA for calculating program rebates. The sales
information must feed through a SAS job to align the sales data with known grower accounts.  

