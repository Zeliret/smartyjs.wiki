* Smarty v2 syntax

```smarty
{foreach from=$groups item=value key=key}
<option value="{$key}">{$value}</option>
{/foreach}
```

* Template includes

```smarty
{include file="a" testvar="ROFL"}
```

* Asynchronous template loading

**a.js**
```javascript
smarty.Template('a', '{include id="b"}');
// or
var tpl = smarty.Template('a').compile('{include id="b"}');
```

**b.js**
```javascript
smarty.Template('b', function(){ /* ... */ }, []);
// or
var tpl = smarty.Template('b').load(function(){ /* ... */ }, []);
```

**main.html**
```javascript
smarty.onIncludes(function(includes){
	includes.forEach(function(id){
		var script = document.createElement("SCRIPT");
		script.src = id + ".js";
		script.async = true;
		document.body.appendChild(script);
	});				
});

var tpl = smarty.Template('template').compile($('#template').html()).exec({
// template data
}, function(result){
	$("#result").html(result);
});
```

* Smartyjs will not crash if a variable is not exist
* Error messages with a line number and position in a template file