Importing Complex Associations

## Associations

Datashift can load a model and all it’s associated models from a single row, mapping between a file’s column and the model’s attributes is simply done via the column headings.   It supports a variety of mechanisms for specifying any lookups required, to create relationships between the main model and any associated tables.

To illustrate we’ll use a main model called Project which can be linked to many Categories, in active record terms, Project has_many Categories.

The Categories table has already been populated and the key column to find a category is called ‘reference’

For has_many associations multiple relationships can be speciifed simply via a comma seprated list.

### 1) Embedded column heading format :

The association name separated from the key field to perform the find on.

`<Association>:<lookup key>`

For our example the column headings, and sample rows would be

> Name  ! Categories:reference<BR>
> proj1 ! category_001<BR>
> proj2 ! category_001|category_002|category_003
 
### 2) Embedded row format :

The association name separated from the key field to perform the find on in every row.

`<Association>:<key>`
The column heading contains only the name of the association. This offers the opportunity to specify a different

> Categories<BR>
> reference:category_001,category_002<BR>
> reference:category_003<BR>




