```
<select onchange={{action (mut number) value="target.value"}}>
  <option value="one">1</option>
  <option value="two">2</option>
  <option value="three">3</option>
</select>

<h1>
  Selected value is {{number}}
</h1>
```