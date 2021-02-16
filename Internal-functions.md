# List of internal script functions
## getSystemProperty
```javascript
/*
  Description: Returns the value of given property from the current target system.
  @since 1.4.0

  @param {String}   propertyName           Name of the property to read.
*/
function getSystemProperty()
```

Example:
```javascript
var azureDomain = getSystemProperty("azure.domain.name");
```