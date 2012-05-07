## Complex Associations

Summary :
Mutliple associtions in a single column, seperated by '|'  ... supported Syntax :
    FindFieldName:value | FindFieldName:value | etc

Example : Column defined on User, lookup via User.find_by_title  or find_by_address => 
    title:Jeff|address:32 Happy Lane|title:Colin

## Associations

Datashift can load a model and all it’s associated models from a single row, mapping between a file’s column and the model’s attributes is simply done via the column headings.   

It can manage and create relationships between the main model and any associated tables.

It supports a variety of mechanisms for specifying the key field for the lookups required, and to specify multiple associations in a single column, or multiple columns.

The syntax uses a set of delimiters to define association name, association lookup key, and associations value(s).

The delimiters used can be set through configuration options. 

To illustrate we’ll use a main model called Project which can be linked to many Categories, in active record terms, Project has_many Categories.

The Categories table has already been populated and the key column to find a category is called ‘reference’

For has_many associations multiple relationships can be specified simply via a | separated list.

### 1) Embedded column heading format :

The association name separated from the key field to perform the find on.

`<Association>:<lookup key>`

For our example the column headings, and sample rows would be

> Name  , Categories:reference<BR>
> proj1 , category_001<BR>
> proj2 , category_001|category_002|category_003

Things to note are '|' is used to separate lookup values so proj2 will be created with 3 Categories
proj1 with  a single Category.

The same data set can also be defined using multiple columns

> Name  , Categories:reference, Categories:reference, Categories:reference<BR>
> proj1 , category_001<BR>
> proj2 , category_001,          category_002,         category_003

### 2) Embedded row format :
The column heading simply contains only the name of the association.

Each row contains the association's lookup key field, and a '|' separated list of values to perform the find on.

`<lookup key>:<lookup value(s)>`

> Categories<BR>
> reference:category_001|category_002<BR>
> reference:category_003<BR>

This offers the opportunity to specify different lookup key fields if required, for example on a Product, may wish to lookup some by name, others by SKU ...

> Products<BR>
> sku:abc001<BR>
> name:efg<BR>
> sku:xyz099<BR>
