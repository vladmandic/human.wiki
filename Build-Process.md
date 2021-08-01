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
2021-07-31 20:38:26 INFO:  @vladmandic/human version 2.1.2
2021-07-31 20:38:26 INFO:  User: vlado Platform: linux Arch: x64 Node: v16.5.0
2021-07-31 20:38:26 STATE: Application log: /home/vlado/dev/human/server/build.log
2021-07-31 20:38:26 INFO:  Toolchain:  { tfjs: '3.8.0', esbuild: '0.12.17', typescript: '4.3.5', typedoc: '0.21.5', eslint: '7.32.0' }
2021-07-31 20:38:26 INFO:  Clean: [ 'dist/*', 'types/*', 'typedoc/*', [length]: 3 ]
2021-07-31 20:38:27 INFO:  Build: file startup all type: production config: { minifyWhitespace: true, minifyIdentifiers: true, minifySyntax: true }
2021-07-31 20:38:27 STATE:  target: node type: tfjs: { imports: 1, importBytes: 102, outputBytes: 1303, outputFiles: 'dist/tfjs.esm.js' }
2021-07-31 20:38:27 STATE:  target: node type: node: { imports: 42, importBytes: 435502, outputBytes: 377743, outputFiles: 'dist/human.node.js' }
2021-07-31 20:38:27 STATE:  target: nodeGPU type: tfjs: { imports: 1, importBytes: 110, outputBytes: 1311, outputFiles: 'dist/tfjs.esm.js' }
2021-07-31 20:38:27 STATE:  target: nodeGPU type: node: { imports: 42, importBytes: 435510, outputBytes: 377747, outputFiles: 'dist/human.node-gpu.js' }
2021-07-31 20:38:27 STATE:  target: nodeWASM type: tfjs: { imports: 1, importBytes: 149, outputBytes: 1378, outputFiles: 'dist/tfjs.esm.js' }
2021-07-31 20:38:27 STATE:  target: nodeWASM type: node: { imports: 42, importBytes: 435577, outputBytes: 377819, outputFiles: 'dist/human.node-wasm.js' }
2021-07-31 20:38:27 STATE:  target: browserNoBundle type: tfjs: { imports: 1, importBytes: 2111, outputBytes: 1242, outputFiles: 'dist/tfjs.esm.js' }
2021-07-31 20:38:27 STATE:  target: browserNoBundle type: esm: { imports: 42, importBytes: 435441, outputBytes: 247945, outputFiles: 'dist/human.esm-nobundle.js' }
2021-07-31 20:38:27 STATE:  target: browserBundle type: tfjs: { modules: 1170, moduleBytes: 4145868, imports: 7, importBytes: 2111, outputBytes: 2334701, outputFiles: 'dist/tfjs.esm.js' }
2021-07-31 20:38:28 STATE:  target: browserBundle type: iife: { imports: 42, importBytes: 2768900, outputBytes: 1378408, outputFiles: 'dist/human.js' }
2021-07-31 20:38:28 STATE:  target: browserBundle type: esm: { imports: 42, importBytes: 2768900, outputBytes: 1378400, outputFiles: 'dist/human.esm.js' }
2021-07-31 20:38:28 INFO:  Running Linter: [ 'server/', 'src/', 'tfjs/', 'test/', 'demo/', [length]: 5 ]
2021-07-31 20:38:50 INFO:  Linter complete: files: 75 errors: 0 warnings: 0
2021-07-31 20:38:50 INFO:  Generate ChangeLog: [ '/home/vlado/dev/human/CHANGELOG.md', [length]: 1 ]
2021-07-31 20:38:50 INFO:  Generate Typings: [ 'src/human.ts', [length]: 1 ] outDir: [ 'types', [length]: 1 ]
2021-07-31 20:39:03 INFO:  Generate TypeDocs: [ 'src/human.ts', [length]: 1 ] outDir: [ 'typedoc', [length]: 1 ]
2021-07-31 20:39:16 INFO:  Documentation generated at /home/vlado/dev/human/typedoc 1
```

<br>

## Dependencies

Only project depdendency is [@tensorflow/tfjs](https://github.com/tensorflow/tfjs)  
Development dependencies are:

- [esbuild](https://github.com/evanw/esbuild) used to compile TS sources and generate dist bundles
- [eslint](https://github.com/eslint) used for code linting
- [typescript](https://www.typescriptlang.org/) used to generate typings
- [typedoc](https://typedoc.org/) used to generate API specifications
