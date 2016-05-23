# Jobs created in DSS
 
### Jobs created for Officemate Bulk data sync
<hr>
<table>
<tr>
<th>
Serial
No
</th>
<th>
Job Type
</th>
<th>
Processing defined & 
creation file name
</th>
<th>
Purpose of it
</th>
<th>
Inter- Dependencies if any
</th>
</tr>
<tr>
<td>
1
</td>
<td>
saveDataQueue
(Jobdata includes batchId)
</td>
<td>
Services\lib\
worker.js
(Created from
exports.dispatchTask
function of
Services\lib\dispatcher.js
file )
</td>
<td>
Gets list of records from
‘savedataqueue’ table, processes
these records, updates statuses of
tracking/logging tables
</td>
<td>
If ECPA Omate bulk data
request comes, then
‘saveDataQueue’ type job is
created
</td>
</tr>
<tr>
<td>
2
</td>
<td>
masterData
Queue
(Jobdata includes batchId)
</td>
<td>
Services\lib\
masterSync
Worker.js
(Created from
exports.dispatchTask
function of
Services\lib\dispatcher.js
file )
</td>
<td>
Gets list of records from
‘savedataqueue’ table, processes
these records, updates statuses of
tracking/logging tables
</td>
<td>
If ECPA Omate master data
request comes, then
‘masterDataQueue’ type job
is created
</td>
</tr>
<tr>
<td>
3
</td>
<td>
messageQueue
(Jobdata includes
messageType, batchId, status,
optionalData)
</td>
<td>
Services\lib\
dispatcher.js
(It can be created from
processStuckedBatch/
saveDataQueue/
masterDataQueue/
processFailedBatch from
Services\lib\dispatcher.js
file)
</td>
<td>
Created for message passing to
dispatcher and updates the status in
‘savedataqueue’ table for each
record
It can be called from
processStuckedBatch/
saveDataQueue/ masterDataQueue/
processFailedBatch
</td>
<td>
Created with different
messagetypes and performs
job accordingly
</td>
</tr>
<tr>
<td>
4
</td>
<td>
processStucked
Batch
(Jobdata includes batchId)
</td>
<td>
Services\lib\
worker.js
(Created from
exports.dispatchTask
function of
Services\lib\dispatcher.js
file )
</td>
<td>
Gets list of records from
‘savedataqueue’ table whose status
is ‘InProgress’,
Does a select from PMS table if same
record exists or not for each records,
and prepares a list of this
Sends result to ‘messageQueue’ job
</td>
<td>
There is a timer runs at every
1 minute, who gets the list of
sync batches whose status is
‘failed’ or ‘InProgress’ from
more than 1 hour, and
creates job of this type for
each stucked batch
</td>
</tr>
<tr>
<td>
5
</td>
<td>
processFailed
Batch
(Jobdata includes batchId)
</td>
<td>
Services\lib\
worker.js
(Created from
exports.dispatchTask
function of
Services\lib\dispatcher.js
file )
</td>
<td>
Gets list of records from
‘savedataqueue’ table whose status
is ‘failed’, processes each record and
updates its status in ‘savedataqueue’
table.
</td>
<td>
There is a timer runs at every
1 minute, who gets the list of
sync batches whose status is
‘failed’ from more than 1
hour, and creates job of this
type for each failed batch
</td>
</tr>
</table>

### Jobs created for CSV processing
<hr>
<table>
<tr>
<th>
Serial
No
</th>
<th>
Job Type
</th>
<th>
Processing defined & 
creation file name
</th>
<th>
Purpose of it
</th>
<th>
Inter- Dependencies if any
</th>
</tr>
<tr>
<td>
1
</td>
<td>
csvBatch
Process
(Jobdata includes batchid,
csvid, locationid, jsonid,
uniqueid, isretryforerror)
</td>
<td>
Services\lib\
worker.js
(Created from
Services\lib\dispatcher.js)
</td>
<td>
Get records from ‘csvbatchinfo’ table
for the batchid received in jobdata
Prepares json, applies data type
validation rules, creates sp_savedata SP
call for all records, executes them so
DSS PMS tables will get records now,
then updates ‘csvbatchinfo’ table
status for all records
</td>
<td>
When CSV data is being
processed, this type of jobs
are created per batch wise.
</td>
</tr>
<tr>
<td>
2
</td>
<td>
handleStucked
Csv
(Jobdata includes csvid,
type)
</td>
<td>
Services\lib\
dispatcher.js
(Created from same file)
</td>
<td>
Fetches list of records from ‘csvinfo’
table who have ‘InProgress’ status from
more than one hour, and updates as
‘Failed’
</td>
<td>
A timer runs at every 1
minute. It gets list of records
of ‘csvinfo’ table who status is
‘InProgress’ more than 1 hour,
and makes job of this type for
each
</td>
</tr>
<tr>
<td>
3
</td>
<td>
handleFailure
Mode
(Jobdata includes csvid,
uniqueid, type)
</td>
<td>
Services\lib\
dispatcher.js
(Created from same file)
</td>
<td>
Gets the list of all failed ‘csvinfo’
records, and creates ‘handleFailedCsv’
type job for each one
</td>
<td>
A timer runs at every 1
minute. It gets list of records
of ‘csvinfo’ table who status is
‘failed’ more than 1 hour, and
makes job of this type for each
</td>
</tr>
<tr>
<td>
4
</td>
<td>
handleFailed
Csv
(Jobdata includes csvid,
uniqueid,
shouldcheckfornotinsertedb
atch, type)
</td>
<td>
Services\lib\
dispatcher.js
(Created from same file)
</td>
<td>
Gets content of failed ‘csvinfo’ record,
creates batches out of it, checks and
inserts the batch in ‘csvbatchinfo’ table
if same indexed batch does not exists
for this csvid, prepares jobdata and
create ‘csvBatchProcess’ type job to
process the batch
</td>
<td>
Created by
‘handleFailureMode’ job to
process failed CSV
</td>
</tr>
<tr>
<td>
5
</td>
<td>
handleFailed
Batch Records
(Jobdata includes csvid,
uniqueid, type)
</td>
<td>
Services\lib\
dispatcher.js
(Created from same file)
</td>
<td>
Gets list of ‘failed’ batches, if any if its
batch record exists with ‘failed’ status,
creates ‘’ type job to process them.
</td>
<td>
Create by ‘handleFailureMode’
job to process failed records
</td>
</tr>
</table>

### Jobs created for Eyefinity
<hr>
<table>
<tr>
<th>
Serial
No
</th>
<th>
Job Type
</th>
<th>
Processing defined & 
creation file name
</th>
<th>
Purpose of it
</th>
<th>
Inter- Dependencies if any
</th>
</tr>
<tr>
<td>
1
</td>
<td>
Eyefin
ityPat
ientApi
(Jobdata includes
uniqueid, accesstoken,
tenantid, locationid,
fromlastmodifieddate,
tolastmodifieddate,
pageno, officeid,
refreshtoken, clientid)
</td>
<td>
Services\
lib\
Eyefinity
\Eyefinity
Dispatcher
.js
(Created from same file)
</td>
<td>
Created to fetch patient
data from Eyefinity,
once data is received in
DSS,DSS partitions them 
and divide them into 
batches and stores 
batches in database.
Only one job of this
type will be
created for a tenant
</td>
<td>
Created at the
time of Eyefinity
patient data 
sync
</td>
</tr>
<tr>
<td>
2
</td>
<td>
Eyefinity
Appointm
entapi
(Jobdata includes
uniqueid, accesstoken,
tenantid, locationid,
fromlastmodifieddate,
tolastmodifieddate,
providerid, pageno )
</td>
<td>
Services\
lib\Eyefi
nity\Eye
finityDi
spatcher
.js
(Created from same file)
</td>
<td>
Created to fetch 
appointment data
from Eyefinity, 
once data is 
received in
DSS, DSS partitions
them and divide
them into batches
and stores batches
in database.
Only one job of 
this type will be
created for a tenant
</td>
<td>
Created at the
time of Eyefin
ity appointment 
data sync
</td>
</tr>
<tr>
<td>
3
</td>
<td>
Eyefinity
OrderApi
(Jobdata includes
uniqueid, accesstoken,
tenantid, locationid,
fromlastmodifieddate,
tolastmodifieddate,
pageno)
</td>
<td>
Services\
lib\Eyefi
nity\Eye
finityDi
spatcher
.js
(Created from same file)
</td>
<td>
Created to fetch order
data from Eyefinity,
once data is received
in DSS,DSS partitions
them and divide them
into batches and 
stores batches in
database.
Only one job of this
type will 
be created for a 
tenant
</td>
<td>
Created at the
time of Eyefin
ity order data 
sync
</td>
</tr>
<tr>
<td>
4
</td>
<td>
eyefinit
yBatchPr
ocess
(Jobdata includes batchid,
apicallid, tenantid,
locationid, jsonid,
uniqueid, isretryforerror)
</td>
<td>
Services\
lib\Eyefi
nity\Eye
finity
Worker
.js
(Created from
Services\lib\Eyefinity\EyefinityDi
spatcher.js)
</td>
<td>
Fetches batch content
from database
(which is inserted 
by above jobs
–EyefinityPatientApi,
EyefinityAppointmentApi,
EyefinityOrderApi),
creates individual
entries in Eyefinity
batchinfo table, and
inserts/updates them
in DSS database.
</td>
<td>
Created for
processing
Eyefinity
patient/
appointment
/order
data in DSS
</td>
</tr>
<tr>
<td>
5
</td>
<td>
handleStu
ckedEyef
inityApi
Call
(Jobdata includes
jobdataid, apicallid, type)
</td>
<td>
Services\
lib\Eyef
inity\Eye
finityDis
patcher.js
(Created from same file)
</td>
<td>
Fetches the batches
from EyefinityBatches
table who have been
stucked with 
‘InProgress’ status more
than 1 hour, marks them
as ‘Failed’ so
that they will be process 
further
</td>
<td>
A timer runs
at every 1
minute and
creates this
type of job
</td>
</tr>
<tr>
<td>
6
</td>
<td>
handleFa
iledEye
finityApi
Calls
(Jobdata includes
jobdataid, apicallid,
uniqueid, type)
</td>
<td>
Services\
lib\Eyef
inity\Eye
finityDi
spatc
her.js
(Created from same file)
</td>
<td>
Creates ‘handle
FailedEyefinityApi’
and
‘handleFailed
EyefinityBatchRecords’
for processing failed
api call response
data
</td>
<td>
A timer runs at every 1
minute and creates this 
type of job
</td>
</tr>
<tr>
<td>
7
</td>
<td>
handleFa
iledEyef
inityApi
(Jobdata includes
jobdataid, apicallid,
uniqueid,
shouldcheckfornotinserte
dbatch, type)
</td>
<td>
Services\
lib\Eyef
inity\Eye
finityDi
spatc
her.js
(Created from same file)
</td>
<td>
Gets content from 
EyefinityApiCalls
table, divide them
in batches, and
creates job for 
each batches
</td>
<td>
This job is 
created by
‘handleFailed
EyefinityApiCalls
’ job to process
failed api 
calls
</td>
</tr>
<tr>
<td>
8
</td>
<td>
handle
Failed
Eyefini
tyBatch
Records
(Jobdata includes
jobdataid, apicallid,
uniqueid, type)
</td>
<td>
Services\
lib\Eyefi
nity\Eye
finityDis
patcher.js
(Created from same file)
</td>
<td>
Gets batches from 
EyefinityBatches
table whose status 
is ‘failed’, creates
new job of ‘Eyefinity
BatchProcess’ for
each batch
</td>
<td>
This job is 
created by
‘handleFailed
EyefinityApiCalls
’ job to process
failed records
</td>
</tr>
<tr>
<td>
9
</td>
<td>
process
Appoint
mentWri
teback
(Jobdata includes
jobdataid, spltid,
uniqueid, tenantid,
locationid, accesstoken,
officeid)
</td>
<td>
Services\
lib\Eyefi
nity\Eye
finityWri
teback.js
(Created from same file)
</td>
<td>
Gets a list of 
appointment write 
backs generated 
from Lensferry. 
For each appt 
write back, 
checks latest
‘confirmed’ value
 in Eyefinity by
making an API call, 
if conflict found,
mark same as 
conflict otherwise
updated that 
appointment in
Eyefinity.
</td>
<td>
A timer runs 
at time defined
in Environment 
variable with
‘EYEFINITY_WRIT
EBACK_CYCL
E_INTERVAL’ 
key (default 1
minute) and 
creates this type
of job
</td>
</tr>
</table>

### Jobs created for RevEHR
<hr>
<table>
<tr>
<th>
Serial
No
</th>
<th>
Job Type
</th>
<th>
Processing defined & 
creation file name
</th>
<th>
Purpose of it
</th>
<th>
Inter- Dependencies if any
</th>
</tr>
<tr>
<td>
1
</td>
<td>
RevEHR
Patient
Api
(Jobdata incudes jobdataid,
uniqueid, userid, passcode,
wsdlpath, tenantid,
locationid,undetedsince,
pagenumber, officeid)
</td>
<td>
Services/
lib/RevE
HR/RevEHR
Dispatcher
.js
(Created from same file)
</td>
<td>
Created to fetch patient data from
RevEHR, once data is received in DSS,
DSS partitions them and divide them
into batches and stores batches in
database.
- Only one job of this type will be
created for a tenant
</td>
<td>
Created at the time of
RevEHR patient data sync
</td>
</tr>
<tr>
<td>
2
</td>
<td>
RevEHR
Appoin
tment
Api
(Jobdata incudes jobdataid,
uniqueid, userid, passcode,
wsdlpath, tenantid,
locationid,undetedsince,
pagenumber, officeid)
</td>
<td>
Services/
lib/RevE
HR/RevEH
RDispatch
er.js
(Created from same file)
</td>
<td>
Created to fetch appointment data from
RevEHR, once data is received in DSS,
DSS partitions them and divide them
into batches and stores batches in
database.
- Only one job of this type will be
created for a tenant
</td>
<td>
Created at the time of
RevEHR appointment data
sync
</td>
</tr>
<tr>
<td>
3
</td>
<td>
RevEHR
Order
Api
(Jobdata includes jobdataid,
uniqueid, userid, passcode,
wsdlpath, tenantid,
locationid,enddate,
pagenumber)
</td>
<td>
Services/
lib/RevE
HR/RevEH
RDispatch
er.js
(Created from same file)
</td>
<td>
Created to fetch order data from
RevEHR, once data is received in DSS,
DSS partitions them and divide them
into batches and stores batches in
database.
- Only one job of this type will be
created for a tenant
</td>
<td>
Created at the time of
RevEHR order data sync
</td>
</tr>
<tr>
<td>
4
</td>
<td>
revEHR
Batch
Process
(Jobdata includes jobdataid,
batchid, apicallid, tenantid,
locationid, jsonid, uniqueid,
isretryforerror)
</td>
<td>
Services/lib/
RevEHR/RevEH
RWorker.js
(Created from
Services/lib/RevEHR/RevEHRD
ispatcher.js)
</td>
<td>
Fetches batch content from database
(which is inserted by above jobs
–RevEHRPatientApi,
RevEHRAppointmentApi,
RevEHROrderApi), creates individual
entries in revehrbatchinfo table, and
inserts/updates them in DSS database.
</td>
<td>
Created for processing
RevEHR
patient/appointment/orde
r data in DSS
</td>
</tr>
<tr>
<td>
5
</td>
<td>
handle
Stucked
RevEHR
ApiCall
(Jobdata includes jobdataid,
apicallid, type)
</td>
<td>
Services/lib/
RevEHR/RevEHR
Dispatcher.js
(Created from same file)
</td>
<td>
Fetches the batches from
RevEHRBatches table who have been
stucked with ‘InProgress’ status more
than 1 hour, marks them as ‘Failed’ so
that they will be process further
</td>
<td>
A timer runs at every 1
minute and creates this
type of job
</td>
</tr>
<tr>
<td>
6
</td>
<td>
handleFail
edRevEHRAp
iCalls
(Jobdata includes jobdataid,
apicallid, uniqueid, type)
</td>
<td>
Services\lib\
RevEHR\RevEHR
Dispatcher.js
(Created from same file)
</td>
<td>
Creates ‘handleFailedRevEHRApi’ and
‘handleFailedRevEHRBatchRecords’ for
processing failed api call response data
</td>
<td>
A timer runs at every 1
minute and creates this
type of job
</td>
</tr>
<tr>
<td>
7
</td>
<td>
handleFa
iledRev
EHRApi
(Jobdata includes jobdataid,
apicallid, upqueid,
shouldcheckfornotinsertedba
tch, type)
</td>
<td>
Services/lib/
RevEHR/RevEH
RDispatcher
.js
(Created from same file)
</td>
<td>
Gets content from RevEHRApiCalls table,
divide them in batches, and creates job
for each batches
</td>
<td>
This job is created by
‘handleFailedRevEHRApiCa
lls’ job to process failed
api calls
</td>
</tr>
<tr>
<td>
8
</td>
<td>
handleFai
ledRevEHR
BatchRecor
ds
(Jobdata includes jobdataid,
apicallid, uniqueid, type)
</td>
<td>
Services/lib/
RevEHR/RevEH
RDispatcher
.js
(Created from same file)
</td>
<td>
Gets batches from RevEHRBatches table
whose status is ‘failed’, creates new job
of ‘RevEHRBatchProcess’ for each batch
</td>
<td>
This job is created by
‘handleFailedRevEHRApiCa
lls’ job to process failed
records
</td>
</tr>
<tr>
<td>
9
</td>
<td>
processAp
pointment
Writeback
(Jobdata includes jobdataid,
spltid, uniqueid, tenantid,
locationid, userid, passcode,
wsdlpath, officeid)
</td>
<td>
Services\lib\
RevEHR\RevEHR
Writeback.js
(Created from same file)
</td>
<td>
Gets a list of appointment write backs
generated from Lensferry. For each appt
write back, checks latest ‘confirmed’
value in RevEHR by making an API call, if
conflict found, mark same as conflict
otherwise updated that appointment in
RevEHR.
</td>
<td>
A timer runs at time
defined in Environment
variable with
‘REVEHR_WRITEBACK_CYC
LE_INTERVAL’ key (default
1 minute) and creates this
type of job
</td>
</tr>
</table>

### Job created for appointment write back Acknowledgement (general for all PMS)
<hr>
<table>
<tr>
<th>
Serial
No
</th>
<th>
Job Type
</th>
<th>
Processing defined & 
creation file name
</th>
<th>
Purpose of it
</th>
<th>
Inter- Dependencies if any
</th>
</tr>
<tr>
<td>
1
</td>
<td>
ApptsWriteBack
(No Jobdata)
</td>
<td>
Services\lib\worker.js
(Created from
Services/lib/dispatcher.js)
</td>
<td>
Fetches appointment write back requests
whose write back have been happened in
PMS and also those who are marked as
conflict in PMS, send these
acknowledgements to Lensferry by doing
Lensferry API call
</td>
<td>
A timer runs
at every 1
minute and
creates this
job.
</td>
</tr>
</table>