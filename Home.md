# Getting Started with eOscar Test Automation Process
## About eOscar
e-OSCAR is a web-based, Metro2 compliant, automated system that enables Data Furnishers (DFs), and **Credit Reporting Agencies (CRAs)** to create and respond to consumer credit history disputes. CRAs include Equifax, Experian, Innovis and TransUnion, their affiliates or Independent Credit Bureaus and Mortgage Reporting Companies. e-OSCAR also provides for DFs to send “out-of-cycle” credit history updates to CRAs.
The system primarily supports Automated Credit Dispute Verification (ACDV) and Automated Universal Dataform (AUD) processing as well as a number of related processes that handle registration, subscriber code management and reporting.
 
**ACDVs initiated by a CRA** on behalf of a consumer are routed to the appropriate Data Furnisher based on the CRA and subscriber code affiliations indicated by the DF. The ACDV is returned to the initiating CRA with updated information (if any) relating to the consumer’s credit history. If an account is modified or deleted, Carbon Copies are sent to each CRA with whom the DF has a reporting relationship.
 
AUDs are initiated by the DF to request out-of-cycle credit history updates. The system is used to create the AUD and route it to the appropriate CRA(s) based on Subscriber Codes specified by the DF in the AUD record. The e-OSCAR AUD process is intended to provide the CRA with a correction to a consumer's file for consideration outside of the regular activity reporting cycle process. e-OSCAR may not be used to add or create a record on a consumer's file or as substitute for "in-cycle" reporting to the CRAs. 
## The test process

To test the process we need to follow a set of well defined steps

**Step 1.** Select a rule to test. All the process start by picking up a rule o set of rule that will be use to generate a set of outcomes and execute perl scripts in UNIX environment. At this moment we have like 1100 rules. An example of a rule is shown below.

`si=TC|CL & ac=22 & d1=053 & iv=P & dv=U & d2=013 => U, 999, 576, 535,607`

**Setp 2.** Create the case and move it to investigate status.

**Setp 3.** Prepare the file for eOscar process by running the script 

`/app/util/scripts/eos_img_spool.sh RQST`

**Step 4.** The case status in the DB will be changed from N to B in invstatrec table and the outbound file is created at 
`/app/att/data/outbound`

**Step 5.** Mock the response file at `/app/att/data/inbound`

**Step 6.** Run `/app/att/app/eo_resph EQFAX` to process the file, create the translate file and insert records in resp_msg table.

**Step 7.** Check the results in the console and if no errors are reported proceed to Step 8.

**Step 8.** Run /app/att/app/eo_verify –eoscar 1 EQFAX

**Step 9.** We should wait until the case be processed (a process take the Step 8 outcome and proceed update ACIS DB) and the cases is moved to status **F**, once the case has F status we might check CCMS the final part of the rule: `U, 999, 576, 535,607`.

