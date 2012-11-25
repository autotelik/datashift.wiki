h2. Complex Associations

[[Syntax Summary]]

## Associations

Datashift can load model data, and manage and create relationships with Associated models (tables) from a single file row. Mapping is made between a file’s column and the model’s attributes simply via the column headings.   

It supports a variety of mechanisms for specifying the key field for the lookups required, and to specify multiple associations in a single column, or multiple columns.

The syntax uses a default set of delimiters to define association name, association lookup key, and associations value(s). The delimiters used can however, be set through configuration options. 

### Associations 

Create associations to a base object in a single column.

Each entry represents the association name, and the value to use to find the association instance.

    AssocName:value

e.g Each row represents a User. Example from single 'Department' column, where User belongs_to Department which has a name.

    Department:Maths

Gives
    ```ruby user.department = Department.find_by_name('Maths') ```

### Multiple Associations 

For has_many associations. multiple items can be added to a base object, either via multiple columns or even  in a single column.

Each entry represents the association name, and the value to use to find the association instance.
For single column usage, multiple entries (name/value pairs) should be separated by the **multi_assoc_delim** default '|'

    AssocName:value|AssocName:value2|AssocName:value3

e.g Each row representsa User. Example from single 'Roles' column, where User has_many Roles and each Role has a name.

    Name:tester|Name:manager|Name:auditor  

Gives
    user.roles = [ Role.find_by_name( 'tester'), Role.find_by_name('manager'), Role.find_by_name('auditor') ]

Association Properties, has a column named Size, and another called Colour,
and this combination could be used to lookup multiple associations to add to the main model Jumper

Size:small            # => generates find_by_size( 'small' )
Size:large            # => generates find_by_size( 'large' )
Colour:red,green,blue # => generates find_all_by_colour( ['red','green','blue'] )


=> Find 3 different associations, perform lookup via column called Size
=> Jumper.properties << [ small, medium, large ]

To illustrate we’ll use a main model called Project which can be linked to many Categories, in active record terms, Project has_many Categories.
The Categories table has already been populated and the key column to find a category is called ‘reference’

Combine Multiple Associations - Some loaders or use cases support combing associations.

A good example is the Variant's of a Spree Product, which can be created with multiple OptionTypes

A composite Variant can be created by supplying values for multiple OptionType such as Colour : Red and Size Medium
     #  Examples : 
      #     mime_type:jpeg;print_type:black_white|mime_type:jpeg|mime_type:png, PDF;print_type:colour
      #


