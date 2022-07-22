Entity Access Control allows exposing `IQueryable` to client and clients can call certain methods by supplying lambda expressions.

# Where, OrderByDescending, Select
```javascript
const body = {
   start: 0,
   size: 20,
   methods: [
      ["where", "x => x.PostID > @0", id],
      ["orderByDescending", "x => x.DateCreated"]
      ["select", `x => new { 
           x.PostType,
           x.Title,
           x.PostID
       }`]
};

const results = await (await fetch("/api/entity/methods/Namespace.Post", {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify(body) })).json();
```

Basically each method is just an array with first string parameter stating method to execute, lambda expression with `@%` parameter placeholder followed by parameters to be replaced in the lambda expression at execution time.

# Save
Saving is easy, just send the entity, or entities ...

```typescript

   const body = [
      { $type: "Namespace.Post", ... other fields..., .. navigations ... , tags: [ { name: "public", value: "public" } ] },
      { $type: "Namespace.Post", ... keys... , $deleted: true // to delete entity }
   ];
   const results = await (await fetch("/api/entity/save", {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify(body) })).json()
```