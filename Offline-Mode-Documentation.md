Local Storage and the Service Worker are two key components for implementing offline mode on a web page.

## With Local Storage
![image](https://github.com/SoftDevIII/isc-03-hermes/assets/100800696/0a4f1a23-afed-427d-8bf6-cde1f53c276f)

It is a browser API that allows to store data persistently in the web browser. It provides simple storage space in key-value pairs and has a storage capacity of about 5 MB. It is used to store data on the client side, which means that the data stored in the Local Storage will be available even after the user closes the browser and revisits the web page.

Allows data to be stored persistently on the user's device. It is commonly used to store information locally, such as user preferences, configuration data and cache data.

**Implementation of Local Storage:**
1. Import the local storage API:
`import React from 'react';`

2. Define a function to store the metadata of the downloaded map:
`function saveMapMetadata(metadata: MapMetadata): void {
  const serializedMetadata = JSON.stringify(metadata);
  localStorage.setItem('mapMetadata', serializedMetadata);
}`

3. Define a function to obtain the metadata of the downloaded map:
`function getMapMetadata(): MapMetadata | null {
  const serializedMetadata = localStorage.getItem('mapMetadata');
  if (serializedMetadata) {
    return JSON.parse(serializedMetadata);
  }
  return null;
}`

4. Define an interface for the map metadata:
`interface MapMetadata {
  region: string;
  downloadedAt: string;
  fileSize: string;
}`

## With Service Worker
![image](https://github.com/SoftDevIII/isc-03-hermes/assets/100800696/76de235c-561c-4c1e-b41b-a1f592f62148)

It is a script that runs in the background and allows intercepting and managing network requests from the web page. The Service Worker is used to cache map resources and enable offline mode.

**Implementation of Service Worker:**
1. Create a service-worker.ts file to define the Service Worker:
`self.addEventListener('install', (event: ExtendableEvent) => {
  event.waitUntil(
    caches.open('map-cache').then((cache: Cache) => {
      return cache.addAll([
        '/map-resource-1.jpg',
        '/map-resource-2.js',
        '/map-resource-3.css'
        // Add here the map resources you want to cache
      ]);
    })
  );
});

self.addEventListener('fetch', (event: FetchEvent) => {
  event.respondWith(
    caches.match(event.request).then((response: Response | undefined) => {
      return response || fetch(event.request).then((fetchResponse: Response) => {
        return caches.open('map-cache').then((cache: Cache) => {
          cache.put(event.request, fetchResponse.clone());
          return fetchResponse;
        });
      });
    })
  );
});`

2. Register the Service Worker in your main file:
`if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/service-worker.js')
      .then((registration: ServiceWorkerRegistration) => {
        console.log('Service Worker successfully registered:', registration);
      })
      .catch((error: Error) => {
        console.log('Error when registering Service Worker:', error);
      });
  });
}`