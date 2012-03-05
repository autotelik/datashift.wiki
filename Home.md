Welcome to the datashift wiki!

Datashift is an import/export tool for Rails projects, or any Ruby project that utilises ActiveRecord as it's ORM.

It started life as a simple Product loader for Spree, from Excel, when it become clear that the concept could easily be generalised to cover any ActiveRecord model.

Spreadsheets are ubiquitous, many companies provide product data in this format, they are familiar to non technical users and can be a better way to view and manage complex data sets than traditional seed files or YAML.

Datashift is most useful when you have business logic you wish to fire during an upload, or wish to create relationships between items in different tables. In terms of speed and efficiency it won't compete with traditional sql type database uploads but it will run each row through the validations and business logic implemented in your active record models.

It also provides facilities to export data to .xls or csv files, and also to generate header only template files, without any data.

This are useful as the basis for mapping and migrating data from another system, or for giving to clients or customers to fill in, ready to be reimported.

## [[Import facilities]]

## [[Defining and importing Complex Associations]]

## [[Export facilities]]