## Standalone Functions

```gradle
def <function name>(<params...>) {
  // body
}
```

## Project Methods

```gradle
ext.<method name> = {
  // body
}
```

Example
```gradle
// In one gradle file
ext.includeAnotherBuild = {params... ->
   ...
}

// In another gradle file, simply invoke the method.
includeAnotherBuild()
```