In the `StatusCheck` function we do not simply ping the DB, because that doesn't 
tell us whether the execution engine is also working - we want to run a query as 
well (doesn't really matter what it is, in our case: `SELECT true`)

# Migrations

We are storing our migration files with our codebase, keeping the code and db in 
sync at the commit-level. When we pull down a commit, we can run a migration and 
get the database in the correct state.

# Storage Packages

Our storage packages which directly communicate with the database are going to 
be located directly under the core package for each domain. The storage 
implementations are very specific to each domain, and thus there is no 
reusability.

To walk through an example, in our business `user` package, we will have a layer 
(directory) named `stores`. We are creating a layer because there might be 
multiple implementations of the `Storer` interface defined by `package user`.

Next to the models, we define marshalling/unmarshalling functions for taking a 
model from the core API layer and bringing it to the storage layer, and vice 
versa.

# Filtering

The `applyFilter` function takes a `QueryFilter` object as defined in the upper 
core API layer. This object holds the available fields that a query can be 
filtered on for a given domain. Within `applyFilter` we inspect the 
`QueryFilter` object field by field, using the data stored within to construct 
the necessary SQL string.

# Best Practices

- When marshalling a `time.Time` value into the database, we first set the 
location to UTC.

- When taking a timestamp from the database and sending it back up into the core 
API layer, we set the `time.Time` to adjust to the local timezone.
