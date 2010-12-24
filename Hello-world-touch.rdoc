Netzke Core has support for Sencha Touch. Create reusable code for Sencha Touch with the same ease as you do for Ext JS, getting reusability, extendibility, composition, and encapsulation of your code out-of-the-box.

Here's how the code for Sencha Touch HelloWorldComponent may look like:

```ruby
class HelloWorldComponent < Netzke::Base
  js_base_class "Ext.Panel"

  def configuration
    super.merge({
      :docked_items => [{:dock => :top, :xtype => :toolbar, :title => 'Hello World Component',
        :items => [
          {:text => "Greet the World", :handler => :on_bug_server}
        ]
      }]
    })
  end

  js_method :on_bug_server, <<-JS
    function(){
      this.greetTheWorld();
    }
  JS

  endpoint :greet_the_world do |params|
    {:update => "Hello from the server!"}
  end
end
```

Embed the component just the same way you do in case of Ext. The only difference is in calling +netzke_init+:

    <%= netzke_init :platform => :touch %>
