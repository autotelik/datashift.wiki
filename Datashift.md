Datashift is an import/export tool for Rails projects, or any Ruby project that utilises ActiveRecord as it's ORM.

It started life as a simple Product loader for Spree, from Excel, when it become clear that the concept could easily be generalised to cover any ActiveRecord model.

Spreadsheets are ubiquitous, many companies provide product data in this format, they are familiar to non technical users and can be a better way to view and manage complex data sets than traditional seed files or YAML.

Datashift is most useful when you have business logic you wish to fire during an upload, or wish to create relationships between items in different tables. In terms of speed and efficiency it won't compete with traditional sql type database uploads but it will run each row through the validations and business logic implemented in your active record models.

It also provides facilities to export data to .xls ore csv files, and also to generate only template files, without any data, which can be given to clients or customers to fill in, ready to be reimported.

## Associations

Datashift can load a model and all it’s associated models from a single row, mapping between a file’s column and the model’s attributes is simply done via the column headings.   It supports a variety of mechanisms for specifying any lookups required, to create relationships between the main model and any associated tables.

To illustrate we’ll use a main model called Project which can be linked to many Categories, in active record terms, Project has_many Categories.

The Categories table has already been populated and the key column to find a category is called ‘reference’

For has_many associations multiple relationships can be speciifed simply via a comma seprated list.

### 1) Embedded column heading format :

The association name separated from the key field to perform the find on.

`<Association>:<lookup key>`

For our example the column heading, and sample rows would be

> Name  |Categories:reference<BR>
> proj1 |category_001<BR>
> proj2 | category_001, category_002
 
### 2) Embedded row format :

The association name separated from the key field to perform the find on in every row.

`<Association>:<key>`
The column heading contains only the name of the association. This offers the opportunity to specify a different

> Categories<BR>
> reference:category_001,category_002<BR>
> reference:category_003<BR>




