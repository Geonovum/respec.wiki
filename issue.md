The `.issue` class is used to distinguish open issues. This class is currently valid on `<div>`, `<p>`, and `<span>`.
## Example
```html
<div class='issue' data-number='123' title='This is issue!'>
  <p>It's clear that this is an issue.</p>
</div>  
```
Or inline issue:
```html
<span class='issue'>This is clearly an inline issue.</span>

<!-- inline issue with marker -->
<span class="note"><span class="marker">NOOT</span>This is clearly an inline issue.</span>
```