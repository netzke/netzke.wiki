_This guide assumes the extjs4 branch of Netzke Core_

Let's say our component has a child component declared like this:

```ruby
component :simple_component, :class_name => "MySimpleComponent", :lazy_loading => true
```

We can load this component dynamically from the client side of our component by calling the method `loadNetzkeComponent`. It accepts the following configuration options:

* name - the name of the component (in our case - 'simple_component')
* container - (optional) instance or id of a panel with the 'fit' layout that the loaded component will automatically be rendered to
* callback - (optional) function that will be called after the component is loaded; as the only parameter, it will receive the loaded component's instance
* scope - (optional) scope for the callback

For several examples of dynamic component loading, see the `ComponentLoader` class in the test app of [Netzke Core](https://github.com/skozlov/netzke-core).