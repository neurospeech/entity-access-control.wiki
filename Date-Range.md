In EAC, we cannot perform Group By on subquery with filters, we need to join table with DateRangeView function to achieve certain reporting.

This is limitation by SQL Server.

Alternative is to create a cross join with DateRangeView(start, end, step) function which will return actual rows and you can then perform sum/count over query within given date range.

```typescript

   // make sure you retrieve only one object
   this.entityService.Query(Account)
       .joinDateRange(start, end, "Day")
       .select((x) => ({
           posts: x.posts.where((p) => p.dateCreated >= x.range.startDate && p.dateCreated < x.range.endDate).count(),
           reviews: x.reviews.where((r) => r.dateCreated >= x.range.startDate && r.dateCreated < x.range.endDate).count()
       });
```
