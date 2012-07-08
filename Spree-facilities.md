DataShift has specific tasks and loaders for handling Spree Products and Images.

It  aims to simplify mapping incoming or suppliers data to Spree Product by handling all associations on Product, and supports an [[embedded syntax|spree embedded syntax]] (delimiters) for creating multiple associations, and associations which can have optional values (on a per product basis) such as Product Properties. Multiple associations can be specified in a single column, using delimiters, or in multiple columns. The quickest way to appreciate all the possibilities is to browse the example Spreadsheets 

## Spree Suppprt

### OptionTypes & Variants

When loaded with the Spree specific tasks, spree specific over rides are supported, such as direct s
support for OptionTypes with values

Any 'Option Types' columns can contain the OptionType to associate with the Product, plus a selection of
appropriate OptionValues to go with that Type. 

For example, in a single column/row we could supply 2 OptionTypes (named, size & colour), with a selection values
(such as small, medium etc)

    'Option Types'
    size:small,medium,large|colour:red,white

If no such OptionType exists, e.g size, then a new one is created with the supplied name.

Next the OptionValues are also parsed, again if no such OptionValue exists, e.g small, then a new one is created with the supplied name.

Lastly a Variant is created on each OptionValue, with price and availaable dates being copied from Master.
Currently a unique SKU is created by adding an index to the master's sku.

TODO - Enable a hash of attributes to be supplied in association columns to enable more control over creation of associated objects.

### Properties

The properties to associate with this product.
Properties are for small snippets of text, shared across many products,
and are for display purposes only.

An optional display value can be supplied to supplement the displayed text.

As for all associations can contain multiple name/value sets in default form :

    Property:display_value|Property:display_value

Example - No values :
    manufacturer|standard

Example - Display  values :
    manufacturer:somebody else plc|standard:ISOBlah21

## Example Spreadsheets
    
A large number of example Spreadsheets with headers and comments, can be found in the spec/fixtures/spree directory -   including .xls and csv versions for simple Products or complex Products with multiple/nested Taxons, Variants, Properties etc 

  Excel versions contain column headings with **Comments ** with full descriptions and instructions on supported syntax for each column. Exactly the same syntax is supported in CSV versions.

###  Command Line Tasks

Task provided to clear out the example Products and associated data, from bootstrap or spree_sample:load

    bundle exec thor datashift:spreeboot:cleanup

### datashift:spree:products

```ruby
Usage:
    thor datashift:spree:products -i, --input=INPUT

    Options:
      -i, --input=INPUT              # The import file (.xls or .csv)
      -v, [--verbose]                # Verbose logging
      -c, [--config=CONFIG]          # Configuration file containg defaults or over rides in YAML
      -s, [--sku-prefix=SKU_PREFIX]  # Prefix to add to each SKU in import file

    Populate Spree Product/Variant data from .xls (Excel) or CSV file
```
Example of loading a file, every SKU will be prepended with ABC_

    bundle exec thor datashift:spree:products -i db/datashift/MegamanFozz20111115_load.csv -s ABC_

*NOTE* : To use .xls files requires JRuby, but CSV works with any Ruby, so if JRuby usage not for you, simply export your .xls to CSV format and use your favourite Ruby.

Use ',' as Field delimter and " as Text delimiter

### datashift:spree:images
```ruby
Usage:
  thor datashift:spree:images -i, --input=INPUT

Options:
  -i, --input=INPUT                              # The import file (.xls or .csv)
  -f, [--process-when-no-assoc]                  # Process image even if no Product found - force loading
  -s, [--sku=SKU]                                # Lookup Product based on image name starting with sku
  -p, [--sku-prefix=SKU_PREFIX]                  # Prefix to add to each SKU in import file
  -d, [--dummy]                                  # Dummy run, do not actually save Image or Product
  -v, [--verbose]                                # Verbose logging
  -c, [--config=CONFIG]                          # Configuration file for Image Loader in YAML
      [--split-file-name-on=SPLIT_FILE_NAME_ON]  # delimiter to progressivley split filename for Prod lookup
                                                 # Default: _
      [--case-sensitive]                         # Use case sensitive where clause to find Product
      [--use-like]                               # Use LIKE 'string%' instead of = 'string' in where clauses
```

Example :

    bundle exec thor  datashift:spree:images -i db/datashift/Megaman/imagebank -s -p ABC_ -d


### datashift:spree:attach_images

```ruby

Usage:
  thor datashift:spree:attach_images -i, --input=INPUT

Options:
  -i, --input=INPUT  # The 2 column import file (.xls or .csv)

Populate Products with images from Excel/CSV
Provide column SKU or Name
Provide column 'attachment' containing full path to image
```