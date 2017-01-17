## Background
Gradle does not natively support profiles.  They are easy to implement:

1. You could use project properties, then `if-thens` applying different profile Gradle files.
1. You could use domain objects in the Gradle file.[1](#nested-domain-objects)

However, especially in the case of plugins, Gradle is not really supposed to work that way.  Instead of creating one configuration and making decisions or setting values based on profiles, you should configure plugins that do 90% of what you need, then create separate tasks for alternatives.


## Notes
1. <a name="nested-domain-objects"></a>
   See [this article](http://mrhaki.blogspot.com/2016/02/gradle-goodness-using-nested-domain.html) and [this one](http://mrhaki.blogspot.com/2009/11/gradle-goodness-using-properties-for.html).
   * The importance of this technique transcends profiles.

## References
* http://mrhaki.blogspot.com/2009/11/gradle-goodness-using-properties-for.html
* http://mrhaki.blogspot.com/2016/02/gradle-goodness-using-nested-domain.html
* http://mrhaki.blogspot.com/2016/02/gradle-goodness-create-objects-with-dsl.html
* https://blog.gradle.org/maven-pom-profiles *
