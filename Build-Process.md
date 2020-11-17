## Build Process

If you want to modify the library and perform a full rebuild:  

*clone repository, install dependencies, check for errors and run full rebuild from which creates bundles from `/src` into `/dist`:*

```shell
git clone https://github.com/vladmandic/human
cd human
npm install # installs all project dependencies
npm run lint
npm run build
```

This will rebuild library itself (all variations) as well as demo  

Build process is written as JavaScript `server/build.js` which can be modified to change any build parameters  
Build creates a custom `tfjs` bundle to optimize size and avoid unnecessary polyfills  

```log
> @vladmandic/human@0.9.4 dev /home/vlado/dev/human
> npm install && node server/dev.js

audited 323 packages in 2.475s
found 0 vulnerabilities

2020-11-17 12:27:57 INFO:  @vladmandic/human version 0.9.4
2020-11-17 12:27:57 INFO:  User: vlado Platform: linux Arch: x64 Node: v15.0.1
2020-11-17 12:27:57 INFO:  Build: file startup all target: es2018
2020-11-17 12:27:57 STATE:  HTTP2 server listening: 8000
2020-11-17 12:27:57 STATE:  Monitoring: [ 'package.json', 'config.js', 'demo', 'src', [length]: 4 ]
2020-11-17 12:26:19 STATE:  Build: { modules: 1061, moduleBytes: 3772720, imports: 7, importBytes: 200, outputBytes: 1586281, outputFiles: 'dist/tfjs.esm.js' }
2020-11-17 12:27:57 STATE:  Build: { imports: 35, importBytes: 1987856, outputBytes: 1837720, outputFiles: 'dist/human.js' }
2020-11-17 12:27:58 STATE:  Build: { imports: 35, importBytes: 1987856, outputBytes: 1838222, outputFiles: 'dist/human.esm.js' }
2020-11-17 12:27:58 STATE:  Build: { imports: 35, importBytes: 1987856, outputBytes: 1838231, outputFiles: 'dist/human.esm-nobundle.js' }
2020-11-17 12:27:58 STATE:  Build: { imports: 35, importBytes: 1987856, outputBytes: 1838727, outputFiles: 'dist/human.node.js' }
2020-11-17 12:27:59 STATE:  Build: { imports: 35, importBytes: 1987856, outputBytes: 1838736, outputFiles: 'dist/human.node-nobundle.js' }
2020-11-17 12:27:59 STATE:  Build: { imports: 5, importBytes: 1895176, outputBytes: 1882924, outputFiles: 'dist/demo-browser-index.js' }
```

<br>

Project is written in pure `JavaScript` [ECMAScript version 2020](https://www.ecma-international.org/ecma-262/11.0/index.html)  
Build target is `JavaScript` **EMCAScript version 2018**  

<br>

Only project depdendency is [@tensorflow/tfjs](https://github.com/tensorflow/tfjs)  
Development dependencies are [eslint](https://github.com/eslint) used for code linting and [esbuild](https://github.com/evanw/esbuild) used for IIFE and ESM script bundling  
