These are some issues I've encountered with the current StrongDocs implementation.  They are not specific to loopback-datasource-juggler.

### Describing complex properties 

In the below example, the `properties` property may have multiple forms.

```js
 * @param {String} className Name of the model to create.
 * @param {Object} properties Hash of class properties in format `{property: Type, property2: Type2, ...}` or `{property: {type: Type}, property2: {type: Type2}, ...}`
 * @param {Object} settings Other configuration settings.
 * @returns newly created class
```