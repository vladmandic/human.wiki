# Build Process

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
Production version of the library is fully minified while dev version runs without code minification for easier debugging  

Production build runs following operations:

1. Compile TypeScript
2. Create dist minified bundles
3. Run Linter
4. Create TS typings
5. Create TypeDoc API specification

Dev build runs following operations:

1. Compile TypeScript
2. Create dist non-minified bundles

<br>

## Build

Production build is started by running `npm run build`

```log
> @vladmandic/human@2.0.0 build /home/vlado/dev/human
> node server/build.js
```

```js
2021-06-05 12:47:18 INFO:  @vladmandic/human version 2.0.0
2021-06-05 12:47:18 INFO:  User: vlado Platform: linux Arch: x64 Node: v16.0.0
2021-06-05 12:47:18 STATE: Application log: /home/vlado/dev/human/server/build.log
2021-06-05 12:47:18 INFO:  Toolchain: tfjs: 3.7.0 esbuild 0.12.6; typescript 4.2.4; typedoc: 0.20.36 eslint: 7.27.0
2021-06-05 12:47:18 INFO:  Build: file startup all type: production config: { minifyWhitespace: true, minifyIdentifiers: true, minifySyntax: true }
2021-06-05 12:47:18 STATE:  target: node type: tfjs: { imports: 1, importBytes: 102, outputBytes: 1298, outputFiles: 'dist/tfjs.esm.js' }
2021-06-05 12:47:18 STATE:  target: node type: node: { imports: 41, importBytes: 429855, outputBytes: 375893, outputFiles: 'dist/human.node.js' }
2021-06-05 12:47:18 STATE:  target: nodeGPU type: tfjs: { imports: 1, importBytes: 110, outputBytes: 1306, outputFiles: 'dist/tfjs.esm.js' }
2021-06-05 12:47:18 STATE:  target: nodeGPU type: node: { imports: 41, importBytes: 429863, outputBytes: 375897, outputFiles: 'dist/human.node-gpu.js' }
2021-06-05 12:47:18 STATE:  target: nodeWASM type: tfjs: { imports: 1, importBytes: 149, outputBytes: 1373, outputFiles: 'dist/tfjs.esm.js' }
2021-06-05 12:47:18 STATE:  target: nodeWASM type: node: { imports: 41, importBytes: 429930, outputBytes: 375969, outputFiles: 'dist/human.node-wasm.js' }
2021-06-05 12:47:18 STATE:  target: browserNoBundle type: tfjs: { imports: 1, importBytes: 2478, outputBytes: 1400, outputFiles: 'dist/tfjs.esm.js' }
2021-06-05 12:47:18 STATE:  target: browserNoBundle type: esm: { imports: 41, importBytes: 429957, outputBytes: 247750, outputFiles: 'dist/human.esm-nobundle.js' }
2021-06-05 12:47:19 STATE:  target: browserBundle type: tfjs: { modules: 1299, moduleBytes: 4230827, imports: 7, importBytes: 2478, outputBytes: 1140326, outputFiles: 'dist/tfjs.esm.js' }
2021-06-05 12:47:19 STATE:  target: browserBundle type: iife: { imports: 41, importBytes: 1568883, outputBytes: 1383936, outputFiles: 'dist/human.js' }
2021-06-05 12:47:20 STATE:  target: browserBundle type: esm: { imports: 41, importBytes: 1568883, outputBytes: 1383928, outputFiles: 'dist/human.esm.js' }
2021-06-05 12:47:20 INFO:  Running Linter: [ 'server/', 'demo/', 'src/', 'test/', [length]: 4 ]
2021-06-05 12:47:47 INFO:  Linter complete: files: 69 errors: 0 warnings: 0
2021-06-05 12:47:47 INFO:  Generate Typings: [ 'src/human.ts', [length]: 1 ] outDir: [ 'types', [length]: 1 ]
2021-06-05 12:48:06 INFO:  Generate ChangeLog: [ '/home/vlado/dev/human/CHANGELOG.md', [length]: 1 ]
2021-06-05 12:48:06 INFO:  Generate TypeDocs: [ 'src/human.ts', [length]: 1 ] outDir: [ 'typedoc', [length]: 1 ]
```

<br>

## Dependencies

Only project depdendency is [@tensorflow/tfjs](https://github.com/tensorflow/tfjs)  
Development dependencies are:

- [esbuild](https://github.com/evanw/esbuild) used to compile TS sources and generate dist bundles
- [eslint](https://github.com/eslint) used for code linting
- [typescript](https://www.typescriptlang.org/) used to generate typings
- [typedoc](https://typedoc.org/) used to generate API specifications
