Jugehost Desgin
====

Judgehost in Golang, Powered by Docker

### Overview

* No Status Judgehosts
* Easy to manage
* Dockerize Each Judge
* Timing, Memory, Output limit guarantee
* Detailed Judge info feedback
* Robust

### Desgin Specifications

* Config File use *.toml config file
* Download certain file to downloader and cache it
* Create a docker when submission comes
* Get the CPUSet Info and ensure max docker instance do not exceed cpu count

### Full Steps

* Register to OJ Server
* Fetching Result from Server
* Fetched Result, Start Judge
 * Get Program
 * Get Build Executables (from downloader)
 * Create a docker to build program
 * Get Run Executables, Compare Executables (from downloader)
 * For each Testcase (from downloader)
  * Get testcase[i]
  * Create a docker to run program
  * Run Compare Program
  * Write Feedback
 * Judged Finished
* Finished Judge, Send Feedback to Server
* Fetching Result from Server