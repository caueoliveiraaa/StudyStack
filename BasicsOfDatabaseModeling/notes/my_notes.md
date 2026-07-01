# Basics of Database Modeling - Notes

Here are my notes on the topic of database modeling.

### Identifying Entities

Entities are tables in the database where data is stored. They are very similar to classes in OOP. They fall into four categories: people, which represents data about real people such as vendors, customers, employees, managers, etc; events, which are things that happen, such as sales, deliveries, enrollments, etc; localtions, which are places like cities, addresses, stores, etc; and last but not least, things. They can be any type of object such as clothes, cars or even furniture.

![](../images/01_types_of_info.png)

### Relationships

Relationships between entities tells us how two different tables relate to one another. How many customers are connected to just one sale? How many products can be connected to how many shops?

### Cardinality 

Cardinality refers to the numerical relationship between rows in one table and rows in another table. It basically tells how many instances of an entity relate to how many instances of another one.

### Types Of Relationships

There are four types of relationships. They are: one-to-one, one-to-many, many-to-one, and many-to-many. And they are represented as: 1:1, 1:N, M:1, and M:N. When 'many' is placed on the left, it's represented with 'M', and when placed on the right, it's represented with 'N'.

### Mandatory Relationships

Some entities can have instances independently from others, like a customer entity for example. Customers can exist without any sales or products related to them, however sales can only exist when related to a customer, vendor or a product depending on the business rules being applied.

![](../images/02_relationashipts_entities.png)

### Recursive Relationships

Sometimes an entity refers back to itself. For example, think of a work hierarchy: an eployee has a boss and the bosschef is an employee too. The attribute boss of the entity employees refers back to itself.

### Redundant Relationships

Sometimes a relationship can be redundant between two entities because they relate to each other through another entity. In our case, customers and products refer to each other via sales and therefore a direct representation of that relationship is not necessary.

![](../images/03_redundant_relationships.png)

### Many-to-many Relationships

M:N relationships are not directly possible in a database. What a M:N relationship says is that a number of records from one table belong to a number of records in another. Somewhere you need to save which records these are and the solution is to split the relationship up in two 1:N relationships. That can be done by creating a new entity that is between the related entities. In our example there is a M:N relationship between sales and products. This can be solved by creating a new entity called sales_products. In logical models this is called an associative entity and in physical database terms this is called a link table, intersection table or junction table.

![](../images/04_associative_relationships.png)

In the example there are two many-to-many relationships that need to be solved: 'Products <----> Sales', and 'Products <----> Shops'. For both situations there needs to be created a new entity, but what is that entity? For the Products <----> Sales relationship, every sale includes more products. The relationship shows the content of the sale. In other words, it gives details about the sale. So the entity is called 'Sales details'. You could also name it 'sold products'. The Products <----> Shops relationship shows which products are available in which the shops, also known as 'stock'.

![](../images/05_link_tables.png)

### Attributes

Attributes represent the data we want to save into entities. For example, for customers we might need the name, phone number and address. It's not important what the data will be like and what the specifics are, what is important in this step is what information we really want to save.

![](../images/06_attributes.png)

### ERD Representations

The endtities in the diagram are represented by rectangles and their relationships connecting them is represented by a line. The side that is mandatory for the other to exist takes a vertical dash (pipe) and the side that is not mandatory for the other to exist takes a circle. The 'many' side of the relationship is represented by crowfeet, which are three lines forming a shape that resembles the foot of a crow. 

![](../images/07_erd_relationships.png)

### Primary Keys

Primary keys are the attributes that identify the records in an entity, they are represented in ERDs as PK behind the name of the attribute. They always have to be unique and they can never be empty (null), since they represent the uniqueness of the records in the table and possibly their references to other entities. They are usually represented by an integer column, such as an ID column, but other types of values can be used for that as well depending on the data stored. If a PK comprises more than one attribute it becomes a composite key. Link tables that create connections between entities will usually have the PK references of the entities they are connecting.

### Foreign Keys

Foreign keys are references in an entity from another entity, creating a relationship between them and they are represented with FK in the ERD. They can be part of the primary key of the table that is referencing the other one, in which case they get represented with PF in the ERD. The PF representation is very common in link tables, due to the fact that link tables often times store only one unique reference of an entity to another, and to inform how many times that link occur in many-to-many relationships, an attribute quantity can be used.

![](../images/08_primary_foreign_keys.png)