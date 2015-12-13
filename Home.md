## Contents
* [Sample Gradle file](#sample-gradle-file)
* [settings.gradle](#settings-file)

## Sample Gradle file

```gradle
def sourceCompatibility = 1.5
def version = '1.0'

allprojects {
    apply plugin: 'java'
    apply plugin: 'cargo'
    apply plugin: 'cargo-base'
    apply plugin: 'war'

    repositories {
        mavenCentral()
    }
}

project(':services'){
    def spring_version = '3.1.1.RELEASE'

    dependencies {
        testCompile  group: 'junit', name:'junit', version: '4.11'
        testCompile  group: 'org.springframework', name:'spring-test', version: spring_version
        testCompile  group: 'org.codehaus.jackson', name:'jackson-mapper-asl', version: '1.8.5'
        compile group: 'org.slf4j', name:'slf4j-api', version: '1.6.1'
        compile group: 'ch.qos.logback', name:'logback-classic', version: '1.0.13'
        compile group: 'javax.inject', name:'javax.inject', version: '1'
        compile group: 'org.mongodb', name:'mongo-java-driver', version: '2.11.3'
        compile group: 'org.springframework', name:'spring-core', version: spring_version
        compile group: 'org.springframework', name:'spring-web', version: spring_version
        compile group: 'org.springframework', name:'spring-webmvc', version: spring_version
        compile group: 'org.jboss.resteasy', name:'resteasy-spring', version: '3.0.6.Final'
    }


    war {
        archiveName = 'aurora-services.war'
    }
}

project(':entanglement'){

    war {
        from 'src'
        archiveName = 'aurora-entanglement.war'
    }
}

project(':examples'){

    war {
        from 'src'
        archiveName = 'aurora-examples.war'
    }
}

project(':visualizations'){

    war {
        from 'src'
        archiveName = 'aurora-visualizations.war'
    }
}

project(':components'){

    war {
        from 'src'
        archiveName = 'aurora-components.war'
    }
}


buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath 'org.gradle.api.plugins:gradle-cargo-plugin:1.4'
    }
}

cargo {
    containerId = 'tomcat7x'

    deployable {
        file = file('/services/build/libs/aurora-services.war')
        context = 'aurora-services'
    }

    deployable {
       file = file('/entanglement/build/libs/aurora-entanglement.war')
       context = 'aurora-entanglement'
    }

    deployable {
       file = file('/visualizations/build/libs/aurora-visualizations.war')
       context = 'aurora-visualizations'
    }

    deployable {
       file = file('/examples/build/libs/aurora-examples.war')
       context = 'aurora-examples'
    }

    deployable {
        file = file('/examples/build/libs/aurora-components.war')
        context = 'aurora-components'
    }

    remote {
        hostname = 'localhost'
        username = 'tomcat'
        password = 'tomcat'
    }
}
```

## Settings File
```gradle
rootProject.name = 'aurora'
include 'services', 'visualizations', 'examples', 'entanglement', 'components'
```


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


## Projects
TBD

### Project Layout
The default project layout is like Maven's.

| Directory  | Description  |
|------------|--------------|
| src/main/java | The Java source directory |
| src/main/resources | The project resources |
| src/test/java  | The test sources directory |
| src/test/resources | The resource directory for tests |
| src/_sourceSet_/java | The Java source directory for the given source set |
| src/_sourceSet_/resources | The resource directory for the given source set |

### Source Sets
Source sets allow you to customize the project layout.

```gradle
// Source set example
sourceSets {
    main {
        java {
            srcDir 'src/java'
        }
        resources {
            srcDir 'src/resources'
        }
    }
}
```

## Properties
Declared in one of two ways:

1. Using the ``def`` keyword for local properties
1. Using ``ext``, for "extra properties."

In either case, the properties can then be referenced by $<property name>:  e.g., $version.


## The ``buildscript`` block
Used to configure and to fetch 3pty dependencies needed by the build script, not by the project being compiled:  e.g., 3pty Gradle plugins.  It has a ``repositories`` block for specifying the repositories from which to fetch the plugins, and a ``dependencies`` block to add the plugins/dependencies to, say, the classpath.


## References
* https://docs.gradle.org/current/userguide/java_plugin.html#N12154 (Project Layout at 23.4)
* https://spring.io/guides/gs/gradle/
* http://stackoverflow.com/questions/17773817/purpose-of-buildscript-in-gradle

  > Putting [a dependencu] in the buildscript closure ensures that the dependencies are available to be used 
    within the gradle build script itself. Not the output program.

* http://stackoverflow.com/questions/13923766/gradle-buildscript-dependencies

  > The repositories in the buildScript block are used to fetch the dependencies of your buildScript dependencies. 
    These are the dependencies that are put on the classpath of your build and that you can refer to 
    from your build file. For instance extra plugins that exist on the internet.
  > The repositories on the root level are used to fetch the dependencies that your project depends on. 
    So all the dependencies you need to compile your project.
