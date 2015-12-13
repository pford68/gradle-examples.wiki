## Contents
* [Sample Gradle file](#sample-gradle-file)
* [settings.gradle](#settings-file)
* [Lifecycle](#lifecycle)
* [Build files](#build-files)
  * [Structure](#structure)
* [Repositories](#repositories)
  * [Repository Table](#repository-table)
  * [Custom Repositories](#custom-repositories)
* [Dependencies](#dependencies)
  * [Scopes](#scopes)
    * [Provided](#provided)
* [Projects](#projects)
  * [Project Layout](#project-layout)
  * [Source Sets](#source-sets)
* [Properties](#properties)
* [The ``buildScript`` block](#the-buildscript-block)
* [Gradle Wrapper (gradlew)](#gradle-wrapper)
* [Tasks](#tasks)
* [Plugins](#plugins)
* [Multi-project builds](#multi-project-builds)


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

## Lifecycle
TBD

## Build Files
### Structure
TBD


## Repositories
To add a repository to the build, you list in the ``repositories`` closure:

```gradle
repositories {
   mavenCentral()
}
```

### Repository Table
|Repository    | Value  | Description |
|-------------- |----------------- |-------------------|
| Maven Central| mavenCentral() | http://repo1.maven.org/maven2 |
| Bintray's JCenter | jCenter() | An up-to-date collection of all popular Maven and Bintray artifacts |
| Your local repo  | mavenLocal() | Use this for using the output of one subproject in another  |



### Custom repositories
To use a different repository from those listed above, add it to the ``repositories`` closure by adding:

1. The type of repo it is (e.g., ``maven`` or ``ivy``)
1. The URL for the repo

``` gradle
repositories {
    maven {
        url "http://repo.mycompany.com/maven2"
    }
}
```

To add login credentials to such a repository:

```gradle
repository {
   maven {
      credentials {
         username "myusername"
         password "password"
      }
      url "http://someurl/repo"
  }
}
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

## Gradle Wrapper
It is the preferred way to build with Gradle, allowing users to build with Gradle without having it installed on their systems.  The Gradle Wrapper files are designed to be committed to source control so that anyone can build the project without having to first install and configure a specific version of Gradle.  The Gradle Wrapper consists of a batch script for Windows and a shell script for OS X and Linux. These scripts perform the magic that allows you to run a Gradle build without requiring that Gradle be installed on your system. 

To use Gradle Wrapper:

1. Add the following block to the bottom of your build.gradle.

  ```gradle
  task wrapper(type: Wrapper) {
      gradleVersion = '2.3'
  }
  ```
1. Run ``gradle wrapper``.  
   * After this task completes, you will notice a few new files. 
   * The two scripts are in the root of the folder, while the wrapper jar and properties files have been added to a new gradle/wrapper folder.



The Gradle Wrapper is now available for building your project. **Add it to your version control system, and everyone that clones your project can build it just the same.** It can be used in the exact same way as an installed version of Gradle. Run the wrapper script to perform the build task, for example:

```
./gradlew build
```

The first time you run the wrapper for a specified version of Gradle, it downloads and caches the Gradle binaries for that version. Again, the Gradle Wrapper files are designed to be committed to source control so that anyone can build the project without having to first install and configure a specific version of Gradle.


## Tasks
TBD

## Plugins
TBD

## Multi-Project Builds
A multi-project build is a build where you build more than one project during a single execution of Gradle. You have to declare the projects taking part in the multiproject build in the settings file.  

Multi-project builds are always represented by a tree with a single root. Each element in the tree represents a project. A project has a path which denotes the position of the project in the multi-project build tree. In most cases the project path is consistent with the physical location of the project in the file system. However, this behavior is configurable. 

The project tree is created in the settings.gradle file. By default it is assumed that the location of the settings file is also the location of the root project. But you can redefine the location of the root project in the settings file.

### Hierarchical structure

```gradle
include 'project1', 'project2:child', 'project3:child1'
```

The ``include`` method takes project paths as arguments. The project path is assumed to be equal to the relative physical file system path. For example, a path 'services:api' is mapped by default to a folder 'services/api' (relative from the project root). You only need to specify the leaves of the tree. This means that the inclusion of the path 'services:hotels:api' will result in creating 3 projects: 'services', 'services:hotels' and 'services:hotels:api'.


### Flat structure

```gradle
includeFlat 'project3', 'project4'
```
The includeFlat method takes directory names as an argument. These directories need to exist as siblings of the root project directory. The location of these directories are considered as child projects of the root project in the multi-project tree.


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
