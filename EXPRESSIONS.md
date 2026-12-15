# Expression lab

Paste each expression into a separate Compose action using the expression editor. Use the exact name of each referenced action.

| Purpose | Expression |
|---|---|
| India calendar date | `convertTimeZone(utcNow(),'UTC','India Standard Time','yyyy-MM-dd')` |
| Elapsed-time cutoff | `addHours(utcNow(),-48)` |
| Filter array predicate in the expression editor | `less(ticks(item()?['Created']),ticks(addHours(utcNow(),-48)))` |
| Count returned items | `length(body('Get_items')?['value'])` |
| Run identifier | `workflow()?['run']?['name']` |
| Try scope status | `actions('Try')?['status']` |

For a repeatable test use `less(ticks('2026-01-01T08:00:00Z'),ticks(addHours('2026-01-03T08:00:00Z',-48)))`. Expect false. Change the first time to 07:59:59Z and expect true.

[Course map](README.md)
