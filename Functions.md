## Standalone Functions

```gradle
def <function name>(<params...>) {
  // body
}
```

## Project Methods

```gradle
ext.<method name> = {param1, param2, etc. ->
  // body
}
```

Example
```gradle
// In one gradle file
ext.includeAnotherBuild = {
   ...
}

// In another gradle file, simply invoke the method.
includeAnotherBuild()
```