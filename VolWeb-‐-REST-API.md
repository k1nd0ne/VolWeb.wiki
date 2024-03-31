# VolWeb REST API guide

This guide is describing all of the possible API calls to the VolWeb platform REST API. 

## Cases

**Definition:** A case holds all the metadata about your current investigation and contains a set of Evidences (or memory images) as well as centralizing all  your Indicators. A case holds the following information:

- case_id : the ID of the case in the database
- case_bucket_id: the uuid of the bucket binded to the case
- case_name : the name of the case
- case_description: context about the case
- linked_users = a set of users of the VolWeb platform to trace who is working on the case.
- case_last_update = automatic date set when a case is created or updated

### API Calls

|     URL        | Allowed Methods  | 													description 																						  |
| -------------- |:----------------:| :-----------------------------------------------------------:|
| `api/cases/`   |  [GET, POST] |	Get all of the cases or create a case | 
| `api/cases/<int:case_id>` | [GET, PUT, DELETE]   | Create/Get/Delete information about a specific case. |

## Evidences

**Definition:** An evidence is holing all the metadata about an uploaded memory image:
- dump_id: The id of the evidence in the database
- dump_name: The name of the evidence (**should be the filename of the uploaded memory image**)
- dump_etag: The computed etag of the evidence
- dump_linked_case: The case id linked to this evidence
- dump_status: The state of analysis of the memory image by the engine workers
- dump_logs: JSON field containing the state of analysis of the plugins ran by the engine workers

### API Calls

|     URL        | Allowed Methods  | 													description 																						  |
| -------------- |:----------------:| :-----------------------------------------------------------:|
| `api/evidences/`   |  [GET, POST] |	Get all of the Evidences or create one. | 
| `api/evidences/<int:dump_id>/` | [GET, DELETE]   | Get/Delete all of the details for a given dump id 	|
| `api/evidences/case/<int:case_id>/` | [GET] | Get all of the evidences associated to a given case |
| `api/evidences/launch_task/` |  [POST] | Start the processing of an evidence by the engine workers |

>[!IMPORTANT]
>When creating an evidence, the processing of the evidence will start automatically, no need to use the "launch_task" api call.

## Windows engine

**Definition:** The Windows engine holds all of the results outputed by the volatility3 **windows** plugins. You can interogate the API to fetch all of the raw data of a specific plugin and even launch specific tasks like computing the handles for a specific process. However, it is recommended to use the API to only get data.

| URL                                                   | Allowed Methods | Description                        |
|-------------------------------------------------------|:---------------:|------------------------------------|
| `api/windows/<int:dump_id>/pstree/`                   |      [GET]      | Get the pstree plugin data         |
| `api/windows/<int:dump_id>/timeline/`                 |      [GET]      | Get the timeline chart data        |
| `api/windows/<int:dump_id>/timeliner/`                |      [GET]      | Get the timeline data              |
| `api/windows/<int:dump_id>/timeliner/<int:artifact_id>/<str:tag>/` | [GET] | Get the timeline data for a specific tag |
| `api/windows/<int:dump_id>/cmdline/<int:pid>/`        |      [GET]      | Get the command line data          |
| `api/windows/<int:dump_id>/sids/<int:pid>/`           |      [GET]      | Get the SIDs data                  |
| `api/windows/<int:dump_id>/sids/<int:artifact_id>/<str:tag>/` | [GET] | Get the SIDs data for a specific tag |
| `api/windows/<int:dump_id>/privileges/<int:pid>/`     |      [GET]      | Get the privileges data            |
| `api/windows/<int:dump_id>/privileges/<int:artifact_id>/<str:tag>/` | [GET] | Get the privileges data for a specific tag |
| `api/windows/<int:dump_id>/envars/<int:pid>/`         |      [GET]      | Get the environment variables data |
| `api/windows/<int:dump_id>/envars/<int:artifact_id>/<str:tag>/` | [GET] | Get the environment variables data for a specific tag |
| `api/windows/<int:dump_id>/dlllist/<int:pid>/`        |      [GET]      | Get the DLL list data              |
| `api/windows/<int:dump_id>/dlllist/<int:artifact_id>/<str:tag>/` | [GET] | Get the DLL list data for a specific tag |
| `api/windows/<int:dump_id>/sessions/<int:pid>/`       |      [GET]      | Get the sessions data              |
| `api/windows/<int:dump_id>/sessions/<int:artifact_id>/<str:tag>/` | [GET] | Get the sessions data for a specific tag |
| `api/windows/<int:dump_id>/psscan/`                   |      [GET]      | Get the ps scan data               |
| `api/windows/<int:dump_id>/netstat/`                  |      [GET]      | Get the netstat data               |
| `api/windows/<int:dump_id>/netstat/<int:artifact_id>/<str:tag>/` | [GET] | Get the netstat data for a specific tag |
| `api/windows/<int:dump_id>/netscan/`                  |      [GET]      | Get the netscan data               |
| `api/windows/<int:dump_id>/netscan/<int:artifact_id>/<str:tag>/` | [GET] | Get the netscan data for a specific tag |
| `api/windows/<int:dump_id>/netgraph/`                 |      [GET]      | Get the netgraph data              |
| `api/windows/<int:dump_id>/mftscan/`                  |      [GET]      | Get the MFT scan data              |
| `api/windows/<int:dump_id>/ads/`                      |      [GET]      | Get the ADS data                   |
| `api/windows/<int:dump_id>/cachedump/`                |      [GET]      | Get the cache dump data            |
| `api/windows/<int:dump_id>/hashdump/`                 |      [GET]      | Get the hashdump data              |
| `api/windows/<int:dump_id>/lsadump/`                  |      [GET]      | Get the lsadump data               |
| `api/windows/<int:dump_id>/mbrscan/`                  |      [GET]      | Get the MBR scan data              |
| `tasks/windows/<int:dump_id>/handles/<int:pid>/`      |      [GET]      | Get the handles data               |
| `tasks/windows/<int:dump_id>/dump/<int:pid>/pslist/`  |      [GET]      | Get the pslist dump data           |
| `tasks/windows/<int:dump_id>/dump/<int:pid>/memmap/`  |      [GET]      | Get the memory map dump data       |
| `tasks/windows/<int:dump_id>/dump/<int:offset>/filescan/`  | [GET] | Get the filescan dump data         |
| `api/windows/<int:dump_id>/filescan/`                 |      [GET]      | Get the filescan data              |
| `api/windows/<int:dump_id>/filescan/<int:artifact_id>/<str:tag>/` | [GET] | Get the filescan data for a specific tag |
| `api/windows/<int:dump_id>/handles/<int:artifact_id>/<str:tag>/` | [GET] | Get the handles data for a specific tag |
| `tasks/windows/tasks/`                                |      [GET]      | Get the tasks data                 |
| `api/windows/<int:dump_id>/malfind/`                  |      [GET]      | Get the malfind data               |
| `api/windows/<int:dump_id>/ldrmodules/`               |      [GET]      | Get the LDR modules data           |
| `api/windows/<int:dump_id>/ldrmodules/<int:artifact_id>/<str:tag>/` | [GET] | Get the LDR modules data for a specific tag |
| `api/windows/<int:dump_id>/modules/`                  |      [GET]      | Get the modules data               |
| `api/windows/<int:dump_id>/modules/<int:artifact_id>/<str:tag>/` | [GET] | Get the modules data for a specific tag |
| `api/windows/<int:dump_id>/ssdt/`                     |      [GET]      | Get the SSDT data                  |
| `api/windows/<int:dump_id>/ssdt/<int:artifact_id>/<str:tag>/` | [GET] | Get the SSDT data for a specific tag |
| `api/windows/<int:dump_id>/svcscan/`                  |      [GET]      | Get the svcscan data               |
| `api/windows/<int:dump_id>/registry/hivelist/`        |      [GET]      | Get the hivelist data              |
| `api/windows/<int:dump_id>/svcscan/<int:artifact_id>/<str:tag>/` | [GET] | Get the svcscan data for a specific tag |
| `api/windows/<int:dump_id>/loot/`                     |      [GET]      | Get the loot data                  |


## Linux engine

**Definition:** The Linux engine holds all of the results outputed by the volatility3 **Linux** plugins. You can interogate the API to fetch all of the raw data of a specific plugin and even launch specific tasks like computing the handles for a specific process. However, it is recommended to use the API to only get data.

| URL                                                | Allowed Methods |             Description              |
|----------------------------------------------------|:---------------:|:------------------------------------:|
| `api/linux/<int:dump_id>/pstree/`                  |      [GET]      | Get the pstree plugin data           |
| `api/linux/<int:dump_id>/psscan/`                  |      [GET]      | Get the psscan plugin data           |
| `api/linux/<int:dump_id>/kmsg/`                    |      [GET]      | Get the kmsg plugin data             |
| `api/linux/<int:dump_id>/bash/`                    |      [GET]      | Get the bash history data            |
| `api/linux/<int:dump_id>/mountinfo/`               |      [GET]      | Get the mount information            |
| `api/linux/<int:dump_id>/sockstat/`                |      [GET]      | Get the sockstat plugin data         |
| `api/linux/<int:dump_id>/netgraph/`                |      [GET]      | Get the netgraph plugin data         |
| `api/linux/<int:dump_id>/timeline/`                |      [GET]      | Get the timeline chart data          |
| `api/linux/<int:dump_id>/timeliner/`               |      [GET]      | Get the timeline data                |
| `api/linux/<int:dump_id>/malfind/`                 |      [GET]      | Get the malfind plugin data          |
| `api/linux/<int:dump_id>/lsmod/`                   |      [GET]      | Get the lsmod plugin data            |
| `api/linux/<int:dump_id>/tty_check/`               |      [GET]      | Get the TTY check data               |
| `api/linux/<int:dump_id>/psaux/<int:pid>/`         |      [GET]      | Get the psaux data for a specific PID |
| `api/linux/<int:dump_id>/envars/<int:pid>/`        |      [GET]      | Get the environment variables for a specific PID |
| `api/linux/<int:dump_id>/lsof/<int:pid>/`          |      [GET]      | Get the lsof data for a specific PID |
| `api/linux/<int:dump_id>/elfs/<int:pid>/`          |      [GET]      | Get the ELF binaries for a specific PID |
| `api/linux/<int:dump_id>/capabilities/<int:pid>/` |      [GET]      | Get the capabilities for a specific PID |