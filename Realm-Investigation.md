# Summary
This prototype is an investigation into Realm that will attempt to expose limitations, edge cases, performance issues, etc... . It will also be the basis for determining what needs to be done with helper functions or wrappers to make querying, updating, saving, and deleting resources easier when using constraints across collections of objects that are visited.

# Things to Investigate
1. How well does Realm work with Mobx
- How does Live objects work with Realm in the context of Mobx?
- How should we provide Object and Object Collections on a Store? toJS/Serialized? Or as is?
- Is Mobx even necessary?

2. ....