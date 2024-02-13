# Design Considerations

This document outlines the considerations for the organization of our data 
models, and the organization of functionality across the application, business 
and foundation layers of our project.

# Data models

## Models are not shared across program boundaries

Each layer of our program defines its own data models. This means that the App 
layer has its own models, the core domain APIs in the business layer have their 
own models and the storage packages built underneath the core domain APIs in the 
define their own models as well.

We can't share models across program boundaries, because each boundary has to 
define for itself how data moves in and out across the boundary. We will thus be 
marshalling our models every time we move between layers, maintaining separation 
and giving each layer the flexibility to deal with the data in a way that suits 
the needs of the layer, while still achieving interoperability across layers.

This clean separation of models is crucial because the requirements of the data 
models are different at each layer. In our storage layer we may need struct tags 
for marshalling the structs to the correct rows in the database - we don't want 
to leak this implementation detail across layers, even if the fields in the 
model are exactly equivalent to those in the core domain API package. 

Additionally, even though the field names might be the same across layers, the 
types will be different. In the storage layer, we use specific types required to 
marshal data in and out of the database, such as the Nullable types provided by 
package `database/sql`.


## Core domain business models

In the business layer we organize our data models around the business domains we 
have identified. To begin with, we have:

- User
- Product

The important thing is that the two models are independent. By keeping the logic 
independent, we are ensuring that our application can be scaled horizontally 
with minimal refactoring in the future if need be. Isolating these domains at 
the level of the data model means that we can pull them out into a separate 
service later on if need be. So while our demands are low, each domain will be 
working with the same underlying database instance - but we enforce a separation 
of concerns by providing each model with it's own table. 

Of course, we will run into instances where models in one domain need to refer 
to the data of a model in another domain. For example, we may want to list 
`Product`s and have them sorted by `User` name, but our `Product` model only has 
a `UserID` field. The easy solution is obviously perform a `JOIN` between the 
two tables, but doing so creates the interdependency between domains that we are 
trying to avoid. Instead, our long-term goal is to create an eventing system 
between domains that sends needed data as it is added. In the meantime, we will 
build Views within the database, separate tables derived from existing tables, 
that we will use for this purpose. This represents a compromise between our 
design goal of independence between domains and an engineering priority of 
getting things done. Thus, "*we'll get back to it*".

By keeping isolation between our domains, we allow the storage layer 
implementation to be different for each domain. 

XXX

We want to make use of types as much as reasonably possible when creating our 
models, because this ensures a certain degree of validation. An email field of 
type `mail.Address` is going to provide more assurances than an email field of 
type `string`.

We are performing validation at the application layer.

XXX

## Representing CRUD in our models

Taking the example of our `User` model, we first have the type `User`, 
containing all of the fields a User needs across both our application and the 
storage layer. We can think of this as the *superset of fields* for type `User`.

```go
// User represents information about an individual user.
type User struct {
	ID           uuid.UUID
	Name         string
	Email        mail.Address
	Roles        []Role
	PasswordHash []byte
	Department   string
	Enabled      bool
	DateCreated  time.Time
	DateUpdated  time.Time
}
```

But since we will be performing CRUD operations on `User`, we want to create 
models that make it clear what fields we require when performing a given 
operation. Let's consider type `NewUser`:

```go
// NewUser contains information needed to create a new user.
type NewUser struct {
	Name            string
	Email           mail.Address
	Roles           []Role
	Department      string
	Password        string
	PasswordConfirm string
}
```

By creating a separate data model for `NewUser`, we make it clear that we do not 
require an `ID`, `PasswordHash`, `Enabled`, `DateCreated`, and `DateUpdated` 
field. Explicitly spelling out the dependencies needed for a given operation 
goes a long way in simplifying our mental model.

## Representing `NULL` in Go

While our storage layer will have the concept of `NULL`, representing the actual 
absence of a value - there is no direct equivalent in Go. Go does have the 
concept of `nil`, which is used as the zero value for reference types.

The problem this creates is that, without a little legwork, it is impossible to 
differentiate between whether we actually mean to represent a null value or a 
zero value.

We can make use of `nil` in our data models to differentiate between whether a 
zero value for a given type was provided or no value was provided. The way we do 
this is by creating data models which use pointer semantics for the basic types.

In the example below we have the data model for `UpdateUser`:

```go
type UpdateUser struct {
	Name            *string
    Password        *string
}
```

By using pointer semantics, we can then differentiate between `""` (the zero 
value for a string) and a `NULL` value. The logic below is extracted from the 
`UpdateUser` API method:

```go
if uu.Name != nil {
    usr.Name = *uu.Name
}
```
This also allows us to initialize an `UpdateUser` struct, and only selectively 
update the fields we supply on initialization, with all others remaining 
unchanged.

## Naming

In each domain, we want to have the name of the main data model be the same as 
the package name. For example, `package user` contains the data model for type 
`User`, thus we access the data model as `user.User`. These types will be 
contained in the file `model.go`.

We are using the same package to create the API through which we will access 
users, and have chosen the name `Core` (e.g., the *core* API).

XXX

# Domain API

Each core business domain defines it's data models, and creates an API through 
which they can be accessed. For the user domain, the API is contained in the 
eponymous `user.go`.

This is an area where abstraction is important, as we want our the API to be 
decoupled from any given storage system (e.g., Postgres, MySQL, Redis, Mongo, 
etc.). Thus we define the `Storer` interface. This interface defines the API 
which fulfills our data access needs.

The type `Core` represents our API, and it's methods represent the CRUD 
functionality. Below is a method signature for creating a new user:

```go
func (c *Core) Create(ctx context.Context, nu NewUser) (User, error)
```

We can observe a few things:

- The method uses pointer semantics. We are using an individual `Core` with a 
specific `Storer`, and thus must use pointers.
- The first parameter is a `Context`. We want to provide timeouts and 
cancellation, as potentially provide tracing.
- We use value semanitcs for the NewUser model, and the return type User because 
these both represent data.

Within the `Create` method, we construct a `User` model, using the values 
supplied by the `NewUser` parameter, as well as a hashed password, and values 
for `DateCreated` and `DateUpdated`.

We then use `c.storer.Create` to persist the user. We don't put any business 
logic in this storage layer. We *trust all inputs* at this point. Validation has 
already happened. The only job of the storage layer here is to make the 
necessary calls to the database.

## API methods accept models, not IDs

Lets look at the signature for the `Update` method:

```go
func (c *Core) Update(ctx context.Context, usr User, uu UpdateUser) (User, 
    error)
```

In order to update a `User`, we first need to obtain it. We are making a design 
decision to push that responsibility up to the App layer. If this `Update` 
function were to instead take in a user ID, then every time the `Update` method 
was called, we would need to make a request to read the given user from the DB. 
Even if we already had the `User` from a previous call, we'd still have to make 
that call to the database again.

Instead, by accepting the `User` as a parameter, we eliminate those potentailly 
redundant calls to the database. We only need to get the `User` once. A 
byproduct of this, as is mentioned above, is that we're pushing this 
responsibility up to the application layer.

The same holds true for the `Delete` method, to delete a user we must first 
supply a `User`. This means that the App layer must first check if that user is 
valid (does the user exist?), and this goes back to our delegation of 
responsibilities: the App layer is responsible for validation.

## API design

We can once again look at the core API in `package user` to see instructive 
design decisions. Looking at the methods in our storage API, we can see some 
naming conventions:

- Instead of Read, or Retrieve, we have decided to use `Query`.
- We then have separate methods for querying a user by different fields, all 
following the same convention: `QueryBy$X`.

## Querying

Anytime we have a method that returns a collection, we need to implement paging. 
Without paging we will run out of memory and crash our server, overload our 
available network bandwidth, and potentially cause cascading failures once our 
dataset gets too large.

### Filtering collections

We also want to implement filtering and ordering when querying a collection. In 
order to implement filtering we create a `QueryFilter` struct containing the 
fields we wish to be able to filter by:

```go
// QueryFilter holds the available fields a query can be filtered on.
type QueryFilter struct {
	ID               *uuid.UUID    
	Name             *string       
	Email            *mail.Address 
	StartCreatedDate *time.Time    
	EndCreatedDate   *time.Time    
}
```
- We are using pointer semantics because we are creating a `QueryFilter` object 
which has only one field set, thus we need to be able to distinguish between 
zero values and `NULL` values.
- We implement methods for each field (with the field as the method parameter), 
to allow us to set the `QueryFilter` object with the appropriate data. 

### Ordering collections

When we receive an API call to the route `/users`, the desired filtering and 
ordering is delivered as a query string parameter in the URL. Something in the 
form of: `/users?orderBy=name`.

Ordering operations are easier to abstract across packages than filtering (we 
filter by specific fields). We have created a specifc package with the logic for 
ordering operations, `package order`. The key function is `Parse`, which reads 
the URL query string and constructs an `order.By` struct if the input is valid. 

Both ordering and filtering are data-driven operations, and are are used by the 
App layer. The `order.By` and `user.QueryFilter` objects are constructed in the 
App layer, and passed into the core user API as parameters on query methods.

## Allowed core dependencies

In our core business API for `package product`, we taken in a `*user.Core`. This 
is allowed, because the data model for `Product` has a `UserID` field. This is 
the rule that helps us decide what's allowed: is the relationship specified in 
the data model?

We could not, on the other hand, have a `*product.Core` in our `*user.Core`, 
because there is no relationship relfected in the data model for type `User`: a 
`User` does not have a `ProductID`.

# View based domains

These domains are usually for reports. Reports are aggregations of data. While 
we could store this data in it's own table and still maintain firewalls between 
domains if we build an eventing system, we are going to cheat for the time being 
and use DB Views.

Some of our APIs will be based off a derived View in the storage layer, rather 
than a table. While these are still core APIs, we place these domains under the 
`cview` directory (core view) just to help with maintaining an accurate mental 
model.
