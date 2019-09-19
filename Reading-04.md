# Data Modelling
 
## What is Data Modelling?

The process of creating a data model for data being stored in a database. A conceptual representation of objects, associations between data objects, and rules. Provides a visual representation of data, naming consistency, semantics, security, quality data, and more.

### 2 Techniques

1. Entity Relationship(ER Model)
1. Unified Modelling Language(UML)

## Types of Data Models

### Conceptual

Defines what a system contains, organises scope, and defines concepts/rules.

* Entities: real world things
* Attributes: characteristics/attributes of entities
* Relationships: dependency/association between entities

### Logical

Defines how it should be implemented, technical rules, and data structure. It adds more info to model elements and acts as a base for the physical model. It is developed independently of a database management system(DBMS) and adds more precision such as datatypes.

### Physical

Defines how it will be implemented with a specific DBMS. Generates schema, columns, constraints, indexes, and other features. Is for a single project or application. 

## Disadvantages

* Small changes require changes to structure of the whole app
* There is no set DBMS language
* Require complex development and management
* Need to know physical data that being stored