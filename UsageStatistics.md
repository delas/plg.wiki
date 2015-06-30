The anonymous statistics collected include:
- The OS of the user and the number of CPUs;
- The activity code performed, one of:
  - `APPLICATION_STARTED`;
  - `APPLICATION_CLOSED`;
  - `PROCESS_RANDOMIZED`;
  - `PROCESS_OPENED` (no information on the filesystem is recorded);
  - `PROCESS_SAVED` (no information on the filesystem is recorded);
  - `PROCESS_EVOLVED`;
  - `PROCESS_DELETED`;
  - `LOG_GENERATED`;
  - `STREAM_CONFIGURED` (no host information is recorded);
  - `STREAM_STARTED`;
  - `STREAM_STOPPED`;
  - `CHANGED_CONSOLE_VISIBILITY`.

No other information is collected. We plan to use this data to see the most used features and therefore improve the usability in future release.

### Trust
Please, note that you _do not_ have to trust this page: you can [read the source code](https://github.com/delas/plg/tree/master/plg/src/plg/gui/remote), you can download and compile the software by yourself. The Java package responsible for the "remote logging" is called [`plg.gui.remote`](https://github.com/delas/plg/tree/master/plg/src/plg/gui/remote).