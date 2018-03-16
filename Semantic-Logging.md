Initialized user assets (e.g. settlement and survivor objects) have a method called `log_event()` that allows them to "insert" a line into the settlement's Event Log at any time.

# Paramater-based logging

The _log_event()_ method accepts keyword arguments and uses them to compose a human-readable "sentence". The method supports the following kwargs:

* agent - who (or what) is doing the logging
* action - the "verb" of the log line
* key - the attribute of the asset being updated/changed/created/etc.
* value - the new or incoming data
* event_type - the nature of the event

Of those, `action`, `key` and `value` are the most important: if they are specified, the API will create a coherent/readable sentence in the Event Log.

## `action` kwarg

## No parameters

Finally, though this is not recommended, the method also supports a "no parameters" call, e.g. `self.log_event()`. In this case, a generic/vanilla message will be recorded, e.g. "demo@kdm-manager.com updated the Settlement.".


# Legacy, string-based logging
For legacy purposes, this method supports simplistic, string-based logging:

`self.log_event('Description of a Settlement event!')`

In such cases, the first parameter should be a string that is intended to be entered directly into the settlement's Event Log.

**Important!** This is not the preferred way to do settlement Event Logging and should not be used.

