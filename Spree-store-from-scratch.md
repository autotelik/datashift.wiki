Walkthrough of setting up a brand new Spree Store

This will demonstrate how to generate templates which can then be populated with data and bulk uploaded to Spree

alias t = 'bundle exec thor'

Create your Zones:
    ```ruby t  datashift:generate:excel -a -m Spree::Zone -r db/datashift/templates/zones.xls'''

Add UK Counties : C
ShippingCategory
 t  datashift:generate:excel -a -m Spree::ShippingCategory -r db/datashift/templates/shipping_cat.xls 

Shipping Categories accept Shipping Methods :
 t  datashift:generate:excel -a -m Spree::ShippingMethod -r db/datashift/templates/shipping_method.xls



