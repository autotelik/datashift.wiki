All examples assume Datshift has been installed and rake/thor commands initialised, and we are in the root directory of
a Rails project

## Example 1

We will now walk through a real example where we had to import a suppliers product list into Spree.

A Spree product has a number of associations, such as Properties, Taxons and Variants. To fully describe a product, we  will need to capture these during the Import. In our case lighting products, which have a number of common properties such as Wattage, etc.

First we generate a template for Spree::Property, so we know what fields Spree expects.

`thor datashift:generate:excel --model Spree::Property --result  db/datashift/templates/property.xls'

