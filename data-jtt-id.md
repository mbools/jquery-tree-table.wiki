#`data-jtt-parent` attribute

```html
<table>
  ...
  <tbody>
    <tr data-jtt-parent="someId"> ... </tr>
  </tbody>
</table>
```

The `data-jtt-id` of the current parent to this row.

If no row with this id exist then the row is treated as if it has no parent.

####Row with no `data-jtt-parent`
The row will apply the following rules in order until a parent is established:

1. adopt the `data-jtt-fixed-parent`;
1. adopt the `data-jtt-limit-parent`;
1. If `data-jtt-insert-order` is `true` then adopt the closest available parent by finding the closest `tr` with a `data-jtt-id` above itself in the table;
1. become a top level node in the tree.
