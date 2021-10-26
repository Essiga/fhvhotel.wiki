## Model View Controller (MVC)

MVC is a design pattern used to decouple user-interface (view), data (model), and application logic (controller). This pattern helps to achieve separation of concerns.

<img align="right" height=300 src="https://raw.githubusercontent.com/wiki/Essiga/fhvhotel/Hexagonal%20Architecture/Pasted%20image%20211026104814.png">

-   The layers are stacked and request direction is from the upper layers to the lower layers.
-   Generally, in a complex (web) application we have at least four layers: _Presentation, Application, Domain, Infrastructure_.

[[/Hexagonal Architecture/Pasted image 20211026104943.png]]

This approach allows replacement of entire layers as long as the interface is maintained.

-   The isolated Core Domain resides in the _Domain Layer_ in the architecture.
-   Above it are the User Interface (_Presentation Layer_), and _Application Layer_ (_Control_).
-   Below is the _Infrastructure Layer_ (e.g. _Persistence_, _Messaging_, _E-Mail_,…).
-   There is **never a direct reference from lower to higher**.
-   Presentation contains only code that addresses user view and request concerns. It **must not contain domain logic**.

[[/Hexagonal Architecture/Pasted image 20211026105300.png]]

The Model-View-Controller (MVC) architectural pattern **separates presentation and interaction from data**. It divides an interactive application into three components that interact with each other:

1.  The _Model_ component manages the system data and associated operations on that data.
2.  The _View_ component defines and manages how the data of the model is presented to the user.
3.  The _Controller_ component manages user interaction (e.g., key presses, mouse clicks, etc.). It acts as an intermediary between the model and the view and passes these interactions to the View and the Model.

[[/Hexagonal Architecture/Pasted image 20211026125807.png]]

-   MVC has fundamentally two principal separations: **separating the presentation from the model** and **separating the controller from the view.**. Of these the **separation of presentation from model is one of the most fundamental principles of good software design**.

## Presentation Layer

-   Contains control for a frame but no domain logic.
-   Knows and interacts with the _Application Layer_ through a Facade.
-   Does not know nor interact with the _Infrastructure Layer_.
-   Can read the Domain but not write it.
-   Can perform simple validation of input data.

An important question is how to render domain objects to the UI. Generally, the UI displays data much richer than a single _Aggregate_ and the user action results in commands applied to multiple Aggregates. The solution is to use _Data Transfer Objects_ (DTOs).

[[/Hexagonal Architecture/Pasted image 20211026130915.png]]

A DTO does not contain any logic or behaviour, it is pruely data. It has no dependencies to any Domain Objects / Classes to make the Domain Model independent from the UI. The DTO is accessed in HTML templates when doing server-side rendering with Spring MVC.

[[/Hexagonal Architecture/Pasted image 20211026131126.png]]

-   A DTO should be immutable once constructed, therefore avoid setters.
-   Do not produce representations that are one-to-one mappings of domain model states with links to deeper states.
-   Tune the DTOs to the User Story to support in the UI.
-   To translate data between the domain object and the DTO an Assembler is used.
-   Implement the Assembler using the [Builder Pattern](https://javadevcentral.com/effective-java-builder-pattern).


```Java

public class CustomerListEntryDTO {
    private CustomerId id;
    private String name;
    private LocalDate lastInvoiceDate;
    ...
}

@Service
public class CustomerListingService {

    @Transactional(readOnly = true)
    public List<CustomerListEntryDTO> getCustomerList() {
        List<Customer> customers = customerRepository.findAll();
        List<CustomerListEntryDTO> dtos = new ArrayList<CustomerListEntryDTO>();
        for (Customer customer : customers) {
            Date lastInvoiceDate = invoiceService.findLastInvoiceDate(customer.getId()); 
            CustomerListEntryDTO dto = CustomerListEntryDTO.builder()
              .setId(customer.getId())
              .setName(customer.getName())
              .setLastInvoiceDate(lastInvoiceDate)
              .build();
            dtos.add(dto);
        }
        return dto;
    }
}
```

## Application Layer

In general, the Application Layer knows the high-level flow. It is therefore the primary means of executing User Stories on the Domain Model. It does that by accepting parameters from the User Interface, using a _Repository_ to obtain an _Aggregate_ instance and then executing some _Command_ operation on it.

-   Implemented as _Application Services_ and exposed to the _Presentation Layer_ as a _Facade_ but must not interact with the Presentation Layer.
-   Is a client of the _Domain Layer_ and knows which Domain Objects are required for which use case but does not contain domain logic.
-   Knows the _Infrastructure Layer_ and deals with persistence, transactions and security.
-   Triggers the sending of event-based notifications to other systems or E-Mails through the infrastructure.

_Defines the jobs the software is supposed to do and directs the expressive domain objects to work out problems. The tasks this layer is responsible for are meaningful to the business or necessary for interaction with the application layers of other systems. This layer is kept thin. It does not contain business rules or knowledge, but only coordinates tasks and delegates work to collaborations of domain objects in the next layer down. It does not have state reflecting the business situation, but it can have state that reflects the progress of a task for the user or the program._

The Application Layer is implemented through _Application Services_. Application Services are the direct clients of the Domain Model. They are invoked by UI controllers or web request handlers (HTML, REST,…) from the Presentation Layer. They can be understood as a _Facade_ to the Domain Layer.

**Keep Application Services thin, using them only to coordinate tasks on the model.**

A common function of an Application Service is to accept parameters from the User Interface, use a _Repository_ to obtain an Aggregate instance, and then execute some _Command_ operation on it:

``` Java
@Component
class BacklogItemServiceImpl implements BacklogItemService {
    @Transactional
    public void commitBacklogItemToSprint(
            String aTenantId, String aBacklogItemId, String aSprintId) {
        TenantId tenantId = new TenantId(aTenantId);

        BacklogItem backlogItem = backlogItemRepository.backlogItemOfId(
            tenantId, new BacklogItemId(aBacklogItemId));

        Sprint sprint = sprintRepository.sprintOfId(
            tenantId, new SprintId(aSprintId));

        backlogItem.commitTo(sprint);
    }
}
```

Transaction management is also done on the application layer:

``` Java
public class TenantIdentityServiceImpl implements TenantIdentityService {
    @Transactional
    public void activateTenant(TenantId aTenantId) {
        this.nonNullTenant(aTenantId).activate();
    }
    @Transactional
    public void deactivateTenant(TenantId aTenantId) {
        this.nonNullTenant(aTenantId).deactivate();
    }
    ...
    @Transactional(readOnly=true)
    public Tenant tenant(TenantId aTenantId) {
        Tenant tenant =
            this
                .tenantRepository()
                .tenantOfId(aTenantId);
        return tenant;
    }
    private Tenant nonNullTenant(TenantId aTenantId) {
        Tenant tenant = this.tenant(aTenantId);
        if (tenant == null) {
            throw new IllegalArgumentException("Tenant does not exist.");
        }
        return tenant;
    }
}
```

The UI controller is accessing the Application Layer, which can be seen as a Facade to the Domain Layer. **A Facade provides a unified interface to a set of interfaces in a subsystem. It defines a higher-level interface that makes the subsystem easier to use.**

[[/Hexagonal Architecture/Pasted image 20211026133842.png]]

In our case the Application Layer Facade hides details of the Domain Layer and Application Service instantiation behind a common public interface, exposing access to the Application Service interfaces.

If the Facade is stateless (no need to keep Application Service instance), it can be implemented as a class with public static methods only. However, if the Facade has to be stateful, then it can be implemented as a _Singleton_.

```Java
// statless variant as static only
@Component
public class SomeApplicationService {
    @Autowired
    private ProductService productService;

    public TenantIdentityService tenantIdentity() {
        return tenantIdent;
    }
}

// stateful variant as Singleton
public class SomeApplicationService {
    private ProductService productService;
    
    ... // singleton implementation goes here
    
    public TenantIdentityService tenantIdentity() {
        return tenantIdent;
    }
}
```

(A singleton is a class that always return the same instance of an object)

## Infrastructure

-   Does not know anything about the other layers.
-   Is used by the _Application_ (and maybe the _Presentation_) Layer.
-   Is therefore only providing various services (Persistence, E-Mail, Messaging) to the other layers.

Infrastructure provides technical capabilities for other parts of your application. It is good advice to use _DI_ when connecting infrastructure to the other components through interfaces. The infrastructure components implement interfaces which are exposed and used by the Presentation, Application and Domain Layer.

[[/Hexagonal Architecture/Pasted image 20211026134600.png]]

A Repository implemented in Infrastructure for an interface defined in Domain.

```Java
package com.saasovation.agilepm.infrastructure.persistence;

import com.saasovation.agilepm.domain.model.product.*;

public class HibernateBacklogItemRepository implements BacklogItemRepository {
    ...
    @Override
    @SuppressWarnings("unchecked")
    public Collection<BacklogItem> allBacklogItemsComittedTo(Tenant aTenant, SprintId aSprintId) {
        TypedQuery<BacklogItem> query = this.em.createQuery(
            "from -BacklogItem as _obj_ "
            + "where _obj_.tenant = ? and _obj_.sprintId = ?", BacklogItem.class);
            
        query.setParameter(0, aTenant);
        query.setParameter(1, aSprintId);
        
        return query.getResultList();
    }
    ...
}
```

When using an ORM, we need to inject an `EntityManager` with the `@PersistenceContext` annotation to interact with the underlying Hibernate framework.

```Java
public class HibernateMovieFinder implements MovieFinder {

    @PersistenceContext
    private EntityManager em;

    // ...
}
```

When mapping objects (Entities) to the DB, Hibernate (Spring / JPA) provides _Annotations_. However, in this course we explicitly forbid the use of annotations in Entities of the Domain Model and allow only mapping through Hibernates XML configuration.

There will be more details on _Repositories_ in the subsequent chapters on _Tactial Design_ in DDD.

## Domain

-   Contains only domain logic, is completely technology agnostic, does not know anything of the other layers and does not even know that it is being persisted.
-   Does not know about User Story control flows.
-   Is used and manipulated by the _Application Layer_.
-   Can be read by _Presentation_, however in general this should be avoided through the use of DTOs.

>The Domain Model has to contain the business logic. It is a common mistake to put too much business logic into the Application Layer. Think clearly whether some given functionality belongs in the Domain Model rather than in the Application Layer.

## Hexagonal Architecture

When designed properly, the hexagon inside (the application and domain model) will not leak to the outside parts. This promotes a clean application boundary insides in which User Stories are implemented. **It allows to design and develop the whole application and domain model before clients and storage mechanisms exist.**


## Separate Interfaces

[[/Hexagonal Architecture/Pasted image 20211026112306.png]]

-   Breaks dependency between two parts of the system: **an implementation has a dependency to its interface but not vice versa.**
-   The implementation package has a dependency to the interface package.
-   Other packages can depend on the interface package without depending on the implementation package.
-   The assembling and matching of implementations to interfaces is done through _Dependency Injection_.

## Dependency Inversion

Dependency Inversion is a process whereby objects define their dependencies (that is, the other objects they work with). It is implemented through _Dependency Injection_ (DI) managed by an _Inversion of Control_ (IoC) container (Spring).

[[/Hexagonal Architecture/Pasted image 20211026112826.png]]

A component that provides low-level services (e.g. in the Infrastructure Layer) should depend on interfaces defined by high-level components (such as User Interface, Application, Domain Layers)

### Dependency Injection

Dependency Injection has a number of benefits:

-   **Code is cleaner** with the DI principle, and decoupling is more effective when objects are provided with their dependencies.
-   The object (Bean) does **not look up** its dependencies and does not know the location or class of the dependencies.
-   **Decoupling** the definition from implementation.
-   Making it easier to **switch between different implementations**.
-   Greater **modularity** of a program.
-   Greater ease in **testing** a program by isolating a component or _mocking_ its dependencies and allowing components to communicate through contracts.

#### What is a Dependency?

Another Class your class needs to function.
[[/Hexagonal Architecture/Pasted image 20211026113439.png]]

If you have a Model class that fetches data from a Database Object, we can say that your Model class has a dependency of that Database Object.

#### Injecting Dependencies

The Dependency is pushed into the class from the outside.
This means you shouldn't instantiate dependencies inside the class using the `new` operator. Instead take it as a constructor parameter or as a setter. This is the basic concept of dependency injection.

In addition your code should depend on Interfaces not on the classes themselves. That way we can substitute different dependencies als long as they all satisfy the required interface.
Source: https://www.youtube.com/watch?v=IKD2-MAkXyQ
https://www.youtube.com/watch?v=EPv9-cHEmQw

#### Why?

It decouples your classes construction from the construction of it's dependencies.
This is important because of the Dependency Inversion Principl (Code should depend upon abstractions). By depending on abstractions we are decoupeling our implementations from each other.

#### How?
##### Field Based DI with Annotations

``` Java
public class ExampleBean {

    @Autowired
    private AnotherBean beanOne;

    @Autowired
    private YetAnotherBean beanTwo;

    @Value("1")
    private int i;

    private ExampleBean() {
    }
}
```

