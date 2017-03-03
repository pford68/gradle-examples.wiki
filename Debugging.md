## Enabling Remote Debugging
Set the `org.gradle.debug` Gradle property to true.

```properties
org.gradle.debug=true
```

```bash
gradle -Dorg.gradle.debug=true build
```


* When set to true, Gradle will run the build with remote debugging enabled, listening on port **5005**. 
* Note that this is the equivalent of adding the following to the JVM command line:

  ```bash
  -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005
  ```
* It will suspend the virtual machine until a debugger is attached.

## References
* https://docs.gradle.org/current/userguide/build_environment.html#sec:gradle_configuration_properties