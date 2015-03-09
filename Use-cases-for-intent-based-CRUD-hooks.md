We recently received some feedbacks on the intent-based CRUD hooks. 

- https://github.com/strongloop/loopback-datasource-juggler/pull/488
- https://github.com/strongloop/loopback-datasource-juggler/issues/482

There are issues and ideas raised. We would like to fully understand the use cases to decide what's the best way to enhance the hook apis, especially the `ctx` structure. Community input is critical to make the exercise successful. Please contribute your use cases below.

There are different types of methods that trigger a hook function:

1. prototype methods, such as `updateAttributes`, `save`, and `delete`. They work on a given model instance.
2. static methods, such as `create`, `updateAll`, and `deleteAll`. They work on the a given model class.

There are different purposes for hooks that I can see:

1. In a `before` hook, perform additional operations.
2. In a `before` hook, run some validations and fail fast.
3. In a `before` hook, change/transform the input to the target DB operation.
4. In a `after` hook, perform additional operations based on the outcome of the CRUD.
5. In a `after` hook, change/transform the output from the target DB operation so that the callback/promise will receive a modified result.

Hooks typically need to __read__ some information from the `ctx` object and __write__ some information back to hook to influence downstream operations (another hook, the target method or error handler).

Use cases from Raymond:

- Calculate a license key for a subscription record before it's save to the DB. The license key is derived from multiple properties of the subscription, such as userId, product, and expiration date.
- Automatically set the `created` and `modified` timestamps depending on if the intent is to create or update.
- Hash the password for the user record.
- Perform cascade deletion 

Use cases from Fabien:

- https://gist.github.com/fabien/9f64a306f312c8caa444