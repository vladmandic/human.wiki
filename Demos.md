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

### Dev Server

To use dev server, you must have an SSL certificate since browsers enforce *https* for webcam access  

You can use a provided ones self-signed certificate or configure your own  

Self-signed test certificate was generated using:
```shell
openssl req -x509 -newkey rsa:4096 -nodes -keyout dev-server.key -out dev-server.crt -days 365 -subj "/C=US/ST=Florida/L=Miami/O=@vladmandic"
```

If you want to use your own certificate, edit `dev-server/dev-server.js`:
```js
const options = {
  key: fs.readFileSync('dev-server/dev-server.key'),
  cert: fs.readFileSync('dev-server/dev-server.crt'),
};
```

Once SSL certificates have been provided (defalt test certificate or your own), simply run  
```shell
npm run dev
```  
On first start, it will install all development dependencies required to rebuild `Human` library  

By default, web server will run on port `8000` which is configurable in `dev-server/dev-server.js:options.port`  

```log
> @vladmandic/human@0.7.5 dev /home/vlado/dev/human
> npm install && node --trace-warnings --unhandled-rejections=strict --trace-uncaught --no-deprecation dev-server.js

audited 321 packages in 2.506s
found 0 vulnerabilities

2020-11-06 16:19:09 INFO:  @vladmandic/human version 0.7.5
2020-11-06 16:19:09 INFO:  User: vlado Platform: linux Arch: x64 Node: v15.0.1
2020-11-06 16:19:09 STATE:  HTTP2 server listening: 8000
2020-11-06 16:19:09 STATE:  Monitoring: [ 'package.json', 'config.js', 'demo', 'src', [length]: 4 ]
2020-11-06 16:19:16 DATA:  GET/2.0 200 text/html 4866 / ::ffff:192.168.0.200
2020-11-06 16:19:16 DATA:  GET/2.0 200 text/javascript 1708910 /dist/demo-browser-index.js ::ffff:192.168.0.200
```

### WASM and WebGPU

While `CPU` and `WebGL` backends are included in the bundle, `WASM` and `WebGPU` are not to keep the size at minimum  

If you want to use `WASM` (supported) or `WebGPU` (experimental) backends  
enable loading of required modules in `index.html`:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@2.7.0/dist/tf.es2017.js">
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs-backend-wasm@2.7.0/dist/tf-backend-wasm.es2017.js">
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs-backend-webgpu@0.0.1-alpha.0/dist/tf-webgpu.js">
```

<br>

**NodeJS**:
- `node.js`: Demo using NodeJS with CommonJS module  
  This is a very simple demo as althought `Human` library is compatible with NodeJS execution  
  and is able to load images and models from local filesystem,  
