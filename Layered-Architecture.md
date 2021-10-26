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

consists basically of Application Services which are direct clients of the Domain Model. 
They are invoked by UI Controllers from the Presentation Layer. 
Often, a Façade is used behind which the Application Services are hidden. 

An Application Service accepts parameters from the User Interface, uses a Repository (accesses a database directly via sql-statements and holds this data) to execute some command operations on the Repository.
With the command operations on a Repository, new data can be stored, or data can be modified, fetched or deleted from the database

_Facts:_
* Knows the Infrastructure Layer and deals with Persistence, Transactions and Security
* Triggers the sending of event-based notifications to other systems or E-Mails through the infrastructure
