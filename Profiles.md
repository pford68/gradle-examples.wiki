## Background
Gradle does not natively support profiles.  They are easy to implement:

1. You could use project properties, then `if-thens` applying different profile Gradle files.
1. You could use domain objects in the Gradle file.[1](#nested-domain-objects)

However, especially in the case of plugins, Gradle is not really supposed to work that way.  Instead of creating one configuration and making decisions or setting values based on profiles, you should configure plugins that do 90% of what you need, then create separate tasks for alternatives.


## Notes
1. <a name="nested-domain-objects"></a>
   See [this article](http://mrhaki.blogspot.com/2016/02/gradle-goodness-using-nested-domain.html) and [this one](http://mrhaki.blogspot.com/2009/11/gradle-goodness-using-properties-for.html).
   * The importance of this technique transcends profiles.
   * I like the implementation in the second article best of all. 

     ```gradle
     // File: build.gradle
     loadConfiguration()
 
     task printProps << {
        println "serverName:  $config.serverName"
        println "mail.server: $config.mail.server"
        println "mail.port:   $config.mail.port"
     }
 
     def loadConfiguration() {
        def environment = hasProperty('env') ? env : 'dev'
        setProperty 'environment', environment
        println "Environment is set to $environment"
     
        def configFile = file('config.groovy')
        def config = new ConfigSlurper(environment).parse(configFile.toURL())
        setProperty 'config', config
     }
     ```

     ```groovy
     // File: config.groovy
     mail {
       server = 'localhost'
       port = 25
     }
 
     environments {
         dev {
             serverName = 'http://localhost:9090'       
         }
     
         test {
             serverName = 'http://testserver'
             mail {
                 server = 'mail.testserver'
             }
         }
     
         prod {
             serverName = 'http://www.mrhaki.com'
             mail {
                 port = 552
                 server = 'mail.host.com'
             }
         }
     }
     ```

## References
* http://mrhaki.blogspot.com/2009/11/gradle-goodness-using-properties-for.html
* http://mrhaki.blogspot.com/2016/02/gradle-goodness-using-nested-domain.html
* http://mrhaki.blogspot.com/2016/02/gradle-goodness-create-objects-with-dsl.html
* https://blog.gradle.org/maven-pom-profiles *
