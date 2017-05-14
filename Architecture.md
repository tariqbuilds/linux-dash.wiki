# Linux Dash: Documentation

## Architecture

Linux Dash has 3 main layers: the UI, Server-side wrappers, & the system Data Pipeline.

### UI
The UI of Linux Dash, as in what the users interact with on their installations (or the demo page), is an Angular 1.3 application. It is a fairly involved application as it is written from scratch and leverages a handful of libraries to accomplish everything you see on Linux Dash. It uses gulp as the build process.

The application first checks to see if websockets are supported by the server-side implementation being used *and* the client-side web browser. If websockets are not supported, it falls back to basic HTTP polling.

The source code for the UI can be found under [src/js](https://github.com/afaqurk/linux-dash/tree/master/src/js) directory of the project. 

### Server-side

The server-side implementation of Linux Dash is available in several languages (Node.js, Python, Go, & PHP). The reason this approach is taken is because majority of the complexity is in the layer which fetches & processes the system data. This allows the server-side implementations to remain wrappers which serve as simple router applications for funneling requests from the client to the Data Pipeline. 

The source code for the server-side implementations can be found in [app/server/](https://github.com/afaqurk/linux-dash/tree/master/app/server) directory.

### Data Pipeline

### [Contributor's Guide]()

