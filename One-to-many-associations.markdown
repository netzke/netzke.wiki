Let's say we have a grid listing clerks, and we want to be able to assign a boss to a clerk. A traditional way to do this is by using a combobox listing available bosses as options. Netzke does it for you automatically when it detects a foreign key between the model's attributes. However, sometimes we want to be in more control over how one-to-many associations are handled in Netzke grids and panels. This tutorial will show you how to configure the following:

* How each boss should be represented in the drop-down list. Will it be her first name or last name? Or maybe an arbitrary string that combines them both and eventually includes some extra info (such as the boss' salary)?
* Scoping out bosses in the drop-down list. We may not want to list all the bosses in the drop-down list. How could we limit those to a specific department, for instance?

## Specifying association method for combobox options

By default, when Netzke detects a foreign key among the columns to be displayed in a grid or a form, it turns that column/field into a combobox column/field, and, as its options, lists the records by the first valid association attribute from the following list: `name`, `title`, and `label`. If association records do not respond to any of these methods, Netzke will fall back to the association's primary key.

If the defaults is not what you want, then specify a different association attribute, by using Netzke's double-underscore notation:

```ruby
class Clerks < Netzke::Grid::base
  def columns
    [:first_name, :boss__last_name]
  end
end
```

Note the last column we're specifying: Netzke grid will recognize it as an association column and make it a combobox column, listing bosses by `last_name` in the drop-down list. You may choose for any other attribute from the Boss model, e.g.: `boss__first_name`, `boss__salary`, etc. There are 2 things to keep in mind here:

* *Uniqueness of the attribute*. If the attribute you choose is not meant to have unique values in the table, there'll be no way to exactly choose a specific boss when there's more than 1 boss with the same value. If there are 2 bosses with the same last name in the given example, there'll be no way to distinguish between them in the list. So, make sure that the attribute validates as unique.
* *Virtual attribute*. You may also use virtual attributes here. E.g. you may define the `name` instance method in the `Boss` class, which will return a string made of the first and the last name, and then use `boss__name` among the columns in the clerks grid. However, in this case you need to additionally provide the `filter_association_with` config option, which will be used by the grid to search for the options:
*
```ruby

class Clerks < Netzke::Grid::base
  attribute :boss__name do |c|
    c.filter_association_with = lambda {|rel, value| rel.where("first_name like ? or last_name like ?", "%#{value}%", "%#{value}%" ) }
  end

  def columns
    [:first_name, :boss__name]
  end
end
```

## Scoping out association options

Sometimes we don't want to list all the bosses in the drop-down list. In this case you may the scope for the association column:

```ruby
class ClerkGrid < Netzke::Grid::Base
  def columns
    [:first_name, :boss__last_name]
  end

  attribute :boss__last_name do |c|
    c.scope = lambda {|rel| rel.where("salary > ?", 95000)}
  end
end
```
