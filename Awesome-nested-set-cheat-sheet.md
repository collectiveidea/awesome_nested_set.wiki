(Based on <a href="http://beardendesigns.com/blogs/permalink/56">Bear Den Design’s post</a>)
## Basic Usage

**Create a root node:**

science = Category.create!(:name => 'Science')

**Put a new thing inside this root node:**

physics = Category.create!(:name => 'Physics')<br>
physics.move_to_child_of(science)

**Put another thing inside the “physics” node:**

gravity = Category.create!(:name => ‘Gravity’)<br>
gravity.move_to_child_of(physics)

**Reload the root node:**

science.reload

Now you should have something that resembles this:

science<br>
&nbsp;&nbsp;  '-- physics<br>
&nbsp;&nbsp;&nbsp;&nbsp;      '-- gravity

## Advanced Usage

Accessing levels without a hit to the db:

Category.each_with_level(Category.root.self_and_descendants) do |category, level|
  ...
end

**Accessing Data**
**Class methods**<br>
<pre>
Category.root 	the first root node<br>
Category.roots 	all root nodes<br>
</pre>

**Instance methods<br>**
<pre>
my_cat.root 	      root for this node.<br>
my_cat.level 	      the level of this object in the tree. root = 0<br>
my_cat.parent 	       the node’s immediate parent<br>
my_cat.children 	    array of immediate children (just those in the next level).<br>
my_cat.ancestors 	    array of all parents, parents’ parents, etc, excluding self.<br>
my_cat.self_and_ancestors    array of all parents, parents’ parents, etc, including self.<br>
my_cat.siblings 	    array of brothers and sisters (all at that level), excluding self.<br>
my_cat.self_and_siblings 	array of brothers and sisters (all at that level), including self.<br>
my_cat.descendants 	     array of all children, childrens’ children, etc., excluding self.<br>
my_cat.self_and_descendants   array of all children, childrens’ children, etc., including self.<br>
my_cat.leaves 	       array of all descendants that have no children.<br>
</pre>
**Instance methods: Predicates (these don’t need to hit the DB to respond)<br>**
<pre>
my_cat.root? 	           true if this is a root node<br>
my_cat.child? 	            true if this is a child node. It has a parent.<br>
my_cat.is_ancestor_of?(obj) 	   true if nested by any obj<br>
my_cat.is_or_is_ancestor_of?(obj)     true if nested by any obj or self is obj<br>
my_cat.is_descendant_of?(obj) 	    true if self is nested under obj<br>
my_cat.is_or_is_descendant_of?(obj)    true if self is nested under obj or self is obj<br>
my_cat.leaf? 	            true if this is a leaf node. It has no children. <br>
</pre>