These are some issues I've encountered with the current StrongDocs implementation.  They are not specific to loopback-datasource-juggler, but many example are drawn from this repo.

### Describing complex properties 

In [DataSource.create()](https://github.com/strongloop/loopback-datasource-juggler/blob/master/lib/datasource.js#L537), for example, the `properties` property may have multiple forms.  The description below doesn't capture all the possibilities; e.g. the acls example given in the comments.

```js
 * @param {String} className Name of the model to create.
 * @param {Object} properties Hash of class properties in format `{property: Type, property2: Type2, ...}` or `{property: {type: Type}, property2: {type: Type2}, ...}`
 * @param {Object} settings Other configuration settings.
 * @returns newly created class
```

### Referencing another object type

In [DataSource.attach](https://github.com/strongloop/loopback-datasource-juggler/blob/master/lib/datasource.js#L674) we would like to be able to make `{Function} modelClass` link to the required class.

### Multiple data types allowed
In [DataSource.prototype.automigrate()](https://github.com/strongloop/loopback-datasource-juggler/blob/master/lib/datasource.js#L721) we would like to be able to show in the Arguments table that the models argument can be either a String or an array of Strings, perhaps with something like `{String}|{String[]}`. 

```
@param {String} models Models to be migrated.  If not present, apply to all models.  This can also be an array of Strings.
```

### Specify "any" type
We would like to be able to specify a parameter or return value can be anything, with notation like ```{*}```.  