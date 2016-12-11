Applying a plugin to a project allows the plugin to extend the project's capabilities. It can do things such as:

* Extend the Gradle model (e.g. add new DSL elements that can be configured)
* Configure the project according to conventions (e.g. add new tasks or configure sensible defaults)
* Apply specific configuration (e.g. add organizational repositories or enforce standards)
* By applying plugins, rather than adding logic to the project build script, we can reap a number of benefits. 

Applying plugins:
* Promotes reuse and reduces the overhead of maintaining similar logic across multiple projects
* Allows a higher degree of modularization, enhancing comprehensibility and organization
* Encapsulates imperative logic and allows build scripts to be as declarative as possible

## ``apply plugin``
This is legacy.  There is a new DSL in Gradle 3.

## Plugin DSL

```gradle
plugins {
  id '<the id>'
} 

plugins {
    id «plugin id» version «plugin version» [apply «false»]
}
```

## Writing Plugins
TBD

## References
* https://docs.gradle.org/current/userguide/plugins.html
* https://docs.gradle.org/current/userguide/custom_plugins.html