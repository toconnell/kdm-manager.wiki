Initialized user assets (e.g. settlement and survivor objects) have a method called `log_event()` that allows them to "insert" a line into the settlement's Event Log at any time.

# Paramater-based logging

The _log_event()_ method accepts keyword arguments and uses them to compose a human-readable "sentence". The method supports the following kwargs:

* agent - who (or what) is doing the logging
* action - the "verb" of the log line
* key - the attribute of the asset being updated/changed/created/etc.
* value - the new or incoming data
* event_type - the nature of the event

Of those, `action`, `key` and `value` are the most important: if they are specified, the API will create a coherent/readable sentence in the Event Log.

## The `action` parameter

This parameter is optional†, but highly-recommended. 

This should be a string that represents the what is happening in the event and will drive the "verb" of the log line.

To create a log line such as, "demo@kdm-manager.com added 'Lantern Hoard' to Settlement Locations", you would use the action value, "add", e.g. `action='add'`.

This `action` will ultimately drive not only the verb of your event, but also the preposition of it. In the example:

> demo@kdm-manager.com __**added**__ 'Lantern Hoard' __**to**__ Settlement Locations

The preposition "to" is determined by the `action` value "added".

Incoming `action` strings are processed through a helper method, `utils.action_keyword()`, which basically is a translation table that converts a string into a verb/preposition tuple:

```
    if kw in ['add','added','adds']:                
        output = ("added", "to")
    elif kw in ['rm','remove']:
        ...
```

The `utils.action_keyword()` method is case-insensitive.

> † If the `action` kwarg is not defined, the `Models.log_event()` method will try to "guess" it by using `inspect.currentframe()` to get the caller method and parse it. This mostly works, except when it doesn't, if you take my meaning. Best to avoid potential silliness and just specify an `action`.

## The `key` parameter

## The `value` parameter

## No parameters

Finally, though this is not recommended, the method also supports a "no parameters" call, e.g. `self.log_event()`. In this case, a generic/vanilla message will be recorded, e.g. "demo@kdm-manager.com updated the Settlement.".


# Legacy, string-based logging
For legacy purposes, this method supports simplistic, string-based logging:

`self.log_event('Description of a Settlement event!')`

In such cases, the first parameter should be a string that is intended to be entered directly into the settlement's Event Log.

**Important!** This is not the preferred way to do settlement Event Logging and should not be used.

