This page describes the architectural layout of the application.

# Layers
There are four basic layers of the application (from bottom to top):
* Persistence layer
* Internal services layer
* Services layer
* Views \ API endpoints layer

Each layer has a determined input and output data form and responsibilities,
all described below in the corresponding sections. Objects in the individual
layers should communicate downwards only, i.e. only with the objects in one
layer below. Object must not call methods from the object of the same or higher
layer, as they must not skip a layer in the hierarchy. The diagram below shows
a correct communication flow:

[[images/interaction_between_layers.jpg]]

## Persistence Layer

This layer deals with the access to the database.

The main class types in this layer are:
- Entities
- Data Access Objects (DAO)

### Entities
The objects representing the records of the tables in the database.

### Data Access Objects
Each DAO corresponds to exactly one and only one entity - the methods contained
in a DAO cannot create, read from, update or delete data from more than one
table in the database. The resulting data of any query must not be an entity - 
the data contained in the entity should be mapped on a dictionary (DTO - Data
Transfer Object), and then returned.

## Internal Services Layer

In this layer, the internal services deal with the functionalities related to
one chunk of data, mostly coming from one entity as well, but the tasks of the
methods are more specific and based on data transformation, for example, the
method `user_internal_service.check_if_user_exists` uses the method
`user_dao.read_by_user_name` (generic, returning the bare user data or `None`)
to transform the response in a simple answer - yes or no (specific, boolean).

The purpose of this layer is to extract specific tasks that will most likely be
used by more than one service, and to limit the number of the utilities modules
and private methods in services.

## Services Layer

The services deal with the specific business tasks, mostly requiring data from 
any database tables. There many functionalities are combined into one complex
process.

**Responsibilities of a service:**
- Transaction management - a service transactional method provides and manages
a persistence context for all used methods from a lower layers. This way it is
guarantied, that the whole operation can be completed, or rolled back, in one
transaction.
- Error handling and logging - the exceptions raised by the lower layers are
caught here and returned as a message  in the response.
- Returning a standardized response, containing two obligatory fields: `status`
and `message`.

## API endpoints Layer

The layer containing API endpoints - the web-service endpoints.

**Responsibilities of an endpoint:**
- Request processing
- Retrieving the data from requests
- Calling services to process the retrieved data
- Gathering the data from services and producing responses