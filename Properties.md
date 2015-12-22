Properties are declared in one of two ways:

1. Using the ``def`` keyword for local properties
1. Using ``ext``, for "extra properties."

In either case, the properties can then be referenced by $<property name>:  e.g., $version.


## Properties vs. Variables
Variables are declared with the ``def`` keyword.  They are only visible in the scope in which they are declared.  

On the other hand, any **property** in a project build script is also visible to all the sub-projects. You can use properties to define common configurations, and to extract build logic into methods which can be reused by the sub-projects.

## References
* https://docs.gradle.org/current/userguide/organizing_build_logic.html

  > Any method or property defined in a project build script is also visible to all the sub-projects. You can use this to define common configurations, and to extract build logic into methods which can be reused by the sub-projects.