
# Jobs created in DSS

### Contents
Jobs created for Eyefinity..................................................................................................................................	2  
Jobs created for RevEHR	.................................................................................................................................4  
Job created for appointment write back Acknowledgement (general for all PMS)............................................	6  
Jobs created for DSS to Lensferry data transfer	...............................................................................................7  
### Jobs created for Eyefinity
<hr>
<table>
<tr>
<th>
Serial No
</th>
<th>
Job Type
</th>
<th>
Processing defined in file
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
EyefinityPatientApi
</td>
<td>
Services\lib\Eyefinity\EyefinityDispatcher.js
</td>
<td>
Created to fetch patient data from  
Eyefinity, once data is received in DSS,
DSS partitions them and divide them into
batches and stores batches in database.
Only one job of this type will be created
for a tenant
</td>
</tr>
<tr>
<td>
2
</td>
<td>
EyefinityAppointmentapi
</td>
<td>
Services\lib\Eyefinity\EyefinityDispatcher.js
</td>
<td>
Created to fetch appointment data from
Eyefinity, once data is received in DSS,
DSS partitions them and divide them into
batches and stores batches in database.
Only one job of this type will be created
for a tenant
</td>
</tr>
<tr>
<td>
3
</td>
<td>
EyefinityOrderApi
</td>
<td>
Services\lib\Eyefinity\EyefinityDispatcher.js
</td>
<td>
Created to fetch order data from
Eyefinity, once data is received in DSS,
DSS partitions them and divide them into
batches and stores batches in database.
Only one job of this type will be created
for a tenant
</td>
</tr>
<tr>
<td>
4
</td>
<td>
eyefinityBatchProcess
</td>
<td>
Services\lib\Eyefinity\EyefinityWorker.js
</td>
<td>
Fetches batch content from database
(which is inserted by above jobs –
EyefinityPatientApi,
EyefinityAppointmentApi,
EyefinityOrderApi), creates individual
entries in Eyefinitybatchinfo table,and
inserts/updates them in DSS database.
</td>
</tr>
<tr>
<td>
5
</td>
<td>
handleStuckedEyefinityApiCall
</td>
<td>
Services\lib\Eyefinity\EyefinityDispatcher.js
</td>
<td>
</td>
</tr>
<tr>
<td>
6
</td>
<td>
handleFailedEyefinityApiCalls
</td>
<td>
Services\lib\Eyefinity\EyefinityDispatcher.js
</td>
<td>
</td>
</tr>
<tr>
<td>
7
</td>
<td>
handleFailedEyefinityApi
</td>
<td>
Services\lib\Eyefinity\EyefinityDispatcher.js
</td>
<td>
</td>
</tr>
<tr>
<td>
8
</td>
<td>
handleFailedEyefinityBatchRecords
</td>
<td>
Services\lib\Eyefinity\EyefinityDispatcher.js
</td>
<td>
</td>
</tr>
<tr>
<td>
9
</td>
<td>
processAppointmentWriteback
</td>
<td>
Services\lib\Eyefinity\EyefinityWriteback.js
</td>
<td>
</td>
</tr>
</table>
