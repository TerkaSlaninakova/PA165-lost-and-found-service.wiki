## Deadline:
* project done: Mon 26.11.2018 23:59
* evaluation submitted: Fri 30.11.2018 23:59

## [Project Requirements](https://is.muni.cz/auth/el/1433/podzim2018/PA165/seminars.qwarp?prejit=3982061)
- Implement Facade layer interfaces and implementations.
- Everything that should happen in the system must be available through these interfaces (create entities, deleting them etc);
- You must have at least 2 non-trivial business functions on Service Layer (the example project contains several of them). Service layer is not always just a place to delegate to DAO; [Not only CRUD operations, e.g. sth requiring more selects - searching for sth spec., e.g. with some contraint]

**Other points about the Facade and Service layers:**
- All the classes must be wired via dependency injection. Your service objects should obtain an instance of the EntityManager that way;
- All the facade interfaces must not reference entities, but Transfer Objects only;
- All service interfaces must reference only entities, not Data Transfer Objects;
- You can use Dozer framework to map entity instances to transfer objects. The mapping may be done on Facade Layer;
- Facade layer is used to drive transactions; [Not in daos, not in services]

Change layout of your project to Multimodule Maven project (tutorial here http://maven.apache.org/guides/getting-started/index.html) Your project should have 3 separate modules:

- DAO layer
- Service Layer and Facade Layer implementation - [Rigorous testing of the 2 complex service methods]
- API layer - just DTOs and facade interfaces! - [shouldn't have dependencies on any other module]
- Facade layer will use Service layer and Service layer will use DAO layer;
- Make sure that DataAccessException or its subclass is thrown in case of any exception on a the DAO layer;
- Implement simple unit tests for facade layer. Just one simple test per method is enough. This is mainly so that it’s easy to verify the Facade layer works;
- There must be extensive unit tests for the service layer (particularly for your 2 business functions) and all the tests of service layer must use Mock DAO objects;