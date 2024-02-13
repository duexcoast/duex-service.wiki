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

# Implementation of `Storer` Interface

Within `userdb.go`, we create a `Store` struct, which receives a logger and a
DB. The `*Store` is how we interact directly with the database. We provide the
methods as defined in the core business API to implement the `Storer` interface.

Within these public methods, we write the skeleton of the SQL query as a string 
literal. We will continue to edit this query string further down the callstack, 
as we apply filtering, ordering, and other constructs to the query.

As mentioned elsewhere in this document, we are using the [Named 
Queries](https://jmoiron.github.io/sqlx/#namedParams) functionality provided by 
`sqlx`, so within the query we can bind parameters with the syntax `user_id = 
:user_id`, and simply provide a struct or map to the query function with a field 
or key that corresponds to `:user_id`. The naming conventions for struct fields 
are the same as those for `StructScan`, meaning we can define the corresponding 
database column name for the struct field using the ```db:"columnn_name"``` 
struct tags.

For the `Create`, `Update`, and `Delete` methods, the functions take a 
`user.User` as an argument. Within the functions, we marshall this into a 
`userdb.dbUser`, and simply provide this struct as the argument to the 
`NamedExecContext` function - a wrapper around `sqlx.NamedExecContext` that 
provides logging and tracing.

The implementation of the CUD operations is relatively simple compared to the 
read operations, due to the requirements we have for our queries:

- Filtering
- Ordering
- Paging

We need to apply all of these features to the query string dynamically, and thus 
our approach is different. Instead of providing a struct to the query, we use a 
map, which allows us to add the necessary key/value pairs at runtime as needed.

The basic outline of the `Query` function is this:

- We initialize the `data` map with key-value pairs using the `pageNumber` and 
`rowsPerPage` parameters.
- Create the skeleton of the query as a string literal (e.g., `SELECT * FROM 
users`).
- We call the `applyFilter` method which adds key-value pairs to the `data` map, 
and appends the `WHERE` clause to the query.
- We call the `orderByClause` function, providing it the `order.By` parameter. 
This returns a string containing the `ORDER BY` clause.


# Data Structures

## `data` map
```go
data := map[string]interface{}
```
The `data` map contains the parameters to be provided as bindvars to our
queries. With `sqlx` named queries, we can use the `:param` syntax, with both 
structs and maps. In this case, the key in the map corresponds to the `:param` 
in the query, and is substituted with the corresponding value.

We insert into the `data` map at various locations:

- The `applyFilter` function. We 

# Filtering

The `applyFilter` function takes a `QueryFilter` object as defined in the upper 
core API layer. This object holds the available fields that a query can be 
filtered on for a given domain. Within `applyFilter` we inspect the 
`QueryFilter` object field by field, using the data stored within to construct 
the necessary SQL string.

Because we _may be filtering on multiple fields_ within the `QueryFilter` object, we
can't use a `switch` statement, instead we compare each pointer field against
`nil`. If the field contains data, we add the `QueryFilter` value to the `data`
map. We then construct the appropriate corresponding condition to be inserted in
to the SQL `WHERE` clause, and append it to any other conditions created by
earlier blocks within the function.

# Ordering



# Best Practices

- When marshalling a `time.Time` value into the database, we first set the 
  location to UTC.

- When taking a timestamp from the database and sending it back up into the core 
  API layer, we set the `time.Time` to adjust to the local timezone.
