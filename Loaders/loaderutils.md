# LoaderUtils

A class with loader utility functions.

Extracts the base URL from the given URL.

The URL to extract the base URL from.

Resolves relative URLs against the given path. Absolute paths, data urls,
and blob URLs will be returned as is. Invalid URLs will return an empty
string.

The URL to resolve.

The base path for relative URLs to be resolved against.

src/loaders/LoaderUtils.js

