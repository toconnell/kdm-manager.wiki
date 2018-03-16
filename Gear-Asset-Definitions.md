# Asset definoition

Gear asset definitions are complex, but are fairly flat.

## Data model

|key|type|note/comment|
|---|---|---|
|`affinities`|dict||
|`accuracy`|int||
|`desc`|str||
|`expansion`|str|Should be the handle of an existing expansion asset definition.|
|`keywords`|list|Value is a list of strings, e.g. `['weapon','melee','bone']`.|
|`name`|str||
|`recipes`|list|Value is a list of dicts, see below.|
|`rules`|list|Value is a list of strings, e.g. `['Sharp','Frail']`.|
|`speed`|int||
|`strength`|int||
|`type`|str|Should be the handle of an existing location asset definition. Will ultimately become the asset's `sub_type` value when serialized (i.e. because `type` will be 'gear').|

## The `affinities` dict

Should only contain one each of the following keys: `top`, `left`, `right` and `bottom`. Each key's value should be an affinity, e.g. 'red', 'blue' or 'green'.

## The `recipe` dict
These dicts basically list requirements. For example:

```
    'bone_pickaxe': {
        'affinities': {'top': 'green'},
        'type': 'bone_smith',
        'name': 'Bone Pickaxe',
        'keywords': ['item','tool','pickaxe','bone'],
        'desc': 'After Hunt phase setup, place the <b>Mineral Gathering</b> event on any hunt space.',
        'recipes': [
            {
                'locations': ['bone_smith'],
                'innovations': ['ammonia'],
                'resource_types': {'bone': 1},
                'resource_handles': {'leather': 1},
            },
        ],
        'speed': 1,
        'accuracy': 8,
        'strength': 2,
    },
```
The `locations` list is a list of Location asset handles and `innovations` is the same (but for Innovations).

`resource_types` is a dict where each key is a resource type handle and how many of that type are required; `resource_handles are the same thing, except it wants existing Resource asset definition handles.
