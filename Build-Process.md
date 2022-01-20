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

Build process is written as JavaScript module `@vladmandic/build`  
which uses `build.json` as configuration file which can be modified to change any build parameters  

Build creates a custom `tfjs` bundle to optimize size and avoid unnecessary polyfills  

Production build runs following operations:

1. Compile TypeScript
2. Create dist minified bundles
3. Run Linter
4. Create TypeDoc API specification
5. Compile TS type definitions
6. Create TS type definitions rollup

Dev build runs following operations:

1. Start HTTP/HTTPS web server
2. Compile TypeScript
3. Create dist non-minified bundles
4. Run in file watch mode

<br>

## Build

Production build is started by running `npm run build`

```js
2022-01-20 07:58:35 INFO:  Application: { name: '@vladmandic/human', version: '2.6.1' }
2022-01-20 07:58:35 INFO:  Environment: { profile: 'production', config: '.build.json', package: 'package.json', tsconfig: true, eslintrc: true, git: true }
2022-01-20 07:58:35 INFO:  Toolchain: { build: '0.6.7', esbuild: '0.14.11', typescript: '4.5.4', typedoc: '0.22.11', eslint: '8.7.0' }
2022-01-20 07:58:35 INFO:  Build: { profile: 'production', steps: [ 'clean', 'compile', 'typings', 'typedoc', 'lint', 'changelog' ] }
2022-01-20 07:58:35 STATE: Clean: { locations: [ 'dist/*', 'types/lib/*', 'typedoc/*' ] }
2022-01-20 07:58:35 STATE: Compile: { name: 'tfjs/nodejs/cpu', format: 'cjs', platform: 'node', input: 'tfjs/tf-node.ts', output: 'dist/tfjs.esm.js', files: 1, inputBytes: 102, outputBytes: 1266 }
2022-01-20 07:58:35 STATE: Compile: { name: 'human/nodejs/cpu', format: 'cjs', platform: 'node', input: 'src/human.ts', output: 'dist/human.node.js', files: 64, inputBytes: 563073, outputBytes: 461715 }
2022-01-20 07:58:35 STATE: Compile: { name: 'tfjs/nodejs/gpu', format: 'cjs', platform: 'node', input: 'tfjs/tf-node-gpu.ts', output: 'dist/tfjs.esm.js', files: 1, inputBytes: 110, outputBytes: 1286 }
2022-01-20 07:58:35 STATE: Compile: { name: 'human/nodejs/gpu', format: 'cjs', platform: 'node', input: 'src/human.ts', output: 'dist/human.node-gpu.js', files: 64, inputBytes: 563093, outputBytes: 461731 }
2022-01-20 07:58:35 STATE: Compile: { name: 'tfjs/nodejs/wasm', format: 'cjs', platform: 'node', input: 'tfjs/tf-node-wasm.ts', output: 'dist/tfjs.esm.js', files: 1, inputBytes: 149, outputBytes: 1357 }
2022-01-20 07:58:35 STATE: Compile: { name: 'human/nodejs/wasm', format: 'cjs', platform: 'node', input: 'src/human.ts', output: 'dist/human.node-wasm.js', files: 64, inputBytes: 563164, outputBytes: 461806 }
2022-01-20 07:58:35 STATE: Compile: { name: 'tfjs/browser/version', format: 'esm', platform: 'browser', input: 'tfjs/tf-version.ts', output: 'dist/tfjs.version.js', files: 1, inputBytes: 1063, outputBytes: 1652 }
2022-01-20 07:58:35 STATE: Compile: { name: 'tfjs/browser/esm/nobundle', format: 'esm', platform: 'browser', input: 'tfjs/tf-browser.ts', output: 'dist/tfjs.esm.js', files: 2, inputBytes: 2326, outputBytes: 912 }
2022-01-20 07:58:35 STATE: Compile: { name: 'human/browser/esm/nobundle', format: 'esm', platform: 'browser', input: 'src/human.ts', output: 'dist/human.esm-nobundle.js', files: 64, inputBytes: 562719, outputBytes: 462937 }
2022-01-20 07:58:36 STATE: Compile: { name: 'tfjs/browser/esm/custom', format: 'esm', platform: 'browser', input: 'tfjs/tf-custom.ts', output: 'dist/tfjs.esm.js', files: 1, inputBytes: 110, outputBytes: 2519728 }
2022-01-20 07:58:36 STATE: Compile: { name: 'human/browser/iife/bundle', format: 'iife', platform: 'browser', input: 'src/human.ts', output: 'dist/human.js', files: 64, inputBytes: 3081535, outputBytes: 1633380 }
2022-01-20 07:58:36 STATE: Compile: { name: 'human/browser/esm/bundle', format: 'esm', platform: 'browser', input: 'src/human.ts', output: 'dist/human.esm.js', files: 64, inputBytes: 3081535, outputBytes: 2987541 }
2022-01-20 07:58:46 STATE: Typings: { input: 'src/human.ts', output: 'types/lib', files: 112 }
2022-01-20 07:58:50 STATE: TypeDoc: { input: 'src/human.ts', output: 'typedoc', objects: 69, generated: true }
2022-01-20 07:58:50 STATE: Compile: { name: 'demo/typescript', format: 'esm', platform: 'browser', input: 'demo/typescript/index.ts', output: 'demo/typescript/index.js', files: 1, inputBytes: 5863, outputBytes: 4126 }
2022-01-20 07:58:50 STATE: Compile: { name: 'demo/faceid', format: 'esm', platform: 'browser', input: 'demo/faceid/index.ts', output: 'demo/faceid/index.js', files: 2, inputBytes: 15174, outputBytes: 11794 }
2022-01-20 07:59:09 STATE: Lint: { locations: [ '*.json', 'src/**/*.ts', 'test/**/*.js', 'demo/**/*.js' ], files: 95, errors: 0, warnings: 0 }
2022-01-20 07:59:10 STATE: ChangeLog: { repository: 'https://github.com/vladmandic/human', branch: 'main', output: 'CHANGELOG.md' }
2022-01-20 07:59:10 INFO:  Done...
2022-01-20 07:59:10 STATE: Copy: { input: 'tfjs/tfjs.esm.d.ts' }
2022-01-20 07:59:11 STATE: API-Extractor: { succeeeded: true, errors: 0, warnings: 193 }
2022-01-20 07:59:11 STATE: Copy: { input: 'types/human.d.ts' }
2022-01-20 07:59:11 INFO:  Human Build complete...
```

<br>

## Dependencies

Only project depdendency is [@tensorflow/tfjs](https://github.com/tensorflow/tfjs)  
Development dependencies are:

- [esbuild](https://github.com/evanw/esbuild) used to compile TS sources and generate dist bundles
- [eslint](https://github.com/eslint) used for code linting
- [typescript](https://www.typescriptlang.org/) used to generate typings
- [typedoc](https://typedoc.org/) used to generate API specifications

Development build is started by running `npm run dev`

