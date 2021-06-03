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
2021-06-03 09:31:42 INFO:  @vladmandic/human version 2.0.0
2021-06-03 09:31:42 INFO:  User: vlado Platform: linux Arch: x64 Node: v16.0.0
2021-06-03 09:31:42 STATE: Application log: /home/vlado/dev/human/server/build.log
2021-06-03 09:31:42 INFO:  Toolchain: tfjs: 3.6.0 esbuild 0.12.5; typescript 4.2.4; typedoc: 0.20.36 eslint: 7.27.0
2021-06-03 09:31:42 INFO:  Build: file startup all type: production config: { minifyWhitespace: true, minifyIdentifiers: true, minifySyntax: true }
2021-06-03 09:31:42 STATE: Build for: node type: tfjs: { imports: 1, importBytes: 102, outputBytes: 1292, outputFiles: 'dist/tfjs.esm.js' }
2021-06-03 09:31:42 STATE: Build for: node type: node: { imports: 40, importBytes: 420707, outputBytes: 371671, outputFiles: 'dist/human.node.js' }
2021-06-03 09:31:42 STATE: Build for: nodeGPU type: tfjs: { imports: 1, importBytes: 110, outputBytes: 1300, outputFiles: 'dist/tfjs.esm.js' }
2021-06-03 09:31:42 STATE: Build for: nodeGPU type: node: { imports: 40, importBytes: 420715, outputBytes: 371675, outputFiles: 'dist/human.node-gpu.js' }
2021-06-03 09:31:42 STATE: Build for: nodeWASM type: tfjs: { imports: 1, importBytes: 149, outputBytes: 1367, outputFiles: 'dist/tfjs.esm.js' }
2021-06-03 09:31:42 STATE: Build for: nodeWASM type: node: { imports: 40, importBytes: 420782, outputBytes: 371747, outputFiles: 'dist/human.node-wasm.js' }
2021-06-03 09:31:42 STATE: Build for: browserNoBundle type: tfjs: { imports: 1, importBytes: 2478, outputBytes: 1394, outputFiles: 'dist/tfjs.esm.js' }
2021-06-03 09:31:42 STATE: Build for: browserNoBundle type: esm: { imports: 40, importBytes: 420809, outputBytes: 244956, outputFiles: 'dist/human.esm-nobundle.js' }
2021-06-03 09:31:43 STATE: Build for: browserBundle type: tfjs: { modules: 1274, moduleBytes: 4114813, imports: 7, importBytes: 2478, outputBytes: 1111418, outputFiles: 'dist/tfjs.esm.js' }
2021-06-03 09:31:43 STATE: Build for: browserBundle type: iife: { imports: 40, importBytes: 1530833, outputBytes: 1352725, outputFiles: 'dist/human.js' }
2021-06-03 09:31:44 STATE: Build for: browserBundle type: esm: { imports: 40, importBytes: 1530833, outputBytes: 1352717, outputFiles: 'dist/human.esm.js' }
2021-06-03 09:31:44 INFO:  Running Linter: [ 'server/', 'demo/', 'src/', 'test/', [length]: 4 ]
2021-06-03 09:32:09 INFO:  Linter complete: files: 67 errors: 0 warnings: 0
2021-06-03 09:32:09 INFO:  Generate types: [ 'src/human.ts', [length]: 1 ]
2021-06-03 09:32:14 INFO:  Update Change log: [ '/home/vlado/dev/human/CHANGELOG.md', [length]: 1 ]
2021-06-03 09:32:14 INFO:  Generate TypeDocs: [ 'src/human.ts', [length]: 1 ]
2021-06-03 09:32:32 INFO:  Documentation generated at /home/vlado/dev/human/typedoc 1
```

<br>

## Dependencies

Only project depdendency is [@tensorflow/tfjs](https://github.com/tensorflow/tfjs)  
Development dependencies are:

- [esbuild](https://github.com/evanw/esbuild) used to compile TS sources and generate dist bundles
- [eslint](https://github.com/eslint) used for code linting
- [typescript](https://www.typescriptlang.org/) used to generate typings
- [typedoc](https://typedoc.org/) used to generate API specifications
