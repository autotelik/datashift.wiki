Templates simply contain simply the models description i.e a set of column headings.

This is a simple and quick way to see what columns and data requirements a model has, and make a good basis
for migrating data from another system. Data can easily be mapped and copied from an external system into the appropriate column in the template. The spreadsheet can then be directly imported into the destination system.

Examples of creating Templates

`bundle exec thor datashift:generate:excel --model Spree::User --result spree_user_template.xls`

`bundle exec thor datashift:generate:excel --model Spree::Product --result spree_product_template.xls`
