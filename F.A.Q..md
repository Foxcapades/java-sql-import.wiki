## Why not just write queries in line in your java files?

The same reason you don't put whiskey in frosted flakes; you may enjoy both, but putting them together is just going to leave a bad taste in your mouth.  More specifically, switching between languages in a single file can make maintaining the code, tracking down bugs, determining author intentions, etc... far more difficult.  It can also wreak havoc on any nifty tools you may use such as syntax highlighting or in-editor linting.

## Why not just use an ORM like &lt;insert-favorite-orm&gt;?

I am not against ORMs, they can be extremely useful in certain situations, like for projects with large amounts of basic database operations.  That being said, from my own experience, I have found that most ORMs struggle with, if not fail entirely, when dealing with complex query structures.

For my personal use cases, more often than not, I am writing writing multi-level report generation or data aggregation queries that deal with things like database specific functions, CTEs, Joins on transformed data, on the fly temp table generation, etc....  These things become extremely tedious if at all possible within ORMs and require studying in-depth library specific functionality for just to try and use small feature.  Even more frustrating is when you pick an ORM specifically because it allows raw query writing, only to find out that the library, in an attempt to provide some other feature, mangles or breaks your raw query entirely.

Also I have found the actual generated query for some of even the "big name" ORM libraries can become a tremendously inefficient mess after even just one or 2 joins.

Basically all of this boils down to: Sometimes ORMs are great, and sometimes it is quicker, easier, and far less painful to just write the SQL yourself.