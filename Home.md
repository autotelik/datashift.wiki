Welcome to the datashift wiki

Datashift is an import/export tool for Rails projects, or any Ruby project that utilises ActiveRecord as it's ORM.

It started life as a simple Product loader for Spree, from Excel, when it become clear that the concept could easily be generalised to cover any ActiveRecord model.

It now provides extensive support for importing and exporting to .xls files, not only a single ActiveRecord model, but all it's associated models as well.

Spreadsheets are ubiquitous, many companies provide product data in this format, they are familiar to non technical users and can be a better way to view and manage complex data sets than traditional seed files or YAML.

Datashift is most useful when you have business logic you wish to fire during an upload, or wish to create relationships between items in different tables. In terms of speed and efficiency it won't compete with traditional sql type database uploads but it will run each row through the validations and business logic implemented in your active record models.

It provides as variety of syntaxes, for defining the relationships between a model and others, all within the single spreadsheet. This enables it to either find pre existing entries in an associated table, or create the required associations dynamically during the import.

There are many examples in the spec/fixtures area, many with comments in the column headings explaining how to define relationships, which makes visualising the concept simple.

It can be used to export data to .xls or csv files, and also to generate header only template files, without any data.

These can be very useful as the basis for planning the migration of data from another system, or format, or for giving to clients or customers to fill in, ready to be reimported.

See the walkthroughs for an example of taking a suppliers product spreadsheet and preparing an import to the Spree e-commerce system from it.

**Stand Alone Excel Wrapper**

Many Excel export tools for Ruby simply generate Excel XML to create a file, but datashift includes a powerful JExcel class which can be used standalone for creating and working with .xls files in JRuby. It provides a high level wrapper around Apache POI, which means it can do much more than simply export rows of data. 
It can work with multiple sheets, can transform data back and forth in correct format, for example mapping active record sql_types to HSSFCell::CELL_TYPEs, work with comments, resize and so on.

## [[Spree facilities]]

## [[Import facilities]]

## [[Defining and importing Complex Associations]]

## [[Export facilities]]

## [[Walkthroughs]]