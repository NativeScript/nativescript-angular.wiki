As you may already know, {N} 5.0 introduced the option to run a project with Hot Module Replacement. [This](https://github.com/NativeScript/nativescript-angular/wiki/HMR) wiki page guides you how to enable HMR in NativeScript Angular projects.

### Overview

This {N} 5.2 release improves the HMR feature by:

- unifying its lifecycle for all NativeScript flavors (Angular/Js/Ts/Vue),
- applying changes in application styles at runtime.

These cause a change in the way to enable HMR in NativeScript Angular projects. Before we look at this, let's upgrade our project and make sure it has the right dependencies' versions.

### Upgrade

- follow the [upgrade instructions](https://docs.nativescript.org/releases/upgrade-instructions),
- make sure the project refers to `tns-core-modules@5.2.0` dependency and `nativescript-dev-webpack@0.20.0` devDependency,
- update the `webpack.config.file` by executing the `./node_modules/.bin/update-ns-webpack --configs --deps` command.

### Enable HMR in NativeScript Angular Projects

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
    }

    // Path to your app module.
    // You might have to change it if your module is in a different place.
    module["hot"].accept(["./app/app.module"], () => {
        // Currently the context is needed only for application style modules.
        const moduleContext = {};
        global["hmrRefresh"](moduleContext);
    });
}

// Don't forget to pass the options when creating the platform
platformNativeScriptDynamic(options).bootstrapModule(AppModule);
```

Two main things here:
- we set up and pass in `hmrOptions` to the platform `bootstrap` function,
- we accept the *hot* changes bubbled up to the entry module `AppModule`.

> Note: you may have to change the path in this line `module["hot"].accept(["./app/app.module"], () => {` to match the path to your `AppModule`.

### Changes

[Here](https://github.com/NativeScript/ng-ns-hmr/compare/5.1.0...5.2.0#diff-8cfead41d88ad47d44509a8ab0a109ad) is a diff of how the sample `main.ts` file looks in version 5.0/5.1 in comparison with version 5.2.

There are two main changes:
- the `hmrUpdate()` function calls are no more,
- an accept `callback` function is needed.

The sample [`main.ts`](https://github.com/NativeScript/nativescript-angular/wiki/NativeScript-5.2-HMR-with-Angular#enable-hmr-in-nativescript-angular-projects) for version 5.2 and [`livesync-navigation.ts`](https://github.com/NativeScript/nativescript-angular/wiki/HMR#bonus) files are avilable in
[this gist](https://gist.github.com/vchimev/070882801470d203ca7840b731cb175e).
