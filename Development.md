If you want to participate in the development of Tabs Aside or create your own version or just build Tabs Aside from the source code please follow these instructions:

### Requirements
Tabs Aside is written in [TypeScript](https://www.typescriptlang.org/) and therefore requires a build step.
To build Tabs Aside [Node.js](https://nodejs.org) has to be installed on your machine.

If you have not done this already clone the repository:
```sh
> git clone git@github.com:tim-we/tabs-aside.git
```

**(!) Switch to the `typescript` branch.** This is the current development branch and will be merged into the `master` with the release of v3.

### Install dependencies

Assuming you are in the Tabs Aside root directory (where `package.json` is located):
```sh
> npm install
```
### Build
```sh
> npm run build
```
This will populate the `dist/js` folder with JavaScript (.js) files.
If there are problems with Webpack or TypeScript (tsc) try installing them globally:
`npm install webpack -g` and `npm install typescript -g`

There is currently a problem with `firefox-webext-browser` which will cause the build to fail. 
There is a temporary fix [here](https://gist.github.com/tim-we/a3f6750fce595343ab786bc149af087e) until [this PR](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/28369) is accepted.

### Run the extension in Firefox
It is recommended not use your main Firefox profile for development. Instead you could use [Firefox Developer Edition](https://www.mozilla.org/en-US/firefox/developer/) or another profile (go to `about:profiles`).

Go to `about:debugging` and click `Load Temporary Add-on` and select `dist/manifest.json`.

### Pack the extension
To pack the extension into a single file that could be submitted to the addon store run:
```sh
> npm run firefox
```
This will create a `tabs_aside_-{version}.zip` file in the `releases/` folder.