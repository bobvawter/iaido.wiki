If the configuration file contains a `diagAddr` entry, the Iaido process will start an HTTP server that provides diagnostic information about the process.

* `/healthz` returns the string "OK"
* `/configz` returns the current configuration in YAML format
* `/statusz` returns a snapshot of Iaido's internal data-structures. The specific format is not yet stable, and a proper API will be provided in a future release.
* `/debug/pprof` provides access to runtime profiling within the golang runtime.
