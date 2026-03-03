## Clean Code

### SOLID-Principles

#### Single Responsibility Principle

To ensure better readability and maintainability, our code consists of modular files with clear single responsibilities. This ensures each file performs one distinct task. For example, in the backend, we separate concerns into Controllers, Services, and other categories.

#### Open/Closed Principle

The Open/Closed Principle states that a system should be open for extensions without changing the existing implementation. In our project, a perfect example of this is the Search Providers we use for the search functionality of each respective media type (backend/src/main/java/app/mediatracker/feature/search/provider/). If you were to add a new media type, you would simply add a new provider class without modifying the existing ones.

The same applies to our API Clients (/feature/search/client/), which encapsulate the logic for each specific API. These would be extended by adding a new client class if you wanted to add support for a new external service. Additionally, we use Enums like LibraryEntryStatus (/feature/library/model/), which allow us to add new statuses with minimal changes to the rest of the codebase.

#### Liskov Substitution Principle

This principle applies to our project, especially in areas where we utilize interfaces and inheritance. For example, our SearchProviders (such as BookSearchProvider) all implement a common SearchProvider interface. This ensures that any code interacting with this interface can work with any provider class without needing to know its concrete type. Another example is our Repository Interfaces, like UserRepository and LibraryRepository, which extend base interfaces like MongoRepository while remaining interchangeable within the data layer.

#### Interface Segregation Principle

We keep our interfaces focused and specific through the way we structure our services and repositories. Each repository interface (e.g., UserRepository, LibraryRepository) extends only the Spring Data interfaces it actually needs, such as MongoRepository. This prevents classes from being forced to implement unused methods.

Similarly, through service interfaces like AuthService and LibraryService, we only implement methods relevant to their respective domains. This ensures that classes only depend on the methods they actually use. Furthermore, because each Search Provider implements an interface specific to its functionality, they only need to contain the search logic relevant to their particular media type.

#### Dependency Inversion Principle

Our services and controllers depend on abstractions (interfaces like UserRepository or LibraryService) rather than concrete implementations. The Spring Dependency Injection framework manages the concrete classes at runtime, decoupling the high-level logic from the low-level implementation. Additionally, the code that utilizes search providers depends on the SearchProvider interface rather than specific implementations. This allows us to swap or extend providers without needing to modify the dependent code.

## Code Documentation Principles

Our documentation within the code is implemented using Javadoc and is written in English. The functionality of every method is described, including its parameters and return values. This approach allowed for quick orientation for all team members and enabled automated technical documentation. We further utilized clear and descriptive variable names, which enhances the readability of the code and ensures that it remains intuitive.