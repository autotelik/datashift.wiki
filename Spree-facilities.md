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