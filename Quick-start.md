* Include script
```html
<script src="smarty.js"></script>
```

* Configure
```javascript
var templates = {...}; // Your templates 

smarty.configure({
	includeHandler: function(includes){
		includes.forEach(function(id){
			smarty.Template(id, templates[id]);
		});
	}
});
```

* Enjoy