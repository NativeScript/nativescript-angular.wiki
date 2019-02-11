### Overview

The {N} 5.2 release improves the HMR feature by:

- unifying its lifecycle for all NativeScript flavors (Angular/Js/Ts/Vue),
- applying changes in application styles at runtime,
- no need to manually accept *hot* changes inside the entry module - this already happens automatically.

### Upgrade

- follow the [upgrade instructions](https://docs.nativescript.org/releases/upgrade-instructions),
- make sure the project refers to `tns-core-modules@5.2.0` dependency and `nativescript-dev-webpack@0.20.0` devDependency,
- update the `webpack.config.js` file by executing the `./node_modules/.bin/update-ns-webpack --configs --deps` command,
- remove the code to accept *hot* changes inside the entry module descibed [here](https://github.com/NativeScript/nativescript-angular/wiki/HMR).

### What happened to the code snippet to accept *hot* changes?

[This](https://github.com/NativeScript/nativescript-angular/wiki/HMR) wiki page guides you how to enable HMR in NativeScript Angular projects for versions 5.0 and 5.1. There you had to add a code snippet that accepts the *hot* changes inside the entry module.

**Well, this is no more!**

The snippet is automatically added to the entry module while bundling by the `nativescript-dev-webpack` plugin. Therefore, you could safely **remove** the manual accept of *hot* changes. However:
- if you prefer the code to stay, you **have to update it** as described below,
- if you would like to customize the acceptance of *hot* changes (i.e. pass different `options` object), still need to update the source code in the entry module based on the sample below. Then it will take the lead and execute over the auto-generated code.

### How to disable code snippet auto-generation to accept *hot* changes? 

You could disable code snippet to accept *hot* changes auto-generation by commenting out [this](https://github.com/NativeScript/nativescript-dev-webpack/blob/master/templates/webpack.angular.js#L64) line in the `webpack.config.js` file of your NativeScript Angular project.

```
if (hmr) {
    ngCompilerTransformers.push(nsSupportHmrNg); // ---> comment out this line
}
```

### How to manually enable HMR in NativeScript Angular Projects with {N} 5.2

You will have to add code that accepts the *hot* changes inside the entry module (usually `main.ts`). A sample `main.ts` file looks like:

```
import { platformNativeScriptDynamic } from "nativescript-angular/platform";
import { AppOptions } from "nativescript-angular/platform-common";

import { AppModule } from "./app/app.module";

let options: AppOptions = {};

if (module["hot"]) {
    options.hmrOptions = {
        moduleTypeFactory: () => AppModule,
        livesyncCallback: (platformReboot) => {
            setTimeout(platformReboot, 0);
        },
    };

    // Path to your app module.
    // You might have to change it if your module is in a different place.
    module["hot"].accept(["./app/app.module"], () => {
        global["hmrRefresh"]();
    });
}

// Don't forget to pass the options when creating the platform
platformNativeScriptDynamic(options).bootstrapModule(AppModule);
```

Two main things here:
- we set up and pass in `hmrOptions` to the platform `bootstrap` function,
- we accept the *hot* changes bubbled up to the entry module `AppModule`.

> Note: you may have to change the path in this line `module["hot"].accept(["./app/app.module"], () => {` to match the path to your `AppModule`.

### Code Snippet Changes

[Here](https://github.com/NativeScript/ng-ns-hmr/compare/5.1.0...5.2.0#diff-8cfead41d88ad47d44509a8ab0a109ad) is a diff of how the sample `main.ts` file looks in version 5.0/5.1 in comparison with version 5.2:

There are two main changes:
- the `hmrUpdate()` function calls are no more - they are now handled internally,
- an accept `callback` function is needed in order for the application to react to the updates.

The sample [`main.ts`](https://github.com/NativeScript/nativescript-angular/wiki/NativeScript-5.2-HMR-with-Angular#enable-hmr-in-nativescript-angular-projects) for version 5.2 and [`livesync-navigation.ts`](https://github.com/NativeScript/nativescript-angular/wiki/HMR#bonus) files are avilable in
[this gist](https://gist.github.com/vchimev/070882801470d203ca7840b731cb175e).

---

*Do not hesitate to use HMR while developing your applications and let us know any feedback you might have!*
