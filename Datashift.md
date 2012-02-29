Datashift started life as a simple Product loader for Spree, from Excel, when it become clear that the concept could easily be generalised to cover any ActiveRecord model.

Spreadsheets are ubiquitous, are familiar to non technical users and can be a better way to view and manage complex data sets than traditional seed files or YAML.

Datashift can load a model and all it’s associated models from a single row, mapping between a file’s column and the model’s attributes is simply done via the column headings.   It supports a variety of mechanisms for specifying any lookups required, to create relationships between the main model and any associated tables.

To illustrate we’ll use a main model called Project which can be linked to many Categories, in active record terms, Project has_many Categories.

The Categories table has already been populated and the key column to find a category is called ‘reference’

1) Embedded column heading format :

The association name separated from the key field to perform the find on.

<Association>:<lookup key>

For our example the column heading would be

Categories:reference
 

1) Embedded column heading format :

The association name separated from the key field to perform the find on.

<Association>:<key>

For our example the column heading, and a sample row would be

Categories:reference
category_001

1)	Embedded row format :

The association name separated from the key field to perform the find on.

<Association>:<key>

The column heading contains only the name of the association. This offers the opportunity to specify a different

Categories
reference:category_001,category_002
reference:category_003



