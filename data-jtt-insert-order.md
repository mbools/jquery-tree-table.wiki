If a row appears in the table with no `data-jtt-parent`, `data-jtt-fixed-parent`, or `data-jtt-limit-parent` then is will, by default, the rows are taken out of the tree structure and simply appended to the table, after the tree, without modification.

If `data-jtt-insert-order` is present these rows will be inserted with the root node as their parent.