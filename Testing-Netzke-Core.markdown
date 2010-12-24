Netzke Core is bundled with automated Cucumber and RSpec tests. Before you can run them, you must link your Ext JS library to `test/rails_app/public`, e.g. (from the gems's root):

    ln -s ~/code/sencha/ext-3.3.0 test/rails_app/public/extjs

For cucumber tests, run:

    cucumber features

For RSpec tests:

    rspec spec
