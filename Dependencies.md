## Dependencies
### Scopes
#### Provided
##### The WAR Plugin
The WAR plugin provides the ``providedCompile`` scope.  This is probably the one to use.  You will need "provided" scope largely when creating WARs.  

##### Without the WAR Plugin
Without the WAR plugin, there is a way to get the ``provided`` word to work the same ay in Gradle as it does in Maven--making a dependency available to a project at compile time, but **not** distributing the dependency with the project.  In short, you have to add a configuration and a source set as described [here](https://discuss.gradle.org/t/how-do-i-best-define-dependencies-as-provided/6412).


```gradle
// Enabling provided scope
configurations {
   provided
   compile.extendsFrom provided
}

sourceSets {
   main { compileClasspath += configurations.provided }
}
```

The source set configuration makes the ``provided`` dependencies available at compile time, adding them to the compile-time classpath.
