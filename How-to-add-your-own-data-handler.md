## Events in data handler

You can extend Hype Data Magic by adding additional handlers. The handlers have to be defined along the Hype Events and are named pretty similiar. These are the events that are coverd by Hype Data Magic:

| Name                         | Discription                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| `DataMagicPrepareForDisplay` | This event is the default event and is fired the moment the element is prepared for display along the regular `HypePrepareForDisplay` |
| `DataMagicLoad`              | This event is fired when the scene loads and is the perfect place to launch timelines or do anything you would traditionally do in `HypeSceneLoad` |
| `DataMagicUnload`            | This event is fired along `HypeSceneUnload` but if defined also when a data handler is refreshed or updated in the IDE to clean up after itself. If you don't define this handler it defaults to resetting the innerHTML to an empty string. |

Apart of these two events there is a special event:

| Name                     | Discription                                                  |
| ------------------------ | ------------------------------------------------------------ |
| `DataMagicPreviewUpdate` | This event is fired on updates in the IDE. If the event isn't explicitly defined when setting up the data handler it defaults to `DataMagicPrepareForDisplay`. |

## Syntax to define a data handler

#### Simple definition

This is done as a direct function handler (good for simple formatting)

``` javascript
HypeDataMagic.addDataHandler('NAME', function (hypeDocument, element, event){
  // your code here
});
```

Here is a simple handler to window dress number using German euro currency notation

``` javascript
HypeDataMagic.addDataHandler('euro', function(hypeDocument, element, event){
	if (event.data) {
		if (element.innerHTML != event.data) {
			element.innerHTML = new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR' }).format(event.data);  
		}
	}
});
```

#### More advanced handler declaration

This is defined as an object with the event names as keys

``` javascript
HypeDataMagic.addDataHandler('NAME', {
	DataMagicPrepareForDisplay: function (hypeDocument, element, event){
		// your code here
	},
	DataMagicLoad: function (hypeDocument, element, event){
		// your code here
	},
	DataMagicUnload: function (hypeDocument, element, event){
		// your code here
	}, 
	DataMagicPreviewUpdate: function (hypeDocument, element, event){
		// your code here
	},  
});
```

Here is a handler example using a subset of these callbacks to implement a fictional background color based on data called `sustainability`:

``` javascript
HypeDataMagic.addDataHandler('sustainability', {
	DataMagicPrepareForDisplay: function (hypeDocument, element, event){
		if (event.data){
      if (event.data > 0) { 
	      element.style.setProperty('background-color', 'green', 'important');
      } else {
        element.style.setProperty('background-color', 'red', 'important');
      }
	  }
	},
	DataMagicUnload: function (hypeDocument, element, event){
       element.style.removeProperty ('background-color');
	}
});
```

