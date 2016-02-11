#<code>data-jtt-active</code> attribute

```html
<table data-jtt-active>
</table>
```

If present (`true`) this associates a DOM observer with the table. Any DOM updates that violate the constraints set (see below) will result in the table being reset so that the constraints are met. The active table will also run any sort requests whenever the table changes.

The observer will start when the document is ready and will always run the sort and validate operations once at this time.

This means that, at the cost of introducing an observer, you can freely add, remove, and update rows in the table
and Tree Table will maintain the constraints set upon it.

In the case where Tree Table cannot meet the constraints for any reason the constraint violation callback will be
called if provided. Otherwise, the table will be left in the violated state and violating rows marked with the
`js-tree-table-violation` class. This class has no associated CSS by default.