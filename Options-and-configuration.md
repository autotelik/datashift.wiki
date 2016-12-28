# Configuration

Inspiration : https://robots.thoughtbot.com/mygem-configure-block | http://brandonhilkert.com/blog/ruby-gem-configuration-patterns/

See lib/datashift/configuration.rb
## Loaders

### Configuring the Loader

When running perform load, default is to ignore any columns that cannot be mapped  (via headers)

To raise an error set strict => true

You can set default values or automate over-riding specific fields via YAML config

Generally loader tasks will take a `--config` parameter, with associated YAML file

The YAML Format to use is as follows

```ruby
# ActiveRecordModel
#   :datashift_defaults
#       key: value
#
Spree::Product: 
  datashift_defaults: 
   available_on: Time.now.to_s(:db)
   cost_price: 1.0 
   meta_description: 'super duper meta desc.'
   meta_keywords: 'techno dubstep d&b'

```


