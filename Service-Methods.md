This page provides details regarding the service methods that are exposed by the VirusTotal DXL Python Service. When a `DXL request` message is received, each of these methods will invoke the corresponding VirusTotal API method (via HTTPS) method return the result as a `DXL response` message.

## File Report

Retrieves an existing file scan report for the specified file(s).

* **DXL Request Topic**
  * `/opendxl-virustotal/service/vtapi/file/report`
* **Parameters**
  * `resource` : (Public/Private)
  * `allinfo` : (Optional, Private)
* **VirusTotal Documentation**
  * [Public API Documentation](https://www.virustotal.com/en/documentation/public-api/#getting-file-scans)
  * [Private API Documentation](https://www.virustotal.com/en/documentation/private-api/#get-report)