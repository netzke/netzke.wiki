This page describes API for defining and extending Netzke components. It's especially useful for developers that build their own Netzke components.

## JavaScript class of a component

Each component operates on both client and server side. At the server side it's represented by a Ruby class, at the client side it's represented by a corresponding JavaScript class (extending one of the Ext JS classes, or, in case of extending an existing _Netzke_ component, that component's JavaScript class). This section describes what it takes to specify the client side of a component.

Below is the list of DSL methods used for defining the JavaScript class of a component. For details on each method refer to the corresponding [API](http://api.netzke.org/core/Netzke/Javascript/ClassMethods.html).

* `js_base_class` - base JS class for the component
* `js_properties`, `js_property` - default class properties
* `js_method` - class methods
* `js_mixin` - external class methods and properties (from a .js file)
* `js_include` - external dependencies

### Defining actions

Use the `action` class method to specify actions that get mapped to clickable elements such as menu items or buttons (more on actions in the [Ext JS docs](http://dev.sencha.com/deploy/dev/docs/?class=Ext.Action)). For example:

```ruby
action :open_window, :text => "Show window", :icon => :window, :disabled => true, :handler => :some_method
```

In this case, the passed config will be merged with the corresponding action configuration from the superclass.

If you want an action to be configured on the instance level, pass it a block:

```ruby
action :do_stuff do
  {:disabled => config[:with_my_action_disabled]}
end
```

If you want to override an existing action and need access to its superclass's definition, override the "[action_name]_action" method:

```ruby
def do_stuff_action
  super.merge(:text => super[:text] + " extra")
end
```

## Client-server communication

### Defining an endpoint

For a component to establish communication between its client and server part, an endpoint must be defined:

```ruby
endpoint :do_something do |params|
  # ...
end
```

### Calling an endpoint

By defining the endpoint on the server, the client side automatically gets a method that is used to call the server, in this case `doSomething` (<i>note conversion from underscore to camelcase</i>). It can be called like this:

```ruby
this.doSomething(argsObject, callbackFunction, scope);
```

* `argsObject` is what the server side will receive as the params argument (as hash)
* `callbackFunction`, when provided, will be called after the server successfully processes the request
* `scope` is the scope in which `callbackFunction` will be called

The callback function may receive an argument which will be set to the value that the server passes to the special `set_result` key in the resulting hash:

```ruby
endpoint :do_something do |params|
  # ...
  {:set_result => 42}
end
```

This way, when we do:

```ruby
this.doSomething({}, function(res){ alert(res); });
```

the alert dialog will display "42".

### Overriding an endpoint

If you wish to override an endpoint defined in the superclass, override the "{endpoint name}_endpoint" method:

```ruby
def do_something_endpoint(params)
  super.merge(...)
end
```

## Composition

A component can aggregate other components, thus becoming a "composite".

### Defining child components

Use the `component` class method (aliased `add_component`) to declare a child component. In the simplest form it accepts the name of the component and a configuration hash:

```ruby
component :clerks_grid, :class_name => "Basepack::GridPanel", :model => "Grid"
```

If you want a component to be configured on the instance level (e.g. you need access to the instance methods), pass it a block:

```ruby
component :some_form do
  { :class_name => "Basepack::FormPanel", :model => config[:model] }
end
```

If you want to override a component defined in the superclass, override the "{component name}_component" method. It should return the configuration hash. For example:

```ruby
def clerks_grid_component
  super.merge(
    :class_name => "MyCustomizedGrid",
    :title => super[:title] + " (customized)"
  )
end
```

### Overriding children components' endpoints

In order for a composite class to interact with the client-server communication that takes place inside its aggregates, a component may define a method with a name following the convention, where double underscore serves as a path delimiter to specify which component and which method must be addressed. The easiest is to give an example:

```ruby
def child__grand_child__do_something_endpoint(params)
  # ...
end
```

This will override the `do_something` endpoint of a component called "grand_child" which is a child of the our "child" component.

What this method will return, will be seen in the scope of the "grand_child" component itself. This way, to call a JavaScript method in our current component, we'd need to do something like this:

```ruby
def child__grand_child__do_something_endpoint(params)
  # ...
  {:parent => { # going to the scope of "child"
    :parent => { # now we are in the scope of our current component
      :some_method => [*some_params]
    }
  }}
end
```

## Instance-level configuration

When the JavaScript instance of a component gets instantiated, it receives a config object, which is built by the Ruby instance of the component. This config object will override any default properties defined by `js_properties`. Also, some configuration options, such as `items`, can only be specified in the configuration object, _not_ as a class's default property.

Besides using this configuration object to instantiate the JavaScript class, a component may understand some configuration options that are only meant for the Ruby part of it, without being passed to the JavaScript instance (a component may decide which options should _not_ go to the JavaScript side by overriding the `server_side_config_options` method, which returns an array of option names as symbols, e.g.: `[:server_option_one, :server_option_two]`). These options are internally represented in a component as a hash. What goes into that hash, is defined in different layers, and we may want to be in control of all of them when extending an existing component.

### Overriding instance configuration

You can override instance level configuration by defining a method called `configuration`. For example:

```ruby
def configuration
  super.merge(:title => super[:mode] == :config ? config_mode_title(super[:title]) : super[:title])
end

def config_mode_title(original_title)
  "#{original_title} (config mode)"
end
```

Here we set the title of a component depending on other configuration option, `mode`. So, if the user configures our component like this:

```ruby
netzke :the_component, :title => "The Component"
```

this component, being instantiated in "config mode", will have the title "The Component (config mode)".

### Overriding default component configuration

Sometimes it's handy, extending an existing component, to provide it with default configuration. You can do it by overriding the `default_config` method:

```ruby
def default_config
  super.merge(:mode => :config) # by default, this component will be in "config mode"
end
```

### Accessing the resulting config

You can access the resulting configuration hash anywhere inside the component by calling the `config` method, e.g.:

```ruby
do_something if config[:some_feature_enabled]
```
