Given here are some thoughts about how to share data model state in the backend and frontend.

The backend is programmed in Python and comprises an application webservice ("webapi"), the CLI, and the ECT API.
The frontend will presumably use [Electron](http://electron.atom.io/) and comprise a GUI based on HTML and JS (or TS), possibly using [Angular 2](https://angular.io/). 

We first given some basic design constraints/requirements (ordered by priority):

1. The majority of functions available in the frontend GUI shall be available in the backend (Python) API and CLI as well
2. On a data model save request, the data model's state should indicate the outdated elements so that an only changed parts must be saved (to external files)
3. Undo/redo shall be easy to implement in the frontend GUI and preferably also in the CLI
