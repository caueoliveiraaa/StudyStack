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

### Attribute's Data Type

All the attributes have their data types. These datatypes can vary a lot depending on the database, some of them even allow us to create our own data types if the native ones don't meet our needs. That main types we find in most relational databases are CHAR(length), VARCHAR(length), TEXT, FLOAT, DOUBLE and INT. CHAR(length) lets us store text values up to the length we have configured, but it always stores values with a fixed amount of positions. If we set CHAR(10) and add the value 'abc', it will store the value plus seven more spaces. VARCHAR(length) on the other hand only takes up as much space as necessary, if it has been defined as VARCHAR(10) and we add 'abc' into it, it will only take up three spaces and not 10 as would be the case with CHAR(10). TEXT can be used for larger texts without that many restrictions, even storing gigabytes of data. INT is the type responsable for storing whole integers numbers, both negative and positive. It has many variations depending on the database, such as SMALLINT and BIGINT and the difference is that it can store bigger numbers or smaller numbers, both negative and positive, depending on the database and on the type of integer itself. BIGINT for example, will take up more space than other types of INT, even if the number added into it is small. FLOAT, DOUBLE, DECIMAL, NUMERIC and similar types also store numbers but with floating points, such as 10.00 or 85.45. They can vary in precision depending on the variation and on the database too, so it's always worth understanding the specific numeric type for the business rules being implemented. We also have less common types, such as BLOB with is used to store binary data, such as files, and INET which can be used for IP addresses.

![](../images/09_data_types.png)

### Normalization, the First Form

The first step of normalization tells us that a table should not have repeating groups of columns in an entity. For example, the entities shop and stock are connected, right? If we were to add three columns to stock, such as 'shop1', 'shop2', and 'shop3', that would limit us to only being able to link three shops to the stock. We would need to add a fourth shop column or start a new stock to add more shops, which does not respect the first form of normalization. In this case we should add a FK to stock that links it to shop in a one-to-many relationship, respecting the first form of normalization that forbids the creating of repeating columns, lists, arrays so that columns are unique and do not create unecessary confusing between entities.

### Normalization, the Second Form

The second form of normalization states that all of the attributes of an entity should be fully dependent on the totality of its primary key. In the example of sales and sale_details, if we were to leave the date in sale_details that would not respect the second form because if I wanted to look up the date it would be tangled with the details of the sale and would not be dependent on the whole primary key of its entity. Furthermore, considering that sale_details is linked to sales but also product via id, if one product had many links to sale_details for one single product in its relationship, the same date would be stored there many times over, and the date of the sale does not belong to the product, only to the sale itself, so we would want to avoid leaving the date into sale_details and have it only into sales. This type of attribute that should depend on the whole PK of the entity should not be left in junction tables.

### Normalization, the Third Form

The third form of normalization states that all attributes need to be directly dependent on the primary key, and not on other attributes. This seems to be what the second form of normalization states, but in the second form it's actually stated the opposite. The second form points out attributes through the PK, the third form states that every attribute needs to be dependent on the PK and on nothing else. To sum it up, the second form makes sure that no normal column depends on only half of a composite key and on the third form it makes sure that no normal column depends on another normal column. "The key (1NF), the whole key (2NF) and nothing but the key (3NF).

![](../images/10_normalization.png)