The behavior of Gradle can be configured with Gradle properties, set either from the command line (for a single run) or in a `gradle.properties` file located in `$GRADLE_USER_HOME`.

## Gradle Properties
I won't list all of them here.  See the complete list [here](https://docs.gradle.org/current/userguide/build_environment.html#sec:gradle_configuration_properties) .

### `org.gradle.debug`
When set to true, Gradle will run the build with remote debugging enabled, listening on port 5005. Note that this is the equivalent of adding -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005 to the JVM command line and will suspend the virtual machine until a debugger is attached.

## References
* [Gradle Configuration Properties](https://docs.gradle.org/current/userguide/build_environment.html#sec:gradle_configuration_properties)