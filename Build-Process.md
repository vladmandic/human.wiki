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
4. Create TS typings
5. Create TypeDoc API specification

Dev build runs following operations:

1. Start HTTP/HTTPS web server
2. Compile TypeScript
3. Create dist non-minified bundles
4. Run in file watch mode

<br>

## Build

Production build is started by running `npm run build`

```js
2021-11-08 07:32:27 INFO:  @vladmandic/human version 2.5.1
2021-11-08 07:32:27 INFO:  User: vlado Platform: linux Arch: x64 Node: v17.0.1
2021-11-08 07:32:27 STATE: Application log: /home/vlado/dev/human/test/build.log
2021-11-08 07:32:27 INFO:  Application: { name: '@vladmandic/human', version: '2.5.1' }
2021-11-08 07:32:27 INFO:  Environment: { profile: 'production', config: '.build.json', package: 'package.json', tsconfig: true, eslintrc: true, git: true }
2021-11-08 07:32:27 INFO:  Toolchain: { build: '0.6.3', esbuild: '0.13.12', typescript: '4.4.4', typedoc: '0.22.8', eslint: '8.2.0' }
2021-11-08 07:32:27 INFO:  Build: { profile: 'production', steps: [ 'clean', 'compile', 'typings', 'typedoc', 'lint', 'changelog' ] }
2021-11-08 07:32:27 STATE: Clean: { locations: [ 'dist/*', 'types/*', 'typedoc/*' ] }
2021-11-08 07:32:27 STATE: Compile: { name: 'tfjs/nodejs/cpu', format: 'cjs', platform: 'node', input: 'tfjs/tf-node.ts', output: 'dist/tfjs.esm.js', files: 1, inputBytes: 102, outputBytes: 1275 }
2021-11-08 07:32:27 STATE: Compile: { name: 'human/nodejs/cpu', format: 'cjs', platform: 'node', input: 'src/human.ts', output: 'dist/human.node.js', files: 56, inputBytes: 522834, outputBytes: 441687 }
2021-11-08 07:32:27 STATE: Compile: { name: 'tfjs/nodejs/gpu', format: 'cjs', platform: 'node', input: 'tfjs/tf-node-gpu.ts', output: 'dist/tfjs.esm.js', files: 1, inputBytes: 110, outputBytes: 1283 }
2021-11-08 07:32:27 STATE: Compile: { name: 'human/nodejs/gpu', format: 'cjs', platform: 'node', input: 'src/human.ts', output: 'dist/human.node-gpu.js', files: 56, inputBytes: 522842, outputBytes: 441691 }
2021-11-08 07:32:27 STATE: Compile: { name: 'tfjs/nodejs/wasm', format: 'cjs', platform: 'node', input: 'tfjs/tf-node-wasm.ts', output: 'dist/tfjs.esm.js', files: 1, inputBytes: 149, outputBytes: 1350 }
2021-11-08 07:32:27 STATE: Compile: { name: 'human/nodejs/wasm', format: 'cjs', platform: 'node', input: 'src/human.ts', output: 'dist/human.node-wasm.js', files: 56, inputBytes: 522909, outputBytes: 441763 }
2021-11-08 07:32:27 STATE: Compile: { name: 'tfjs/browser/version', format: 'esm', platform: 'browser', input: 'tfjs/tf-version.ts', output: 'dist/tfjs.version.js', files: 1, inputBytes: 1063, outputBytes: 1652 }
2021-11-08 07:32:27 STATE: Compile: { name: 'tfjs/browser/esm/nobundle', format: 'esm', platform: 'browser', input: 'tfjs/tf-browser.ts', output: 'dist/tfjs.esm.js', files: 2, inputBytes: 2326, outputBytes: 912 }
2021-11-08 07:32:27 STATE: Compile: { name: 'human/browser/esm/nobundle', format: 'esm', platform: 'browser', input: 'src/human.ts', output: 'dist/human.esm-nobundle.js', files: 56, inputBytes: 522471, outputBytes: 443677 }
2021-11-08 07:32:28 STATE: Compile: { name: 'tfjs/browser/esm/custom', format: 'esm', platform: 'browser', input: 'tfjs/tf-custom.ts', output: 'dist/tfjs.esm.js', files: 2, inputBytes: 2562689, outputBytes: 2497638 }
2021-11-08 07:32:28 STATE: Compile: { name: 'human/browser/iife/bundle', format: 'iife', platform: 'browser', input: 'src/human.ts', output: 'dist/human.js', files: 56, inputBytes: 3019197, outputBytes: 1612758 }
2021-11-08 07:32:29 STATE: Compile: { name: 'human/browser/esm/bundle', format: 'esm', platform: 'browser', input: 'src/human.ts', output: 'dist/human.esm.js', files: 56, inputBytes: 3019197, outputBytes: 2947082 }
2021-11-08 07:32:48 STATE: Typings: { input: 'src/human.ts', output: 'types', files: 49 }
2021-11-08 07:32:54 STATE: TypeDoc: { input: 'src/human.ts', output: 'typedoc', objects: 48, generated: true }
2021-11-08 07:32:54 STATE: Compile: { name: 'demo/browser', format: 'esm', platform: 'browser', input: 'demo/typescript/index.ts', output: 'demo/typescript/index.js', files: 1, inputBytes: 5851, outputBytes: 3818 }
2021-11-08 07:33:31 STATE: Lint: { locations: [ '*.json', 'src/**/*.ts', 'test/**/*.js', 'demo/**/*.js' ], files: 90, errors: 0, warnings: 0 }
2021-11-08 07:33:31 STATE: ChangeLog: { repository: 'https://github.com/vladmandic/human', branch: 'main', output: 'CHANGELOG.md' }
2021-11-08 07:33:31 INFO:  Done...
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

