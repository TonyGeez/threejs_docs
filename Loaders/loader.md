# Loader

Abstract base class for loaders.

Constructs a new loader.

The loading manager.

The crossOrigin string to implement CORS for loading the url from a
different domain that allows CORS.

Default is 'anonymous'.

The loading manager.

Default is DefaultLoadingManager.

The base path from which the asset will be loaded.

The request header
used in HTTP request.

The base path from which additional resources like textures will be loaded.

Whether the XMLHttpRequest uses credentials.

Default is false.

The default material name that is used by loaders
when creating materials for loaded 3D objects.

Note: Not all loaders might honor this setting.

Default is '__DEFAULT'.

This method can be implemented in loaders for aborting ongoing requests.

This method needs to be implemented by all concrete loaders. It holds the
logic for loading assets from the backend.

The path/URL of the file to be loaded.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

A async version of Loader#load.

The path/URL of the file to be loaded.

Executed while the loading is in progress.

This method needs to be implemented by all concrete loaders. It holds the
logic for parsing the asset into three.js entities.

The data to parse.

Sets the crossOrigin String to implement CORS for loading the URL
from a different domain that allows CORS.

The crossOrigin value.

Sets the base path for the asset.

The base path.

Sets the given request header.

A request header
for configuring the HTTP request.

Sets the base path for dependent resources like textures.

The resource path.

Whether the XMLHttpRequest uses credentials such as cookies, authorization
headers or TLS client certificates, see XMLHttpRequest.withCredentials.

Note: This setting has no effect if you are loading files locally or from the same domain.

The withCredentials value.

src/loaders/Loader.js

