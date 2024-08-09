# Description
Conducts deep scanning to find open Copilot Studio bots based on domains or tenant IDs using an automation which utilizes different Copilot Studio & Power Platform mechanics and the Power Platform API, FFUF and Puppeteer.

## Usage
### powerpwn cli
* Run the following command to perform a deep scan of accesible Copilot Studio demo websites based on a domain:<br>
`copilot-studio-hunter deep-scan -d {domain} -t {no. of FFUF threads} -r {no. of FFUF requests per second} -mode {verbose or silent mode to be used in FFUF} -tp {environment solution prefix scan timeout in seconds} -tb {bots scan timeout in seconds}`

* Run the following command to perform a deep scan of accesible Copilot Studio demo websites based on a tenant ID:<br>
`copilot-studio-hunter deep-scan -i {tenant ID} -t {no. of FFUF threads} -r {no. of FFUF requests per second} -mode {verbose or silent mode to be used in FFUF} -tp {environment solution prefix scan timeout in seconds} -tb {bots scan timeout in seconds}`

#### Command Parameters
* **domain**: The domain to query for tenant ID and run FFUF on
* **tenant_id**: The tenant ID to run FFUF on 
* **rate**: Rate limit in seconds between FFUF requests
* **threads**: Number of concurrent FFUF threads
* **timeout_prefix**: The timeout for the solution prefix scan to have (in seconds)
* **timeout_bots**: The timeout for each of the bot scans (one-word/two-word/three-word) to have (in seconds)
* **mode**: Choose between verbose (-v) and silent (-s) mode for FFUF

#### Notes
1. Requires [FFUF](https://github.com/ffuf/ffuf) and [Puppeteer](https://github.com/puppeteer/puppeteer) to be installed and to exist within the path as a prerequisite.