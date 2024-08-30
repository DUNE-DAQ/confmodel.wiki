# Disabling Segments and Resources

## Resources and ResourceSets

**ResourceBase** is a class describing items that can be disabled
directly. It inherits from **Component** which has the method
`disabled()`. This is historic from ATLAS. The **ResourceBase** and
**Component** classes could be combined into a single class.

A **Segment** is a container of **Segment**s and **Applications**
which inherits from **ResourceBase** so it can be disabled directly.
 
A **ResorceSetAnd** is a container of **Resource**s (actually items
inheriting from **ResourceBase**) which will be disabled if *all* of
its contained **Resource**s are disabled.

A **ResourceSetOr** is a container of **Resource**s which will be
disabled if *any* of its contained **Resource**s are disabled.

## The `Component::disabled(const Session&)` method

 The first time this method is called it updates the **Session**'s
disabled components member. Later calls just look up the Component in
that member.

 The disabled method gets the list of disabled **ResourceBase**
objects (**Resource**s and **ResourceSet**s) from the **Session** and
adds them to its disabled components member. It iterates over these
directly disabled components and also adds any child **Component**s to
the **Session**s disabled components list.

  It then iterates over all the **ResourceSetOr**s in the
**Session**. If any member of the **ResourceSetOr** is disabled, the
**ResourceSetOr** is added to its disabled member along with all
children of the **ResourceSetOr**.

  Then it iterates over the **ResorceSetAnd**s in the **Session**. If
any **ResorceSetAnd** is found with no enabled member remaining, the
**ResorceSetAnd** and all its children are added to the disabled
member.

