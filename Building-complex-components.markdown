---
title:      Building Rails/ExtJS Reusable Components With Netzke, Part 3
created_at: 2009-09-28 01:04:58.771819 -05:00
updated_at: 2010-10-27 01:04:58.771819 -05:00
blog_post:  true
layout: post
filter:
  - erb
  - markdown
---
<img class="frame-right" src="http://blog.writelesscode.com/images/2009-09-25-0.jpg" alt="Building Rails/ExtJS Reusable Components With Netzke, Part 3"/>
In this tutorial we will build (from scratch) a composite component that will nest 2 grids (linked by a one-to-many relationship) and a form that will display some details about the record that is selected in one of the grids. I will show how easy it is to update all nested components within a single client-server roundtrip, using an approach which gives the developer a great level of freedom in building complex components. Live demo for this tutorial can be found [here](http://demo.netzke.org/basic_app#bossesAndClerksExt), while the code can be found in the [netzke-demo](http://github.com/skozlov/netzke-demo) project (the rails3 branch) on GitHub.

> Writing this tutorial, I was using: Rails 3.0.1, netzke-core 0.6.2, netzke-basepack 0.6.1, Ruby 1.9.2, Ext 3.3.0. Live demo mentioned before still uses Rails 2.3, Ruby 1.8.7 and older versions of Netzke.

We will do our work in the context of the [netzke-demo](http://github.com/skozlov/netzke-demo) application, where we already have two models related to each other via one-to-many relationship: Boss and Clerk. The demo already has the "Bosses and clerks" menu that is demonstrating the result of our previous tutorial - a composite component that glues 2 GridPanels together, in the sense that the clerks grid provides interface to edit the clerks working under a specific boss. It was done by means that, on clicking a boss, the clerks grid panel was reconfigured in the browser and forced to reload data with modified filters. This way the logic of filtering the clerks was applied _at the client side_, which is limiting by itself (and also may be insecure). Another limitation of this approach is discussed in the next paragraph. In this tutorial I'll show how the same functionality - and quite a bit more - can be achieved with Netzke v0.5.0 release in a much more flexible way, where the component logic is moved onto the server side.

> What also makes this tutorial different from the part 2 is that I'm not going to make this component generic, rather giving an example of designing a component specific to the application. It will significantly simplify the tutorial and keep it focused without compromising it being educative.

So, clicking a boss in one grid triggers another grid to reload the clerks. But what if we need more - say, another panel that shows some information (say, in plain HTML) about the selected boss? We could create a Panel-based component that would do just that: given a boss id, it would update itself with the data from the server, the same way as the clerk grid does. This may sound fine, but it would cost an extra request to the server, because the components simply don't know anything about each other, each talking to its server part independently. This way, another panel in our component would introduce yet another request, etc. One more unpleasant consequence of this approach is that the sub-components wouldn't be getting updated simultaneously (each waiting for the response from its own server part), which is pretty confusing from the end user's point of view. And let alone the necessity to write a separate component for a simple task of displaying some HTML.

Wouldn't it be much better if our composite component was able to update all its children components itself, inline with the [composite pattern](http://en.wikipedia.org/wiki/Composite_pattern)? That's something that is possible with Netzke, and soon you'll see how simple it is.

## BorderLayoutPanel - our component's layout
Let's call our future component BossesAndClerks. Because it's going to host 3 panels (2 grids and the "info" panel), it inherits from <tt>Netzke::Basepack::BorderLayoutPanel</tt>:

<% coderay(:lang => 'ruby') do %>
# in app/components/bosses_and_clerks.rb
class BossesAndClerks < Netzke::Basepack::BorderLayoutPanel
end
<% end %>

Let's specify the regions as empty panels - just to see if we like the layout of the future component:

<% coderay(:lang => 'ruby') do %>
class BossesAndClerks < Netzke::Basepack::BorderLayoutPanel
  config :items => [{
    :region => :center
  },{
    :region => :east,
    :width => 240,
    :split => true
  },{
    :region => :south,
    :height => 150,
    :split => true
  }]
end
<% end %>

To see how our component looks in a view, let's start the server, and then point our browser to http://localhost:3000/components/BossesAndClerks:

![Layout of the component](/images/2010-10-27-1.jpg)

Doesn't look too bad, but let's add headers to the nested panels and remove the header from the top-level panel:

<% coderay(:lang => 'ruby') do %>
class BossesAndClerks < Netzke::Basepack::BorderLayoutPanel
  config  :header => false,
          :items => [{
              :region => :center,
              :title => "Bosses"
            },{
              :region => :east,
              :title => "Info",
              :width => 240,
              :split => true
            },{
              :region => :south,
              :title => "Clerks",
              :height => 150,
              :split => true
          }]
end
<% end %>

![Improved titles](/images/2010-10-27-2.jpg)

## GridPanels
Now that we like the layout of our future component, let's introduce 2 GridPanels into it (GridPanel is a full-featured component from [netzke-basepack](http://github.com/skozlov/netzke-basepack)), and a Panel in the "east" region. One of the grid we'll configure to show bosses, the other - clerks:

<% coderay(:lang => 'ruby') do %>
class BossesAndClerks < Netzke::Basepack::BorderLayoutPanel
  config  :header => false,
          :items => [{
              :name => "bosses",
              :class_name => "Netzke::Basepack::GridPanel",
              :model => "Boss",
              :region => :center,
              :title => "Bosses"
            },{
              :name => "info",
              :class_name => "Netzke::Basepack::Panel",
              :region => :east,
              :title => "Info",
              :width => 240,
              :split => true
            },{
              :name => "clerks",
              :class_name => "Netzke::Basepack::GridPanel",
              :model => "Clerk",
              :region => :south,
              :title => "Clerks",
              :height => 150,
              :split => true
          }]
end
<% end %>

![Grid panels added](/images/2010-10-27-3.jpg)

> The Panel in the "east" region didn't change anything visually, but will provide us with some extra functionality we'll be using later.

We haven't done much _programming_ at this point, as you would probably agree, it rather feels more like _configuring_. And although our grids are fully functional (you can add/edit/remove records, even several at a time, you have Rails' validations, pagination, sorting, etc), there's no relation set up between them. So, let's write some code now.

## Setting the row click event
Along with the Ext guidelines, we'll set the row click event on the bosses grid inside the <tt>Ext.Component#initComponent</tt> method:

<% coderay(:lang => 'ruby') do %>
class BossesAndClerks < Netzke::Basepack::BorderLayoutPanel
  config  :header => false,
          :items => [{
              :name => "bosses",
              :class_name => "Netzke::Basepack::GridPanel",
              :region => :center,
              :title => "Bosses",
              :model => "Boss"
            },{
              :name => "info",
              :class_name => "Netzke::Basepack::Panel",
              :region => :east,
              :title => "Info",
              :width => 240,
              :split => true
            },{
              :name => "clerks",
              :class_name => "Netzke::Basepack::GridPanel",
              :model => "Clerk",
              :region => :south,
              :title => "Clerks",
              :height => 150,
              :split => true
          }]

  # Overriding initComponent
  js_method :init_component, <<-JS
    function(){
      // calling superclass's initComponent
      #{js_full_class_name}.superclass.initComponent.call(this);

      // setting the 'rowclick' event
      this.getChildComponent('bosses').on('rowclick', this.onBossSelectionChanged, this);
    }
  JS

  # Event handler
  js_method :on_boss_selection_changed, <<-JS
    function(self, rowIndex){
      alert("Boss id: " + self.store.getAt(rowIndex).get('id'));
    }
  JS

end
<% end %>

The <tt>Netzke::Base.js_method</tt> method allows defining public methods of the JavaScript class of the component. Netzke converts method names from underscore in Ruby into lower camel case in JavaScript, just for the sake of common conventions.

The <tt>getChildComponent</tt> method is provided by any Netzke component to access its (instantiated) children.

> By the way, you may appreciate some subtle magic taking place here. We're overriding <tt>initComponent</tt> in JavaScript, right? It means that our generated JavaScript class is inheriting from some other class, but from which? Well, it's the JavaScript class that <tt>Basepack::BorderLayoutPanel</tt> is generating as its own client-side code! Because we're extending our component class from <tt>Basepack::BorderLayoutPanel</tt>, we're getting JavaScript level extension for free.

Now, here we're approaching the key moment. What is going to happen next, is that the event handler will send the selected boss's id to the server side, which will be in full control of how to react on that. It will command the client side to update the data in the second grid, as well as the HTML in the "east" panel, and even change some other little things - all in one roundtrip!

## "Directly" calling Ruby methods from JavaScript

In order for the JS instance to remotely call a method on the server, we need to define an _endpoint_ in our class:

<% coderay(:lang => 'ruby') do %>
endpoint :select_boss do |params|
end
<% end %>

This automatically gives us a dynamically defined method called <tt>selectBoss</tt> in our JavaScript class, which we now can call just like this:

<% coderay(:lang => 'javascript') do %>
this.selectBoss({param1:10, param2:20, ...})
<% end %>

... which will magically result in an asynchronous AJAX call to the ruby method <tt>select_boss</tt> with a hash {:param1 => 10, :param2 => 20, ...} passed to it:

<% coderay(:lang => 'ruby') do %>
def select_boss(params)
  logger.debug "!!! params[:boss_id]: #{params[:boss_id]}\n"
end
<% end %>

Let's update the onBossSelectionChanged method to do that remote call:

<% coderay(:lang => 'ruby') do %>
# Event handler
js_method :on_boss_selection_changed, <<-JS
  function(self, rowIndex){
    this.selectBoss({boss_id: 100});
  }
JS
<% end %>

Reload the component and watch the Rails' log as we click a boss:

    !!! params[:boss_id]: "4"

## That same magic in reverse: calling JavaScript methods "from" Ruby

Now, in response to the call, we need to update the clerks grid. What exactly has to be done for that? We need to command the client side of our component to update the clerks grid panel with new data. Well, _similarly to how we could "call" the Ruby method from JavaScript, we can call any method on the JavaScript side "from" our select_boss Ruby method_. This call is defined in the hash that is returned by the <tt>select_boss</tt> endpoint):

<% coderay(:lang => 'ruby') do %>
endpoint :select_boss do |params|
  {
    :clerks => {:load_store_data => new_data}
  }
end
<% end %>

>What comes into <tt>new_data</tt> I'm explaining below

The <tt>:clerks</tt> key in this hash defines the scope of the call - e.g. the child component's name to which this call is addressed. Then there comes a hash where the keys define the methods, and the values - the parameters that should be passed to them. Thus, multiple methods can be called, for example:

<% coderay(:lang => 'ruby') do %>
endpoint :select_boss do |params|
  {
    :clerks => {:load_store_data => new_data, :set_title => "Some new title"}
  }
end
<% end %>

You may see that <tt>:set_title</tt> refers to the <tt>Ext.Panel#setTitle</tt> method, which, well, updates the title of the grid.

Similarly, you can call methods in other child components as well:

<% coderay(:lang => 'ruby') do %>
endpoint :select_boss do |params|
  {
    :clerks => {:load_store_data => new_data, :set_title => "Some new title"},
    :info => {:update_body_html => statistics_html, :set_title => "Updated title here, too"}
  }
end
<% end %>

... where <tt>:update_body_html</tt> refers to the the self-explanatory <tt>updateBodyHtml</tt> method defined on the JavaScript side of <tt>Netzke::Basepack::Panel</tt> (that's where it comes in handy!).

I hope, you're getting the idea by now. In one round-trip request to the server we are able to do _anything_ that we could do right from JavaScript side, with a big difference that _what has to be done is determined by the server_.

> If no scope is specified, the calling component itself is the target (similarly to "self" in Ruby, or "this" in JavaScript), e.g.:
    { :set_title => "New title for ourselves!" }

## Getting the clerks grid data

Now, how do we get the data for the clerks grid? In the <tt>select_boss</tt> endpoint block we can instantiate the clerks-related child component and call its method <tt>get_data</tt>:

<% coderay(:lang => 'ruby') do %>
clerks_grid = component_instance(:clerks)
clerks_data = clerks_grid.get_data
<% end %>

Done like this, it will return all the same unfiltered clerks as before. Now let's use the following configuration options of <tt>Basepack::GridPanel</tt>: <tt>scope</tt> and <tt>strong_default_attrs</tt>. The first one allows us to specify the scope that will be applied to the grid's data, the second - the extra attributes hash that will be applied to each newly created record. We'll use these to limit the scope of our clerks grid to the clerks under the currently selected boss.

And at the same time let's reorganize our code slightly, extracting the clerks grid configuration out of the <tt>config</tt> call into a child component declaration, using the <tt>component</tt> call:

<% coderay do %>
class BossesAndClerks < Netzke::Basepack::BorderLayoutPanel
  config  :header => false,
          :items => [
            {
              :region => :center,
              :title => "Bosses",
              :name => "bosses",
              :class_name => "Netzke::Basepack::GridPanel",
              :model => "Boss"
            },{
              :region => :east,
              :title => "Info",
              :name => "info",
              :width => 240,
              :split => true
            },
            :clerks.component(
              :region => :south,
              :title => "Clerks",
              :height => 150,
              :split => true
            )
          ]

  component :clerks do
    {
      :class_name => "Netzke::Basepack::GridPanel",
      :model => "Clerk",

      # do not load data initially
      :load_inline_data => false,

      # limit the scope to the selected boss (see below)
      :scope => {:boss_id => component_session[:selected_boss_id]},

      # always set boss_id
      :strong_default_attrs => {:boss_id => component_session[:selected_boss_id]}
    }
  end

  # ...
end

<% end %>

You may notice that in the config we reference to the clerks component by calling the <tt>component</tt> method on the <tt>:clerks</tt> symbol, also passing additional configuration (which is more related to the layout, than to the component itself)

The <tt>component_session</tt> method works just as normal Rails' <tt>session</tt>, besides that the data in <tt>component_session</tt> is scoped by the current component. We'll use it to store the id of the currently selected boss, which makes the final version ofthe  <tt>select_boss</tt> endpoint look like this:

<% coderay(:lang => 'ruby') do %>
endpoint :select_boss do |params|
  # store selected boss id in the session for this component's instance
  component_session[:selected_boss_id] = params[:boss_id]

  # selected boss
  boss = Boss.find(params[:boss_id])

  clerks_grid = component_instance(:clerks)
  clerks_data = clerks_grid.get_data

  {
    :clerks => {:load_store_data => clerks_data, :set_title => "Clerks for #{boss.name}"},
    :info => {:update_body_html => boss_info_html(boss), :set_title => "#{boss.name}"}
  }
end
<% end %>

And the <tt>boss_info_html</tt> method, which will provide the HTML for the third panel, can be defined like this:

<% coderay(:lang => 'ruby') do %>
def boss_info_html(boss)
  res = "<h1>Statistics on clerks</h1>"
  res << "Number: #{boss.clerks.count}<br/>"
  res << "With salary > $5,000: #{boss.clerks.where(:salary.gt => 5000).count}<br/>"
  res << "To lay off: #{boss.clerks.where(:subject_to_lay_off => true).count}<br/>"
  res
end
<% end %>

## Conclusion
This concludes the tutorial. Please, leave your remarks, questions or suggestions in the comments, or post them straight to the [Netzke Google Groups](http://groups.google.com/group/netzke).

![Final result](/images/2010-10-27-4.jpg)