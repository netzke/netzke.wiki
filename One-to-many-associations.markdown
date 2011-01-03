Let's say we have a grid listing clerks, and we want to be able to assign a boss to a clerk (yes, my [favorite setup]:(http://demo.netzke.org/grid_panel)). A traditional way to do this is by using a combobox listing available bosses as options. Netzke does it for you automatically when it detects a foreign key between the model's attributes. However, sometimes we want to be in more control over how one-to-many associations are handled in Netzke grids and panels. This tutorial will show you how to configure the following:
* How each boss should be represented in the drop-down list. Will it be her first name or last name? Or maybe an arbitrary string that combines them both and eventually includes some extra info (such as the boss' salary)?
* Scoping out bosses in the drop-down list. We may not want to list all the bosses in the drop-down list. How could we limit those to a specific department, for instance?

## Specifying association method for combobox options

By default, when Netzke detects a foreign key among the columns to be displayed in a grid or a form, it turns that column/field into a combobox column/field, and, as its options, lists the records by the first valid association attribute from the following list: `name`, `title`, and `label`. If association records do not respond to any of these methods, Netzke will fall back to the association's primary key.

If the defaults is not what you want, then specify a different association attribute, by using Netzke's double-underscore notation (when configuring the columns):

<% coderay do %>
netzke :some_clerks,
  :class_name => "GridPanel",
  :model => "Clerk",
  :columns => [:id, :first_name, :boss__last_name]
<% end %>

Note the last column we're specifying: Netzke grid will recognize it as an association column and make it a combobox column, listing bosses by `first_name` in the drop-down list. You may choose for any other attribute from the Boss model, e.g.: `boss__first_name`, `boss__salary`, etc. There are 2 things to keep in mind here:

* *Uniqueness of the attribute*. If the attribute you choose is not meant to have unique values in the table, there'll be no way to exactly choose a specific boss when there's more than 1 boss with the same value. If there are 2 bosses with the same last name in the given example, there'll be no way to distinguish between them in the list. So, make sure that the attribute validates as unique.
* *Virtual attribute*. You may also use virtual attributes here. E.g. you may define the `name` instance method in the `Boss` class, which will return a string made of the first and the last name, and then use `boss__name` among the columns in the clerks grid. However, in this case you need to provide Netzke with a method called `find_by_{association_method}` (returning one record) in the associated model - that's what is used by Netzke to decide which record should get associated. So, if you define an association column as `boss__full_name_with_salary`, then Netzke will assume that the `Boss` class responds to `find_by_full_name_with_salary`.

## Scoping out association options

Sometimes we don't want to list all the bosses in the drop-down list. In this case you may specify one or more scopes for the association column. However, for this purpose we'd need to extend the Basepack::GridPanel component, which is generally a good practice to do, when you want to customize a grid to display a specific model:

<% coderay do %>
class ClerkGrid < Netzke::Basepack::GridPanel
  def configuration
    super.merge(
      :model => "Clerk",
      :columns => [
        :first_name,
        {
          :name => :boss__last_name,
          :scope => {:salary.gt => 95000}
        }
      ]
    )
  end
end
<% end %>

The `scope` option for the `boss__last_name` column accepts parameters understood by the `where` method. If this is not enough, we can specify a lambda, which receives - and is expected to return - an `ActiveRecord::Relation`:

```ruby
:scope => lambda {|r| r.recent.where(:salary.gt => 95000) }
```

The example assumes that the `Boss` model has a scope named `recent`. Using lambda here gives us a great flexibility in specifying what we want to see in the options for the combobox.

To conclude this brief tutorial, I'd like you to note that you may as well apply this technique to configure attributes on the _model level,_ as explained in [one of the previous tutorials]:(http://blog.writelesscode.com/blog/2010/06/11/extjs-and-rails-with-netzke-virtual-attributes-in-grids-and-forms/), e.g.:

```ruby
class Clerk < ActiveRecord::Base
  netzke_attribute :boss__first_name, :scope => lambda {|r| r.recent.where(:salary.gt => 95000) }
end
```

*Please, help me improve the quality of this tutorial and keep it up-to-date by editing this page.*

## Comments
*Leave your comments here by editing this page.*