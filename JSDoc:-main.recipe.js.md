## Constants

<dl>
<dt><a href="#params">params</a></dt>
<dd><p>Retrieve GET queries for current recipe.
/recipe.html?source=placeholder&amp;id=index
See <a href="https://developer.mozilla.org/en-US/docs/Web/API/URL/searchParams">https://developer.mozilla.org/en-US/docs/Web/API/URL/searchParams</a></p>
</dd>
<dt><a href="#source">source</a></dt>
<dd><p>Either &#39;user&#39; to specify a user recipe, or an external source
like &#39;delicious.com.au&#39; to specify a preset recipe.</p>
</dd>
<dt><a href="#id">id</a></dt>
<dd><p>Unique integer identifier &amp; index for the recipe.</p>
</dd>
<dt><a href="#recipeJSON">recipeJSON</a></dt>
<dd><p>LD-JSON structured data storing recipe data in the document head.</p>
</dd>
<dt><a href="#TIME_FIELDS">TIME_FIELDS</a></dt>
<dd><p>[&#39;prepTime&#39;, &#39;cookTime&#39;, &#39;totalTime&#39;]</p>
</dd>
<dt><a href="#recipeDiv">recipeDiv</a></dt>
<dd><p>Container with recipe data elements.</p>
</dd>
<dt><a href="#userRecipes">userRecipes</a></dt>
<dd><p>Access local storage to retrieve recipe data.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#invalidRecipe">invalidRecipe()</a></dt>
<dd><p>Replaces recipe content with 404 message if there is no valid specified recipe to load.</p>
</dd>
<dt><a href="#deleteCornerBtns">deleteCornerBtns(btnIds)</a></dt>
<dd><p>Deletes specified corner buttons.</p>
</dd>
<dt><a href="#activateBookmarkBtn">activateBookmarkBtn()</a></dt>
<dd><p>&quot;Bookmark recipe&quot; button logic.</p>
</dd>
<dt><a href="#activateAddBtn">activateAddBtn()</a></dt>
<dd><p>&quot;Add recipe&quot; button logic.</p>
</dd>
<dt><a href="#activateSpeechBtn">activateSpeechBtn()</a></dt>
<dd><p>&quot;Toggle speech commands&quot; button logic.</p>
</dd>
<dt><a href="#activateDeleteBtn">activateDeleteBtn()</a></dt>
<dd><p>&quot;Delete recipe&quot; button logic.</p>
</dd>
<dt><a href="#populateRecipe">populateRecipe(data)</a></dt>
<dd><p>Populates recipe content with recipe data.</p>
</dd>
<dt><a href="#populateDrawer">populateDrawer()</a></dt>
<dd><p>Populates the editing drawer with recipe data.</p>
</dd>
<dt><a href="#activateDrawerEditing">activateDrawerEditing()</a></dt>
<dd><p>Activate editing functionality in the drawer.</p>
</dd>
</dl>

<a name="params"></a>

## params
Retrieve GET queries for current recipe.
/recipe.html?source=placeholder&id=index
See https://developer.mozilla.org/en-US/docs/Web/API/URL/searchParams

**Kind**: global constant  
<a name="source"></a>

## source
Either 'user' to specify a user recipe, or an external source
like 'delicious.com.au' to specify a preset recipe.

**Kind**: global constant  
<a name="id"></a>

## id
Unique integer identifier & index for the recipe.

**Kind**: global constant  
<a name="recipeJSON"></a>

## recipeJSON
LD-JSON structured data storing recipe data in the document head.

**Kind**: global constant  
<a name="recipeJSON.textContent"></a>

### recipeJSON.textContent
Populate LD-JSON in the document head.

**Kind**: static property of [<code>recipeJSON</code>](#recipeJSON)  
<a name="TIME_FIELDS"></a>

## TIME\_FIELDS
['prepTime', 'cookTime', 'totalTime']

**Kind**: global constant  
<a name="recipeDiv"></a>

## recipeDiv
Container with recipe data elements.

**Kind**: global constant  
<a name="userRecipes"></a>

## userRecipes
Access local storage to retrieve recipe data.

**Kind**: global constant  
<a name="invalidRecipe"></a>

## invalidRecipe()
Replaces recipe content with 404 message if there is no valid specified recipe to load.

**Kind**: global function  
<a name="deleteCornerBtns"></a>

## deleteCornerBtns(btnIds)
Deletes specified corner buttons.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| btnIds | <code>Array.&lt;string&gt;</code> | IDs of buttons to delete. {'bookmarkBtn','addBtn', 'editBtn', 'deleteBtn'} |

<a name="activateBookmarkBtn"></a>

## activateBookmarkBtn()
"Bookmark recipe" button logic.

**Kind**: global function  
<a name="activateAddBtn"></a>

## activateAddBtn()
"Add recipe" button logic.

**Kind**: global function  
<a name="activateSpeechBtn"></a>

## activateSpeechBtn()
"Toggle speech commands" button logic.

**Kind**: global function  
<a name="activateDeleteBtn"></a>

## activateDeleteBtn()
"Delete recipe" button logic.

**Kind**: global function  
<a name="populateRecipe"></a>

## populateRecipe(data)
Populates recipe content with recipe data.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | Recipe data. |

<a name="populateRecipe..title"></a>

### populateRecipe~title
Populate frontend elements.

**Kind**: inner constant of [<code>populateRecipe</code>](#populateRecipe)  
<a name="populateDrawer"></a>

## populateDrawer()
Populates the editing drawer with recipe data.

**Kind**: global function  
<a name="populateDrawer..title"></a>

### populateDrawer~title
Populate input elements in the drawer.

**Kind**: inner constant of [<code>populateDrawer</code>](#populateDrawer)  
<a name="activateDrawerEditing"></a>

## activateDrawerEditing()
Activate editing functionality in the drawer.

**Kind**: global function  
<a name="activateDrawerEditing..jsonMappings"></a>

### activateDrawerEditing~jsonMappings
Mappings of element id to json field name

**Kind**: inner constant of [<code>activateDrawerEditing</code>](#activateDrawerEditing)  
