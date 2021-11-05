## Guidelines

* Only Domain Models are persisted in a Database
* The Application Layer never receives Domain Models
* The Application Layer receives "Form-Objects" storing Data from Forms (user input) (datatransport from View Layer to Infrastructure Layer -> down)
* The Application Layer receives "DTOs" storing Data from Database (datatransport from Infrastructure Layer to View Layer -> up)

## Presentation Layer

consists basically of three components that interact with each other:

* **Model:** is a Domain Object storing data that will be presented by a view to the user
* **View:** is basically a dynamically generated html-file which presents data stored in a model to a user
* **Controller:** manages user interactions (e.g. key presses, mouse clicks etc.) and executes application logic (calls application services, which call functions that create models)

_Facts:_
* Knows and interacts with the Application Layer through a Facade
* Can read the Domain but not write it
* Can perform simple validation of input data


## Application Layer

consists basically of **Application Services** which are direct **clients of the Domain Model**. <br>
An Application Service **accepts parameters from the User** Interface and **executes** some **command operations**
on a **Repository** (a Repository accesses a database directly via sql-statements and holds this data). <br>
With the command operations on a Repository, new data can be stored, or data can be modified, fetched, or deleted from the database. <br>
If data is fetched, the **data is translated into Domain Objects/DTOs (Data Transfer Objects)**. <br>
The Domain Objects are then used by a View in the Presentation Layer to build a dynamic html-file (by fetching the Attributes stored in the Domain Objects).


_Facts:_
* Defines DTOs
* Defines Interfaces of the Services and for each Interface a class implementing it
* Application Services are invoked by UI Controllers from the Presentation Layer
* Often, a Façade is used behind which the Application Services are hidden
* Knows the Infrastructure Layer and deals with Persistence, Transactions and Security
* Triggers the sending of event-based notifications to other systems or E-Mails through the infrastructure

## Domain Layer

is also called Business Layer
* Defines Models (e.g. Customer, Note, Invoice)
* Defines Repositories (e.g. NoteRepository)
* Contains only domain logic, is completely technology agnostic, does not know anything of the other layers and does not even know that it is being persisted
* Used and manipulated by the Application Layer
* Can be read by the Presentation Layer, however in general this should be avoided through the use of DTOs (Data Transfer Objects)

## Infrastructure Layer

provides technical capabilities for other parts of your application. <br>
The infrastructure components implement interfaces which are exposed and used by the Presentation, Application and Domain Layer.

* Does not know anything about the other layers
* Used by the Application (and maybe the Presentation) Layer
* Provides various services (Persistence, E-Mail, Messaging) to the other layers

