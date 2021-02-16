# List of internal script functions
## getSystemProperty
```
/*
  Description: Returns the value of given property from the current target system.
  @param {String}   propertyName           Name of the property to read.
*/
function getSystemProperty()
```

Example:
```
var azureDomain = getSystemProperty("azure.domain.name");
```