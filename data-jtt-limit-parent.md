#`data-jet-limit-parent="id"` attribute

```html
<table>
  ...
  <tbody>
    <tr data-jtt-id="item1" > ... <tr>
    <tr data-jtt-id="item2" data-jtt-parent="item1"> ... </tr>
    <tr data-jtt-id="item3" data-jtt-parent="item2"> ... </tr>
    <tr data-jtt-id="item4" data-jtt-parent="item3" data-jtt-limit-parent="item2"> ... </tr>
    <tr data-jtt-id="item5" data-jtt-parent="item3"> ... </tr>
  <tbody>
<table>
```

`item1` is parent to `item2`, `item2` to `item3`, and `item3` to `item4`. `item4` has `data-jtt-limit-parent="Item 2"` then an attempt to move `item4` to be a direct child of `item1` would be rejected since this would remove `item2` (the limit parent) from tree ancestry of `item4`.

However, `item4` _can_ be moved to be an immediate child of `item5` or `item2` as both of these positions result in `item2` being on `item4`'s tree ancestry.
