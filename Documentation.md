Welcome to the [linux-dash](http://linuxdash.com/) wiki!

This project is a drop-in, minimal-dependency web dashboard for linux servers. It provides a web interface for useful linux server information and statistics. 

[Try out the demo!](http://linuxdash.com/demo.html)

* [Project Goals](#wiki-project-goals)
* [Documentation](#wiki-documentation)
* [Dependencies](#wiki-dependencies)

## Project Goals

* Visual UX is the **highest** priority
* Drop-in install
  * Minimal dependencies to libraries and packages (PHP/Linux packages)
  * Main page to remain an HTML file
* Support for:
  * OS / Linux versions: Debian 6+, RHEL, Fedora, Ubuntu 11.04+, Mint/CentOS
  * Browsers: Chrome, Safari, Firefox. (latest major releases)
  * Back-end: PHP 5.3+, BASH
* Easily digest-able documentation for application and each widget
* Modular approach to JS code

## Documentation

## Stack

* **Backend**: Shell scripts 
 * Located in [/server/modules/shell_files](https://github.com/afaqurk/linux-dash/tree/master/server/modules/shell_files)
* **Middleware**: Node.js, PHP, Go, Python
 * Located in [/server](https://github.com/afaqurk/linux-dash/tree/master/server)
 * Serve as simple routers to the shell scripts
 * Only one platform can be used at a time
* **Front-end**: AngularJS app 
 * Located in [/js](https://github.com/afaqurk/linux-dash/tree/master/js)
 
This application is written in shell scripted back-end, AngularJS front-end (bootstrap, jquery), and very simple middle-ware to allow support for Node.js, PHP, Go, and Python.


### Contribute
All widgets should answer the following questions:
  * What data does it display?
  * List of all back-end files this functionality uses (sh directory)
  * How does it obtain that data (shell command, php parses system file, etc.)
  * Any assumptions/predictive calculations made? If so, please explain briefly

### List of Current Widgets

* General info
* Load Average
* RAM
* Disk Usage
* Users
* Software
* IP
* Internet Speed
* Online
* Processes
* Logs

## Dependencies

* Web server configured for PHP
* PHP 5, `php5-json`