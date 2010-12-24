### Requirements:

* Ruby >= 1.9.2 *(1.8.7 may work, too)*
* Rails >= 3.0.0
* Ext >= 3.3.0

### Installation

For the latest ("edge") stuff, instruct the bundler to get the gem straight from github:

```ruby
gem 'netzke-core', :git => "git://github.com/skozlov/netzke-core.git"
```

Netzke assumes that your Ext JS library is located in `public/extjs`. It can be a symbolic link, e.g.:

    ln -s ~/code/sencha/ext-3.3.0 public/extjs

Sencha Touch files are assumed to be in public/sencha-touch:

    ln -s ~/code/sencha/sencha-touch-1.0.1 public/sencha-touch

*As the result, make sure that the location of the license.txt file is exactly `public/extjs/license.txt` or `public/sencha-touch/license.txt` respectively.*
