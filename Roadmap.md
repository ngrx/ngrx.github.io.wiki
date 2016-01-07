Basic roadmap / strategy:

### Strategy
Provide a suite of lightweight, interoperable, reactive services and components for Angular2. Services should be usable in isolation, but work together seamlessly. Embrace reactive principles. Everything is a stream.


### In Progress
- [Store](https://github.com/ngrx/store) - in-memory state management inspired by [redux](redux.js.org)
- [DB](https://github.com/ngrx/db) - persistent database for offline and cache use powered by [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

### Planned
- API - Http / RESTful API client built on top of ng2's Http
- Resiliency - Http extensions for errors / poor networking / offline 
- Realtime - Socket client (Websocket, Engine/Socket.io, Firebase, Pusher, ???)
- Model - high level service on top of Store / DB / API / Realtime
- ServiceWorker - Offline / insta-boot functionality

### Potential
- Scroller - high performance virtual scrolling like iOS's [UITableView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableView_Class/)
- Sync - based on Service Worker + [Background Sync proposal](https://github.com/WICG/BackgroundSync/blob/master/explainer.md)
- Identity - identity/auth management (may be rolled into API?)
- Config - user preference / settings / etc
- Router - unlikely but possible replacement for UI-Router