![image](https://github.com/user-attachments/assets/89be9467-60f6-4d42-a68b-bc74a7d4746d)

## Description

This block displays an interactive map. It can display markers, lines, and polygons on the map. These entities can be added, updated, and removed using the emit function or the javascript functions exposed by the block.

We use the open-source Leaflet library to display the map. It is widely used and well-documented. You can find more information about leaflet [here](https://leafletjs.com/).


## Requirements
This block requires the following libraries:
- leaflet (css & js)
- map.js

```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin=""/>
<!-- Leaflet JS - Make sure you put this AFTER Leaflet's CSS -->
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
<script src="/static/lib/map.js"></script>
```	

## Configuration
```js
{
    location: [latitude, longitude], // initial location of the map
    zoom: n, // initial zoom level of the map
    onClick: function(event) {}, // function to call when the map is clicked
    layerOptions: {} // additional options for the initial map layer, see leaflet documentation
}
```

## Functions
Unlike other blocks, the map block exposes functions that can be called from javascript. These functions are:
- `addEventListeners(eventName, callback)`: adds an event listener to the map. The callback function is called when the event with the given name is emitted. see the possible events [here](https://leafletjs.com/reference.html#map-event)

- `drawMarker(coordinates, options)`: draws a marker on the map at the given coordinates.
    - `coordinates`: [latitude, longitude]
    - `options`: [see options here](https://leafletjs.com/reference.html#marker)

- `drawLine(coordinates, options)`: draws a line on the map connecting the given coordinates.
    - `coordinates`: [[latitude, longitude], [latitude, longitude], ...]
    - `options`: [see options here](https://leafletjs.com/reference.html#polyline)

- `drawPolygon(coordinates, options)`: draws a polygon on the map connecting the given coordinates.
    - `coordinates`: [[latitude, longitude], [latitude, longitude], ...]
    - `options`: [see options here](https://leafletjs.com/reference.html#polygon)

- `drawCircle(coordinates, radius, options)`: draws a circle on the map at the given coordinates with the given radius.
    - `coordinates`: [latitude, longitude]
    - `radius`: the radius of the circle in meters
    - `options`: [see options here](https://leafletjs.com/reference.html#circle)

- `addEntity(name, entity)`: adds an entity to the registry, such that the server can interact with it. The entity is identified by the given name.
    - `name`: the name of the entity
    - `entity`: the entity object

- `getEntity(name)`: returns the entity with the given name from the registry.

- `removeEntity(name)`: removes the entity with the given name from the registry.

## Actions
### Draw
Draws a new entity on the map. If an entity with the same name already exists, it will be replaced.

```python
{
    "action": "draw",
    "type": "marker" | "line" | "polygon" | "circle",
    "name": "entity_name",
    "coordinates": [lat, lng] | [[lat, lng], [lat, lng], ...],
    "options": {...}
}
```

### Remove
Removes an entity from the map.

```python
{
    "action": "remove",
    "name": "entity_name"
}
```

### SetEntityPosition
Sets the position of an entity on the map. This action is only available for entities that have a single position, such as markers and circles.

```python
{
    "action": "setEntityPosition",
    "name": "entity_name",
    "coordinates": [lat, lng]
}
```

### SetView
Sets the view of the map to the given coordinates and zoom level.

```python
{
    "action": "setView",
    "coordinates": [lat, lng],
    "zoom": n
}
```

## Example
This example is also available as a demo

```html	
 <div id="map" style="height: 98vh"></div>
<script>
    let map = leaflet("map");
    connect_block(map, "map");
</script>
```

```python
center = [52.221539, 6.893662]

@event('init')  # predefined event, called when the engine starts
def init(context, event):
    context.fire('random', [], delay=1)

@event('random')
def increment(context, data):
    x_offset = random.randint(-20, 20)
    y_offset = random.randint(-20, 20)
    x = center[0] + x_offset / 1000
    y = center[1] + y_offset / 1000
    data.append((x, y))
    emit("map", {
        "action": "draw",
        "type": "marker",
        "name": "mork",
        "coordinates": [x, y],
    })
    emit("map", {
        "action": "draw",
        "type": "circle",
        "name": "cork",
        "options": {
            "fillOpacity": 0.5,
            "radius": 300,
        },	
        "coordinates": center,
    })
    emit("map", {
        "action": "draw",
        "type": "line",
        "name": "lork",
        "options": {
            "color": "red",
            "weight": 5,
        },
        "coordinates": data,
    })
    
    context.fire('random', data, delay=1)
```