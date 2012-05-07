[spec/fixtures](https://github.com/autotelik/datashift/tree/master/spec/fixtures)Welcome to the datashift wiki

Datashift is an import/export tool for Rails projects, or any Ruby project that utilises ActiveRecord as it's ORM.

It provides extensive support for importing and exporting to .xls and CSV files, not only a single ActiveRecord model, but all it's associated data as well.

Spreadsheets are ubiquitous, many companies provide product data in this format, they are familiar to non technical users and can be a better way to view and manage complex data sets than traditional seed files or YAML. Datashift helps map such data quickly and directly into database schemas and populate ther database. It is most useful when either you have business logic you wish to fire during an upload, or have complex relationships to build between items in different tables. In terms of speed and efficiency it won't compete with traditional sql type database uploads but it will run all the data through any validation or business logic implemented in the active record models, and will perfrom joins automatically, and dynamically which cannot be achived with a simple SQL import.

It provides a variety of ways to express such relationships, and supports an in-column syntaxe, for defining relationships between models, and also specifiy additional data to be added alongside the relationship, all from within a single spreadsheet column/row. This enables it to either find pre existing entries in an associated table, or create the required associations dynamically during the import.

Detailed instructions are [[here|Defining and importing Complex Associations]] and there are many examples in the spec/fixtures area, many with comments in the column headings explaining how to define relationships, which makes visualising the concept simple.

It can be used to export data to .xls or csv files, and also to generate header only template files, without any data.

These can be very useful as the basis for planning the migration of data from another system, or format, or for giving to clients or customers to fill in, ready to be reimported.

See the walkthroughs for an example of taking a suppliers product spreadsheet and preparing an import to the Spree e-commerce system from it.

## [[Spree facilities]]

## [[Import facilities]]

## [[Export facilities]]

## [[Excel facilities]] 
`Many Excel export tools for Ruby simply generate Excel XML to create a file, 
but datashift includes a powerful JExcel class which can be used standalone
 for creating and working with .xls files in JRuby.`

## [[Defining and importing Complex Associations]]

## [[Testing]]

## [[Walkthroughs]]