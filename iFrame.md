# iFrame

## Usage
You can use an iFrame to embed any public or unlisted map on your website. To do so, create an iFrame and set the source to `https://app.cartes.io/maps/{your-map-id}/embed?type=map`.

### Demo map code
To embed the demo map for example, you'd use the following code.

```html
<iframe src="https://app.cartes.io/maps/048eebe4-8dac-46e2-a947-50b6b8062fec/embed?type=map"
  width="100%"
  height="400"
  frameborder="0"></iframe>
```

## postMessage events
You can listen to postMessage events emitted when embedding the app (app.cartes.io) using iFrames. Each event is an object, containing type (see below), and the data.

Read more about using postMessage here: https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage.

### created_map
Emitted when a map is created. The `map` object will be available in the `data` key.

### updated_map
Emitted when the map settings are updated. The `map` object will be available in the `data` key.

### deleted_map
Emitted when the map is deleted. The `marker` object will be available in the `data` key.

### created_marker
Emitted when a marker is created. The `marker` object will be available in the `data` key.

### deleted_marker
Emitted when a marker is deleted. The `marker` object will be available in the `data` key.