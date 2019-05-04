# PWA

> Progressive Web Apps can make the application behave like a native one with availability to work even offline.
> This is achieved via "headless" browser.

### Key features:
- May work offline
- Looks like a reall app on the phone home screen (with favicon)
- May send push notifications
- Works faster
- You may not worry about the environment (phone OS, hardware, etc.)
- HTML 5 API provides wide variety of hardware accessibility
###### Note: Check out this website to see nowadays possibilities: [What Web Can Do Today](https://whatwebcando.today/)
- Highly inspired by Google
- Easy to implement

Here is a nice article about PWA`s > [Progressive Web Apps on iOS are here 🚀 – Maximiliano Firtman – Medium](https://medium.com/@firt/progressive-web-apps-on-ios-are-here-d00430dee3a7)

### 3 most important parts

- HTTPS
- App Manifest
- Service Worker

### App Manifest
Defines favicon, splash screen, app name, etc.
Favicons are to be generated using this tool: [Favicon Generator for all platforms: iOS, Android, PC/Mac...](https://realfavicongenerator.net/)

### Service worker
Service worker is a script which is running by the browser on the background (separate from the webpage). Used for features which do not require user interaction. Such background work does not block the main browser thread (which executes JS).

Allows to:
- Offline experience
- Push notifications
- Background sync

> In PWA service worker acts as a Network Proxy which intercepts all requests made first to the network and checks to see if you really need to communicate with the network by checking the Cache Storage of the browser.

