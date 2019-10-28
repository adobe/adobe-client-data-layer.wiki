# Adobe Client Data Layer

## Introduction

A "Data Layer" is a client-side event-driven store that can be used on web pages:
* to collect data about what the visitors experience on the web page;
* to communicate this data to digital analytics and reporting servers.

The aim of the Adobe Client Data Layer is to reduce the effort to instrument websites by providing a standardized method to expose and access any kind of data for any script.

## The Data Layer Array object

### Description

The Adobe Client Data Layer is a JavaScript store for data and events happening on a page within the scope of a request. It provides an API to:
* register data that is to be merged into the data layer state;
* trigger events that relate to the data stored in the data layer;
* get the current data layer state of all merged data;
* register listeners that are called when the state is updated;
* register listeners that are called when an event is triggered;
* list the history of registered data and triggered events.

### Architecture

To make it possible to interact with the Data Layer even before its script has loaded, these interactions are done via an array to which all instructions are being appended, like to an execution stack. This design pattern allows the loading of the Data Layer to not block other scripts from registering interactions with the Data Layer. This way, scripts that are for example inlined to the page head, can already register data that will get merged into the data layer state, while the Data Layer script is being loaded asynchronously and executed later.

Therefore, once the Data Layer script has finished loading, it will start with executing each entry that has been added to that array. After that point, the array stack continues to be used to interact with the Data Layer, but everything that gets added to it will be executed without any delay by the Data Layer.

### Setup

To start interacting with the data layer immediately, even before its script is being loaded, it is required to declare the `dataLayer` array:
```javascript
window.dataLayer = window.dataLayer || [];
```

When doing this within the page head, a simplified version of the same instruction can exceptionally be used, because it is the very first instantiation of the `dataLayer` object, and because the global scope is obvious:
```html
<script>dataLayer = []</script>
```

After that point, it is possible to interact with the Data Layer by always using the `dataLayer.push()` method (see section "push Method"), whether the script is inlined in the page, or external in a separate `.js` file:
```javascript
dataLayer.push({ data: { test: "Hello World" } });
```

Finally, to load the Data Layer script, which will do the actual processing of what has been added to the `dataLayer` array, the `adobe-client-data-layer.min.js` script must be loaded. It is recommended to use the following script tag in the page head, which will make sure that it is being loaded and executed as soon as possible, while not blocking the page rendering during it is being loaded:
```html
<script src="adobe-client-data-layer.min.js" async defer></script>
```

Putting it all together:
````html
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>My Web Page</title>
        <link rel="stylesheet" href="css/mystyles.css">
        <script>
            dataLayer = [];
            dataLayer.push({ data: { test1: "Hello World" } });
        </script>
        <script src="js/adobe-client-data-layer.min.js" async defer></script>
        <script src="js/myscripts.js" defer></script>
    </head>
    <body>
        <h1>My Page Title</h1>
    </body>
</html>
````

And inside `js/myscripts.js`:
````javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({ data: { test2: "Hello Again" } });
````

### Methods

The following methods are available on the `dataLayer` object:
* all methods of the native javascript Array
* `dataLayer.push()` to add items to the Data Layer
* `dataLayer.getState()` to retrieve the Data Layer state

The methods are described below in more details.

It is important to know that there is a difference between all the native javascript Array methods, which includes `dataLayer.push()`, which are available and can be used even before the Data Layer script has initialized, and between `dataLayer.getState()`, which can only be used after the script has initialized. It is therefore recommended to use the `getState` method only from within an event handler where it is clear that the Data Layer is initialized (see section "Item Type: ListenerOnConfig").

#### push Method

JSDoc:
```javascript
/**
 * Adds items to the Data Layer.
 * 
 * @param {...ItemConfig} var_args The items to add to the Data Layer.
 * @returns {Number} The length of the Data Layer array after adding the items.
 */
dataLayer.push(var_args)
```

This method augments the native `Array.prototype.push()` method, making it possible for data providers to add items to the array before the Data Layer script has loaded, but making the processing immediate of what data providers add after the script has loaded.

This method only accepts the following types of items, which are described in more details in the below sections:
* `ItemConfig`: generic item type that can be any of the below sub-types.
* `DataConfig`: type used for updating the Data Layer state.
* `EventConfig`: type used for triggering an event and optionally update the state.
* `ListenerOnConfig`: type used for registering a handler to a specific event.
* `ListenerOffConfig`: type used for unregistering a handler.

If an item does not have a valid type, an error is logged, and this item is removed from the array stack.

Example: add an event to the Data Layer with `data` to add to the state:
```javascript
dataLayer.push({
  "event": "user loaded",
  "data": {
    "user": {
      "userId": "1234ABCD",
      "userName": "Joe Bloggs"
    }
  }
});
```

Example output for the `dataLayer` array:
```json
[
  {
    "data": {
      "component": {
        "image": {
          "image1": {
            "id": "/content/mysite/en/home/jcr:content/root/image1",
            "title": "Ocean"
          }
        }
      }
    }
  },
  {
    "event": "viewed",
    "info": {
      "id": "/content/mysite/en/home/jcr:content/root/image1"
    }
  },
  {
    "event": "user loaded",
    "data": {
      "user": {
        "userId": "1234ABCD",
        "userName": "Joe Bloggs"
      }
    }
  }
]
```

#### getState Method

JSDoc:
```javascript
/**
 * Returns the Data Layer state.
 *
 * @returns {Object} The state object.
 */
dataLayer.getState()
```

There is no constraint on the structure of the Data Layer state: the application is responsible for its internal structure.
It is recommended to follow the structure defined by the [W3C CEDDL specification](https://www.w3.org/2013/12/ceddl-201312.pdf) and if necessary to add its own custom categories:
```json
{
  "page": {},
  "user": {},
  "product": [],
  "cart": {},
  "component": {},
  "<custom>": {}
}
```

Example output for `dataLayer.getState()`:
```json
{
  "page": {
    "pageInfo": {
      "pageId": "1234ABCD"
    }
  },
  "user": {
    "profile": {
      "profileInfo": {
        "profileId": "1234ABCD",
        "userName": "Joe Bloggs"
      }
    }
  },
  "component": {
    "image": {
      "image1": {
        "id": "/content/mysite/en/home/jcr:content/root/image1",
        "title": "Ocean"
      }
    }
  }
}
```

Example: retrieve the page and user names stored in the state:
```javascript
dataLayer.getState().page.pageName; 
dataLayer.getState().user.userName;
```

### Available Events

The Data Layer triggers and enables listening to the following events:
* `datalayer:ready`: triggered when the Data Layer script has finished initialization.
* `datalayer:change`: triggered for any change pushed to the Data Layer.
* `datalayer:event`: triggered for any event pushed to the Data Layer.
* `<custom>`: triggered for custom events pushed to the Data Layer.

Example of custom events:
* "page loaded"
* "user loaded"
* "clicked" (e.g. a link, carousel, accordion, ...)
* "viewed" (e.g. an image)

### Data Layer Item Types

The Data Layer manages the following types of items, described in more details in the below sections:

`ItemConfig`, `DataConfig`, `EventConfig`, `ListenerOnConfig`, `ListenerOffConfig`

#### Item Type: DataConfig

An item of type `DataConfig` is an object that only has the following key:
* `data`: the data to be updated in the state

JSDoc:
```javascript
/**
 * @typedef {Object} DataConfig
 * @property {Object} data Data to be updated in the state.
 */
```

Example: store data into the Data Layer:
```javascript
dataLayer.push({
    "data": {
        "component": {
            "image": {
                "image1": {
                    "id": "/content/mysite/en/home/jcr:content/root/image1",
                    "title": "Ocean"
                }
            }
        }
    }
});
```

Example: remove data from the Data Layer by using `undefined` as the object value:
```javascript
dataLayer.push({
  "data": {
    "component": {
      "image": {
        "image1": undefined
      }
    }
  }
});
```

#### Item Type: EventConfig

An item of type `EventConfig` is an object that has the following keys:
* `name`: name of the event
* `info` (optional): additional information to pass to the event handler
* `data` (optional): data to be updated in the state

JSDoc:
```javascript
/**
 * @typedef {Object} EventConfig
 * @property {String} name Name of the event.
 * @property {Object} [info] Additional information to pass to the event handler.
 * @property {DataConfig.data} [data] Data to be updated in the state.
 */
```

Example: add an event to the Data Layer:
```javascript
dataLayer.push({
  "event": "page loaded"
});
```

Example: add an event to the Data Layer with an `info` payload, that is passed along to registered event listeners:
```javascript
dataLayer.push({
  "event": "viewed",
  "info": {
    "id": "/content/mysite/en/home/jcr:content/root/image1"
  }
});
```

Example: add an event to the Data Layer with `data` to add to the state:
```javascript
dataLayer.push({
  "event": "user loaded",
  "data": {
    "user": {
      "userId": "1234ABCD",
      "userName": "Joe Bloggs"
    }
  }
});
```

#### Item Type: ListenerOnConfig

An item of type `ListenerOnConfig` is an object that has the following keys:
* `on`: name of the event to bind to
* `selector` (optional): object key in the state to bind to
* `scope` (optional): scope of the listener. Possible values are:
    * `all`: the handler is triggered for all events (past and future)
    * `past`: the handler is triggered for past events
    * `future`: (default) the handler is triggered for future events
* `handler`: handler to execute when the bound event is triggered

JSDoc:
```javascript
/**
 * @typedef  {Object} ListenerOnConfig
 * @property {String} on Name of the event to bind to.
 * @property {String} [selector] Object key in the state to bind to.
 * @property {ListenerScope} [scope] Scope of the listener.
 * @property {Function} handler Handler to execute when the bound event is triggered.
 */
```

Example: register a listener on a `datalayer:change` event. Triggered for any state change in the Data Layer:
```javascript
dataLayer.push({
  "on": "datalayer:change",
  "handler": function(event) { 
      // the pushed data that caused a change
      console.log(event.data)
      // the data layer state
      console.log(dataLayer.getState())
  } 
});
```

Example: register a listener on a `datalayer:change` event with selector and scope provided:
```javascript
dataLayer.push({
  "on": "datalayer:change",
  "selector": "component.image",
  "scope": "all",
  "handler": function(event) {
      // the pushed data that caused a change
      console.log(event.data)
      // the data layer state
      console.log(dataLayer.getState())
  } 
});
```

Example: register a listener on a `datalayer:event` event. Triggered for all events pushed to the Data Layer:
```javascript
dataLayer.push({
  "on": "datalayer:event",
  "handler": function(event) {
    // the event name
    console.log(event.name)
    // the event info payload
    console.log(event.info)
  } 
});
```

Example: register a listener on a custom `viewed` event:
```javascript
dataLayer.push({
  "on": "viewed",
  "handler": function(event) {
    // the event name
    console.log(event.name)
    // the event info payload
    console.log(event.info)
  } 
});
```

#### Item Type: ListenerOffConfig

An item of type `ListenerOffConfig` is an object that has the following keys:
* `off`: name of the event to unbind
* `handler`: handler for a previously attached event to unbind

JSDoc:
```javascript
/**
 * @typedef  {Object} ListenerOffConfig
 * @property {String} off Name of the event to unbind.
 * @property {Function} [handler] Handler for a previously attached event to unbind.
 */
```

Example: unregister all listeners for the `datalayer:change` event:
```javascript
dataLayer.push({
  "off": "datalayer:change"
});
```

Example: unregister a specific listener for the `datalayer:change` event:
```javascript
dataLayer.push({
  "off": "datalayer:change",
  "handler": myHandlerFunction
});
```

#### Item Type: ItemConfig

The `ItemConfig` type is a generic type that can be one of the following sub-types:

`DataConfig`, `EventConfig`, `ListenerOnConfig`, `ListenerOffConfig`

JSDoc:
```javascript
/**
 * @typedef {DataConfig | EventConfig | ListenerOnConfig | ListenerOffConfig} ItemConfig
 */
```