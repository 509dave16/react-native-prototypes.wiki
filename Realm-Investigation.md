# Summary
This prototype is an investigation into Realm that will attempt to expose limitations, edge cases, performance issues, etc... . It will also be the basis for determining what needs to be done with helper functions or wrappers to make querying, updating, saving, and deleting resources easier when using constraints across collections of objects that are visited.

# Notes
- Schema must be passed in at initialization. This means that we'll want a place to store configuration json files or Schema Class. Also as I have found in the past the `path` for the Realm is necessary so that you can have separate Realms on the same device for the same app.
- To have computed properties or other methods that you would typically see on an ORM model, you need to define a Class. So probably best to always define Classes for Realm schemas since we want to have that extra functionality and flexibility.

# Things to Investigate
1. How well does Realm work with Mobx
- How does Live objects work with Realm in the context of Mobx?
- How should we provide Object and Object Collections on a Store? toJS/Serialized? Or as is?
- Is Mobx even necessary?

2. ....