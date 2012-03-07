All examples assume Datshift has been installed and rake/thor commands initialised, and we are in the root directory of
a Rails project

## Example - Spree Import from Suppliers data sheets

We will now walk through a real example where we import a suppliers product list into Spree.

A Spree product has a number of associations, such as Properties, Taxons and Variants. To fully describe a product, we  will need to capture these during the Import. In our case lighting products, which have a number of common properties such as Wattage, etc.

First I generate a template for Spree::Property, so I know what fields Spree expects, I'm gonna store my templates and seed import spreadsheets under db/datashift but the location not important.

`thor datashift:generate:excel --model Spree::Property --result  db/datashift/templates/property.xls`

If we open up the result in Excel/Open Office we can see that a Spree property contains these fields

`id	name	presentation	created_at	updated_at`

For the import we wont need to specify id, created_at or updated_at so we can delete those columns.



