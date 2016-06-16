#### Step 1 - Cleanup
* [x] _Minify front-end assets_
* [x] _Add gulpfile to help contributors get up-and-running_
* [x] _Inline angular templates to avoid footprint of multiple template files_
* [x] _Move templates directory to `js/`_
* [x] _Remove `composer.json`_
* [x] _Minimize images in project_
* [x] _Remove current animations_
* [x] _Convert all `.sh` scripts into functions_
* [ ] ~~Add automated process to combine all `.sh` scripts into single file~~
  * Ended up being more difficult to understand and tedious to maintain
* [x] _update & move python server to `server/`_
* [ ] ~~Minimize Node.js dependencies~~
  * Node.js embraces dependencies & OSS. No need to go any further
* [x] _Refactor JS code_

#### Step 2 - New Features
* [x] _C++ server support_
* [x] _C++ Binary server_
* [ ] ~~Manage list of servers (IP/hostname, name) to switch between~~
    * Problem: Each server is on a diff hostname/ip/domain. 
      * Can't make cross-domain ws/AJAX calls to reload app
      * User would have to add list of servers to every LD instance (localStorage)
      * This feature is best reserved for an electron/native app 
* [ ] ~~Switch current server from list of servers~~
* [x] _Make plugins drag-able_
* [x] _Make sorted/dragged plugins sticky across sessions_
* [x] _Make plugins resize-able by user as they see fit_
* [x] Minimize plugins
* [x] Enlarge plugin
* [ ] ~~Minimize plugins which have no data to display~~
  * Bad Idea. Adds no value and conflicts with manually minimized plugin UX
* [ ] Find a better way to display *Schedule Crons* plugin
* [ ] Add visual chart/diagram for Disk Partitions module
* [ ] Hide table-data filter input until user clicks to show it

#### Step 3 - Prepare for Launch
* [ ] Create a landing page for linux-dash on GitHub Pages
  * linux dash is under 400Kb for the entire distribution (all server files + front-end)
  * new c server for embedded and minimalist environments
  * new features
* [ ] Create mock data service for demo (currently using personal $$ on demo server)
* [ ] Docs site
* [ ] Contributor guide