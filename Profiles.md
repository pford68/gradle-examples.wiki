Gradle does not natively support profiles.  They are easy to implement:

1. You could use project properties, then `if-thens` applying different profile Gradle files.
1. You could use domain objects in the Gradle file.[1](#nested-domain-objects)


## Notes
1. <a name="nested-domain-objects"></a>http://mrhaki.blogspot.com/2016/02/gradle-goodness-using-nested-domain.html
   * The importance of this technique transcends profiles.

## References
* http://mrhaki.blogspot.com/2016/02/gradle-goodness-using-nested-domain.html
* http://mrhaki.blogspot.com/2016/02/gradle-goodness-create-objects-with-dsl.html
