Entity Access Control allows exposing `IQueryable` to client and clients can call certain methods by supplying lambda expressions.

# Where
```javascript
const methods = [
   {
       where: [`x => x.PostID > @0`, 4]
   },
   {
       orderByDescending: [`x => x.DateCreated`]
   },
   {
       select: [`x => new { 
           x.PostType,
           x.Title,
           x.PostID
       }`]
   }
];

const results = await (await fetch("/api/entity/methods/Namespace.Post", {
      headers: { "content-type": "application/json" },
      body: JSON.stringify(methods) })).json();
```