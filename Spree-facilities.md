## Command line Product import

Task provided to clear out the example Products and associated data, from bootstrap or spree_sample:load

    bundle exec thor datashift:spreeboot:cleanup

### datashift:spree:images

    Usage:
      thor datashift:spree:products -i, --input=INPUT

    Options:
      -i, --input=INPUT              # The import file (.xls or .csv)
      -v, [--verbose]                # Verbose logging
      -c, [--config=CONFIG]          # Configuration file containg defaults or over rides in YAML
      -s, [--sku-prefix=SKU_PREFIX]  # Prefix to add to each SKU in import file

    Populate Spree Product/Variant data from .xls (Excel) or CSV file

Example of loading a file, every SKU will be prepended with ABC_

    bundle exec thor datashift:spree:products -i db/datashift/MegamanFozz20111115_load.csv -s ABC_

### datashift:spree:images

Usage:

    thor datashift:spree:images -i, --input=INPUT

    Options:

    -i, --input=INPUT             The import file (.xls or .csv)
    -v, [--verbose]               Verbose logging
    -f, [--process-when-no-assoc]  Process image even if no Product found - force loading
    -s, [--sku=SKU]                Lookup Product based on image name starting with sku
    -p, [--sku-prefix=SKU_PREFIX]  Prefix to add to each SKU in import file
    -d, [--dummy]                  Dummy run, do not actually save Image or Product

Example :

    bundle exec thor  datashift:spree:images -i db/datashift/Megaman/imagebank -s -p ABC_ -d

