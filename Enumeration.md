# Enumerations
Enumeration is a special data type describing some limited collection of items that is static or pseudo-static (changing very rare)

Enumerations differ from entities by following reasons
* They have static (or pseudo-static) list of values
* They don't have many different values (usually from 2-3 to 10-15 different values)
* Their values can be hardcoded and used in algorithms (i.e. write code like `client.gender = Gender.Male`), while using entity record references (i.e. code like `client_id = 2`) is a bad idea

Good examples of enumerations are
* Gender (male \ female)
* Monthes of the year (Jab,Feb,March etc.)
* Programming languages (Java, C, PHP etc.)

There are 2 types of enumerations from the storage point of view  
* Enumerations that are not stored in a separate table
  In this case
* Enumerations that are stored in a special tables, that are referenced 