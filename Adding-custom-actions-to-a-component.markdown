This tutorial which will show how to extend a Netzke component in order to add a custom [Ext.Action](http://dev.sencha.com/deploy/dev/docs/?class=Ext.Action) into it, and then bind that to a new button in a toolbar, as well as to a new context menu item. Then you'll see how we can conditionally disable this action for more consistent end-user's experience. If Ext JS actions are still something new to you, you'll find this tutorial especially useful, as I'll provide a brief introduction unto them. Otherwise you'll see how easy it is to use Ext.Action with Netzke. As usual, there's an [online demo](http://netzke-demo.writelesscode.com/basic_app/demo#customActionsGrid) of this tutorial's results, and the source code is on [GitHub](http://github.com/skozlov/netzke-demo/).

We'll be extending <tt>Netzke::Basepack::GridPanel</tt>, as it already provides both the bottom toolbar and the context menu, which will leave us little work adding our action into them. Let's call our component <tt>CustomActionGrid</tt>. Add a file named <tt>custom_action_grid.rb</tt> into the "app/components" directory in your Netzke-enabled project (as always, you can use [netzke-demo](http://github.com/skozlov/netzke-demo/) project as your playground), and start with defining our widget's class:

```ruby
class CustomActionGrid < GridPanel
end
```

## What is Ext.Action
Let's take a moment to understand what Ext.Action actually is. Here's an excerpt from the Sencha Ext JS [documentation](http://dev.sencha.com/deploy/dev/docs/):

*An Action is a piece of reusable functionality that can be abstracted out of any particular component so that it can be usefully shared among multiple components. Actions let you share handlers, configuration options and UI updates across any components that support the Action interface (primarily Ext.Toolbar, Ext.Button and Ext.menu.Menu components).*

It may be easier to understand the concept by an example. Imagine, your component needs to do something on a request from the end-user. What are the ways for the user to trigger the action? She may click a button on the component's toolbar for example, or use the context menu, or even turn to the application-wide menu that links to your widget. Those possibilities are represented by different Ext JS components (hence the reference to "multiple components"): your component's toolbar, the context menu, or the application's menu. If you were to configure all the 3 occurrences by hand, you would end up with not-so-DRY code, defining at least the same handler function everywhere. Now add that a button or a menu item can also have an icon and a _state_ (enabled/disabled, hidden/shown), both of which can dynamically change according to some conditions, and you'll realize that maintaining consistency among your component's actions would be a tedious task. That's where Ext.Action comes to rescue. Create an _action_ with an initial handler, icon, and state, and then link to it from any of those "components that support the Action interface". Later, if you dynamically change any of those properties (in this tutorial we'll be playing with the state), Ext JS will automatically update all controls that use this action.

Let's add our custom action by overriding the <tt>Netzke::Base.action</tt> method:

```ruby
action :show_details, :text => "Show details"
```

In this case the action will be called "showDetails", and, by being triggered, it'll call the component's method named <tt>onShowDetails</tt> by default (you can overwrite it by providing the <tt>:handler</tt> option like this: <tt>:handler => :my_handler</tt>). Additionally, you can specify any extra configuration options that are accepted by Ext.Action.

## Implementing the action
We may want our action to do something as complex or as simple as we wish. In this tutorial let's open a little window which will display a formatted HTML text showing the summary of the currently selected record. So, let's define the handler:

```ruby
js_method :on_show_details, <<-JS
  function(){
    var tmpl = new Ext.Template("<b>{0}</b>: {1}<br/>"), html = "";

    Ext.iterate(this.getSelectionModel().getSelected().data, function(key, value){
      html += tmpl.apply([key.humanize(), value]);
    }, this);

    Ext.Msg.show({
      title: "Details",
      width: 300,
      msg: html
    });
  }
JS
```

## Adding the action to the toolbar and context menu
After this we want to add the action both to the bottom toolbar and context menu (here I'm adding them, followed by a separator, _before_ the other items):

```ruby
def default_bbar
  [:show_details.action, "-", *super]
end

def default_context_menu
  [:show_details.action, "-", *super]
end
```

Here's how the resulting bottom bar and context menu should look like:
![Action in context menu and bottom bar](images/2009-10-12-1.jpg)

And here's what we should see after we click either the button, or the context menu item:

![The result of the action](images/2009-10-12-2.jpg)

## Dynamically enabling/disabling the action
Now let's disable the action if the amount of selected rows in the grid is different from 1. In order to do it, override the <tt>Ext.Component#initComponent</tt> method like this:

```ruby
:init_component => <<-END_OF_JAVASCRIPT.l,
  function(){
    #{js_full_class_name}.superclass.initComponent.call(this);

    this.getSelectionModel().on('selectionchange', function(selModel){
      this.actions.showDetails.setDisabled(selModel.getCount() != 1);
    }, this);
  }
END_OF_JAVASCRIPT
```

*Note, that the generated by Netzke JavaScript class is provided with the <tt>actions</tt> property to access the actions that we define in the <tt>actions</tt> method in Ruby.*

Now, if we select more than one row, our action gets disabled:

![Action disabled](images/2009-10-12-3.jpg)

And here's the last little touch. As the <tt>GridPanel</tt> initially loads without any rows selected, we want our action to be disabled by default. Update the <tt>actions</tt> method like this:

```ruby
def actions
  super.merge({
    :show_details => {:text => "Show details", :disabled => true}
  })
end
```

## Conclusion
This concludes the tutorial. Hopefully, you have learnt how to create and implement custom actions in a Netzke component, and how to dynamically change the action's state.

Please, leave your remarks, questions or suggestions in the comments, or post them straight on the [Netzke Google Groups](http://groups.google.com/group/netzke).

*Please, help me improve the quality of this tutorial and keep it up-to-date by editing this page.*

## Comments
*Leave your comments here by editing this document.*