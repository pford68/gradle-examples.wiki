I won't re-list them here, see [Gradle Command Line](https://docs.gradle.org/current/userguide/gradle_command_line.html) for the complete list.

## Options
The list of options includes optiosn for setting log levels, debug mode, system properties, dry-runs, project directories, threads, quiet/verbose, Gradle UIm=, etc.

For example:

* `-d, --debug` for debug mode
* `-P, --project-prop` for setting a project property
* `-D, --system-prop` for setting a system property
* `-i, --info` for setting the log level to `info` 

## Daemon Options
Among other options, you can specify running without a daemon, which sometimes is necessary in order to run clean up tasks, deleting resources locked by the daemon.

* `--no-daemon` runs without daemon


## Environment Variables


## References
* [Gradle Command Line](https://docs.gradle.org/current/userguide/gradle_command_line.html)