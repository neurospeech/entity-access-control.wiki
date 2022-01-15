Entity Access Control allows exposing `IQueryable` to client and clients can call certain methods by supplying lambda expressions.

# Where
```javascript
const options = {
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
      body: JSON.stringify(methods) })).json();
```

Basically each method is just an array with first string parameter stating method to execute, lambda expression with `@%` parameter placeholder followed by parameters to be replaced in the lambda expression at execution time.