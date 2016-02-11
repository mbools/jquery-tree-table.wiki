#`data-jtt-fixed-parent="id"` attribute

```html
<table>
  ...
  <tbody>
    <tr data-jtt-id="item1"> ... </tr>
    ...
    <tr data-jtt-fixed-parent="item1"> ... </tr>
  </tbody>
</table>
```

Identifies the row with `data-jtt-id="id"` as the only acceptable parent to this row.

Attempting to insert this row in a position that would move the item to ap position other then immediate
child to this fixed parent will result in it being immediately moved back to a suitable position to
maintain this parent relationship.
