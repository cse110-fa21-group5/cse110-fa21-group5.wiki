## Functions

<dl>
<dt><a href="#searchForKey">searchForKey(object, key)</a> ⇒ <code>*</code></dt>
<dd><p>Recursively search for a key nested somewhere inside an object</p>
</dd>
<dt><a href="#createIngredientList">createIngredientList(ingredientArr)</a> ⇒ <code>string</code></dt>
<dd><p>Takes in a list of ingredients raw from imported data and returns a neatly
formatted comma separated list.</p>
</dd>
<dt><a href="#createTagList">createTagList(data)</a> ⇒ <code>Object</code> | <code>Array</code> | <code>string</code></dt>
<dd><p>Takes in a list of ingredients raw from imported data and returns a neatly
formatted comma separated list.</p>
</dd>
<dt><a href="#parseISO">parseISO(isoString)</a> ⇒ <code>string</code></dt>
<dd><p>Takes in a list of ingredients raw from imported data and returns a neatly
formatted comma separated list.</p>
</dd>
</dl>

<a name="searchForKey"></a>

## searchForKey(object, key) ⇒ <code>\*</code>
Recursively search for a key nested somewhere inside an object

**Kind**: global function  
**Returns**: <code>\*</code> - The value of the found key.  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | The object with which you'd like to search. |
| key | <code>string</code> | The key that you are looking for in the object. |

<a name="createIngredientList"></a>

## createIngredientList(ingredientArr) ⇒ <code>string</code>
Takes in a list of ingredients raw from imported data and returns a neatly
formatted comma separated list.

**Kind**: global function  
**Returns**: <code>string</code> - The string comma separate list of ingredients from the array.  

| Param | Type | Description |
| --- | --- | --- |
| ingredientArr | <code>Array.&lt;string&gt;</code> | The raw unprocessed array of ingredients from the                              imported data. |

<a name="createIngredientList.._removeQtyAndMeasurement"></a>

### createIngredientList~\_removeQtyAndMeasurement(ingredient) ⇒ <code>string</code>
Removes the quantity and measurement from an ingredient string.
This isn't perfect, it makes the assumption that there will always be a quantity
(sometimes there isn't, so this would fail on something like '2 apples' or 'Some olive oil').
For the purposes of this lab you don't have to worry about those cases.

**Kind**: inner method of [<code>createIngredientList</code>](#createIngredientList)  
**Returns**: <code>string</code> - The ingredient without the measurement & quantity
(e.g. '1 cup flour' returns 'flour')  

| Param | Type | Description |
| --- | --- | --- |
| ingredient | <code>string</code> | The raw ingredient string you'd like to process |

<a name="createTagList"></a>

## createTagList(data) ⇒ <code>Object</code> \| <code>Array</code> \| <code>string</code>
Takes in a list of ingredients raw from imported data and returns a neatly
formatted comma separated list.

**Kind**: global function  
**Returns**: <code>Object</code> - tagList - An object storing the tags in array and string format.<code>Array</code> - tagList.array - Array of tags<code>string</code> - tagList.string - String of tags  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | The recipe data object to search through. |

<a name="parseISO"></a>

## parseISO(isoString) ⇒ <code>string</code>
Takes in a list of ingredients raw from imported data and returns a neatly
formatted comma separated list.

**Kind**: global function  
**Returns**: <code>string</code> - The duration in a human-readable format (# hr # min).  

| Param | Type | Description |
| --- | --- | --- |
| isoString | <code>string</code> | The ISO 8601 string to be parsed. |

