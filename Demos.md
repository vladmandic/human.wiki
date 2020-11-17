## Demos

Demos are included in `/demo`:

<br>

**Browser**:
- `index.html`: Full demo using Browser with ESM module, includes selectable backends and webworkers  

*You can run browser demo either live from git pages, by serving demo folder from your web server or use  
included micro http2 server with source file monitoring and dynamic rebuild*

<br>

### Changing Demo Target

Demo in `demo/index.html` loads `dist/demo-browser-index.js` which is built from sources in `demo`, starting with `demo/browser`  
This bundled version is needed since mobile browsers (e.g. Chrome on Android) do not support native modules loading yet  

If your target is desktop, alternatively you can load `demo/browser.js` directly and skip requirement to rebuild demo from sources every time  

<br>

### Demo Options

Demo implements several ways to use `Human` library,  
all configurable in `browse.js:ui` configuration object and in the UI itself: 

- `ui.buffered`: run detection and screen refresh in a sequence or as separate buffered functions
- `ui.bufferedFPSTarget`: when using buffered execution this target fps for screen refresh
- `ui.useWorker`: run processing in main thread or dedicated web worker thread
- `ui.crop`: resize camera input to fit screen or run at native resolution
- `ui.facing`: use front or back camera if device has multiple cameras
- `ui.modelsPreload`: pre-load all enabled models on page load
- `ui.modelsWarmup`: warmup all loaded models on page load
- `ui.useDepth`: draw points and polygons with different shade depending on detected Z-axis depth
- `ui.drawBoxes`: draw bounding boxes around detected objects (e.g. face)
- `ui.drawPoints`: draw each deteced point as point cloud
- `ui.drawPolygons`: connect detected points with polygons
- `ui.fillPolygons`: fill drawn polygons

<br>

### Dev Server

To use dev server, you must have an SSL certificate since browsers enforce *https* for webcam access  

You can use a provided ones self-signed certificate or configure your own  

Self-signed test certificate was generated using:
```shell
openssl req -x509 -newkey rsa:4096 -nodes -keyout https.key -out https.crt -days 365 -subj "/C=US/ST=Florida/L=Miami/O=@vladmandic"
```

If you want to use your own certificate, edit `server/dev.js`:
```js
const options = {
  key: fs.readFileSync('server/https.key'),
  cert: fs.readFileSync('server/https.crt'),
};
```

Once SSL certificates have been provided (defalt test certificate or your own), simply run  
```shell
npm run dev
```  
On first start, it will install all development dependencies required to rebuild `Human` library  

By default, web server will run on port `8000` which is configurable in `server/dev.js:options.port`  

```log
> @vladmandic/human@0.9.2 dev /home/vlado/dev/human
> npm install && node server/dev.js

audited 323 packages in 2.438s
found 0 vulnerabilities

2020-11-16 23:50:46 INFO:  @vladmandic/human version 0.9.2
2020-11-16 23:50:46 INFO:  User: vlado Platform: linux Arch: x64 Node: v15.0.1
2020-11-16 23:50:46 INFO:  Build: file startup all
2020-11-16 23:50:46 STATE:  HTTP2 server listening: 8000
2020-11-16 23:50:46 STATE:  Monitoring: [ 'package.json', 'config.js', 'demo', 'src', [length]: 4 ]
2020-11-16 23:50:47 STATE:  Build complete: iifeBundle
2020-11-16 23:50:47 STATE:  Build complete: esmBundle
2020-11-16 23:50:47 STATE:  Build complete: esmNoBundle
2020-11-16 23:50:48 STATE:  Build complete: nodeBundle
2020-11-16 23:50:48 STATE:  Build complete: nodeNoBundle
2020-11-16 23:50:49 STATE:  Build complete: demo
2020-11-16 23:51:34 DATA:  GET/2.0 200 text/html 5050 / ::ffff:192.168.0.200
2020-11-16 23:51:34 DATA:  GET/2.0 200 text/javascript 1978411 /dist/demo-browser-index.js ::ffff:192.168.0.200
2020-11-16 23:51:34 DATA:  GET/2.0 200 image/jpg 155876 /assets/sample-me.jpg ::ffff:192.168.0.200
...
```
<br>

**NodeJS**:
- `node.js`: Demo using NodeJS with CommonJS module  
  This is a very simple demo as althought `Human` library is compatible with NodeJS execution  
  and is able to load images and models from local filesystem,  
