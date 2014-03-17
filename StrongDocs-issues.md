These are some issues I've encountered with the current StrongDocs implementation.  They are not specific to loopback-datasource-juggler.

### Describing complex properties that may have multiple forms, e.g. the `properties` property below.

```js
 * @param {String} className Name of the model to create.
 * @param {Object} properties Hash of class properties in format `{property: Type, property2: Type2, ...}` or `{property: {type: Type}, property2: {type: Type2}, ...}`
 * @param {Object} settings Other configuration settings.
 * @returns newly created class
```