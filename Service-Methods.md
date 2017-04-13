This page provides details regarding the service methods that are exposed by the VirusTotal DXL Python Service. When a `DXL Request` message is received, each of these methods will invoke the corresponding VirusTotal API method (via HTTPS) and return the result as a `DXL Response` message.

The VirusTotal DXL Python Service uses JSON payloads for both the `DXL Request` and `DXL Response` messages.

## File Report

Retrieves an existing file scan report for the specified file(s).

* **DXL Request Topic**
  * `/opendxl-virustotal/service/vtapi/file/report`
* **Request Fields**  
  (See VirusTotal Documentation for field details)
  * `resource` : (Required, Public/Private)
  * `allinfo` : (Optional, Private)
* **Response Fields**
  * See VirusTotal Documentation
* **VirusTotal Documentation**
  * [Public API Documentation](https://www.virustotal.com/en/documentation/public-api/#getting-file-scans)
  * [Private API Documentation](https://www.virustotal.com/en/documentation/private-api/#get-report)

## File Rescan

This method rescans existing files in VirusTotal's file store without resubmitting them.

* **DXL Request Topic**
  * `/opendxl-virustotal/service/vtapi/file/rescan`
* **Request Fields**  
  (See VirusTotal Documentation for field details)
  * `resource` : (Required, Public/Private)
  * `date` : (Optional, Private)
  * `period` : (Optional, Private)
  * `repeat` : (Optional, Private)
  * `notify_url` : (Optional, Private)
  * `notify_changes_only` : (Optional, Private)
* **Response Fields**
  * See VirusTotal Documentation
* **VirusTotal Documentation**
  * [Public API Documentation](https://www.virustotal.com/en/documentation/public-api/#rescanning-files)
  * [Private API Documentation](https://www.virustotal.com/en/documentation/private-api/#rescan)

## URL Report

Retrieves an existing scan report for the specified URL(s).

* **DXL Request Topic**
  * `/opendxl-virustotal/service/vtapi/url/report`
* **Request Fields**  
  (See VirusTotal Documentation for field details)
  * `resource` : (Required, Public/Private)
  * `scan` : (Optional, Public/Private)
  * `allinfo` : (Optional, Private)
* **Response Fields**
  * See VirusTotal Documentation
* **VirusTotal Documentation**
  * [Public API Documentation](https://www.virustotal.com/en/documentation/public-api/#getting-url-scans)
  * [Private API Documentation](https://www.virustotal.com/en/documentation/private-api/#url-report)

## URL Scan

This method allows URLs to be submitted for scanning.

* **DXL Request Topic**
  * `/opendxl-virustotal/service/vtapi/url/scan`
* **Request Fields**  
  (See VirusTotal Documentation for field details)
  * `url` : (Required, Public/Private)
* **Response Fields**
  * See VirusTotal Documentation
* **VirusTotal Documentation**
  * [Public API Documentation](https://www.virustotal.com/en/documentation/public-api/#scanning-urls)
  * [Private API Documentation](https://www.virustotal.com/en/documentation/private-api/#url-scan)

## IP Address Report

Retrieves a report on the specified IP address.

* **DXL Request Topic**
  * `/opendxl-virustotal/service/vtapi/ip-address/report`
* **Request Fields**  
  (See VirusTotal Documentation for field details)
  * `ip` : (Required, Public/Private)
* **Response Fields**
  * See VirusTotal Documentation
* **VirusTotal Documentation**
  * [Public API Documentation](https://www.virustotal.com/en/documentation/public-api/#getting-ip-reports)
  * [Private API Documentation](https://www.virustotal.com/en/documentation/private-api/#ip-report)

## Domain Report

Retrieves a report on the specified domain.

* **DXL Request Topic**
  * `/opendxl-virustotal/service/vtapi/domain/report`
* **Request Fields**  
  (See VirusTotal Documentation for field details)
  * `domain` : (Required, Public/Private)
* **Response Fields**
  * See VirusTotal Documentation
* **VirusTotal Documentation**
  * [Public API Documentation](https://www.virustotal.com/en/documentation/public-api/#getting-domain-reports)
  * [Private API Documentation](https://www.virustotal.com/en/documentation/private-api/#domain-report)
