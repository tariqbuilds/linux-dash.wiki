
## Table of Contents
- [Install with YunoHost](#install-with-yunohost)
- [Install manually](#install-manually)
 - [**Step 1:** Download](#step-1-download-linux-dash)
 - [**Step 2:** Secure](#step-2-secure-linux-dash)
 - [**Step 3:** Start Linux Dash](#step-3-start-linux-dash)

### Install with YunoHost
[A package for Linux-Dash](https://github.com/M5oul/linuxdash_ynh) is done for [YunoHost distribution](https://yunohost.org/).
```bash
sudo yunohost app install https://github.com/M5oul/linuxdash_ynh
```

### Install manually
#### Step 1: Download Linux Dash

Clone the git repo
```sh
git clone https://github.com/afaqurk/linux-dash.git
```

Or download it **[here](https://github.com/afaqurk/linux-dash/archive/master.zip)**.

<br/>

#### Step 2: Secure Linux Dash

**It is strongly recommended** that all Linux Dash installations be protected via a security measure of your choice.

<br/>
#### Step 3: Start Linux Dash
<h6 align="center">
Linux Dash can be run in: <u>Node.js</u>, PHP, Go, or Python. 
<br/>
<sub>
* Node.js is the recommended platform since it supports websockets.
</sub>
</h6>

First, navigate to the `linux-dash` folder you downloaded or cloned.

Then, refer to the section for your preferred platform:

##### Node.js

Install NPM dependencies
```
npm install
```

Start Linux Dash 
```
node server/
```

Default port for Linux Dash is 80. You may change this in [server/index.js on line 9](https://github.com/afaqurk/linux-dash/blob/master/server/index.js#L9)

<br/>
##### PHP
1. Make sure you have the `exec`, `shell_exec`, and `escapeshellarg` functions enabled
2. Restart your web server (Apache, nginx, etc.) 
  - For PHP + Apache setup follow the [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-dash-on-ubuntu-14-04).
  - For help with nginx setup, see [this gist](https://gist.github.com/sergeifilippov/8909839) by [@sergeifilippov](https://github.com/sergeifilippov).

<br/>
##### Go
Go to the `linux-dash/server` folder and run 
```
go run index.go
```

To build a binary, run `go build && ./server -h`. See [@tehbilly](https://github.com/sergeifilippov)'s notes [here](https://github.com/afaqurk/linux-dash/pull/281) for binary usage options

##### Python
Run `./python-server.py` will run a server on 8081 port.