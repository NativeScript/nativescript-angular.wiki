## Preparation and understanding

Angular 9 with Ivy works with AoT on by default. This means that you will want to use the `--env.aot` flag *always* when developing with NativeScript and Angular 9 *with Ivy enabled*. For example:

```
tns run ios --env.aot 
```

In the future we will auto-enable AoT within `webpack.config.js` all the time to avoid having to add that flag *but* because some projects may still use plugins (NativeScript Angular plugins specifically) which may present issues we are leaving the flag as an explicit option. This allows you to simply disable Ivy if you encounter any Ivy related build issues on your projects in meantime providing you the ability to upgrade more incrementally by using Angular 9 now, just without Ivy if your project needs to. 

You can disable Ivy anytime by adding this to your project's `tsconfig.json` with the following:

```
"compilerOptions": {
  ...your various options, etc.
},
"angularCompilerOptions": {
    "enableIvy": false
}
```

1. Update your `package.json` to have the minimum following `dependencies` and `devDependencies`:

```
"dependencies": {
  "@angular/animations": "~9.1.0",
  "@angular/common": "~9.1.0",
  "@angular/compiler": "~9.1.0",
  "@angular/compiler-cli": "~9.1.0",
  "@angular/core": "~9.1.0",
  "@angular/forms": "~9.1.0",
  "@angular/platform-browser": "~9.1.0",
  "@angular/platform-browser-dynamic": "~9.1.0",
  "@angular/router": "~9.1.0",
  "@nativescript/angular": "^9.0.0",
  "@nativescript/core": "~6.5.0",
  "rxjs": "~6.5.5",
  "typescript": "~3.8.3",
  "zone.js": "^0.10.3"
},
"devDependencies": {
  "@angular/compiler-cli": "~9.1.0",
  "@ngtools/webpack": "~9.1.0",
  "nativescript-dev-webpack": "~1.5.0",
  "typescript": "~3.8.3"
}
```

2. Update your `package.json` to contain the following additional `scripts`:

This will help ensure `ngcc` (Ivy compatibility compiler) will properly cross compile package dependencies for your project configuration when it first prepares the project.

```
"scripts": {
  "ngcc": "ngcc --properties es2015 module main --first-only",
  "postinstall": "npm run ngcc"
}
```

3. Add a new file named `ngcc.config.js` to the root of your project containing at least the following:

This will help cases where various deep level core module imports occur across @nativescript/angular to ignore the warnings in your build output.

```
module.exports = {
  packages: {
    "@nativescript/angular": {
      entryPoints: {
        ".": {
          override: {
            main: "./index.js",
            typings: "./index.d.ts",
          },
          ignoreMissingDependencies: true,
        }
      },
      ignorableDeepImportMatchers: [
        /zone.js\//,
        /tns-core-modules\//,
        /@nativescript\/core\//,
      ]
    }
  }
};
```

4. Adjust your projects `tsconfig.json` to be similar to this (mainly note the `lib` and `files` entries):

```
{
    "compilerOptions": {
        "module": "commonjs",
        "target": "es5",
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true,
        "noEmitHelpers": true,
        "noEmitOnError": true,
        "skipLibCheck": true,
        "lib": [
            "es2017",
            "dom",
            "es6"
        ],
        "baseUrl": ".",
        "paths": {
            "~/*": [
                "app/*"
            ]
        }
    },
    "includes": [
      "references.d.ts"
    ],
    "files": [
      "./app/main.ts"
      // OR this could be (depending on your projects setup [Use one or the other]):
      "./src/main.ts"
    ],
    "exclude": [
        "node_modules",
        "platforms",
        "**/*.aot",
        "e2e"
    ]
}
```

5. Adjust `tsconfig.tns.json` to target `ESNext` module:

```
{
  "extends": "./tsconfig",
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "node"
  }
}
```

6. If you haven't already, update your lazy loaded routing to use `import` syntax, ie:

**BEFORE:**

```
{
  path: 'page-profile',
  component: NSEmptyOutletComponent,
  loadChildren: './features/page-profile/page-profile.module#PageProfileModule'
}
```

**AFTER:**

```
{
  path: 'page-profile',
  component: NSEmptyOutletComponent,
  loadChildren: () => import('./features/page-profile/page-profile.module').then(m => m.PageProfileModule)
}
```


## Tips and Troubleshooting

### Problem 1

```
Warning: Unable to fully load /yourproject/node_modules/nativescript-datetimepicker/index.js for source-map flattening: ENOENT: no such file or directory, open '/yourproject/node_modules/nativescript-datetimepicker/index.js.map'
```

#### Solution

This can happen if a plugin author did not publish sourcemap `.map` files with their plugin. You can just ignore these warnings.

### Problem 2

```
Warning: Entry point '@nativescript/angular' contains deep imports into '/yourproject/node_modules/@nativescript/core/utils/types', '/yourproject/node_modules/@nativescript/core/ui/animation/keyframe-animation', '/yourproject/node_modules/@nativescript/core/ui/styling/css-animation-parser', '/yourproject/node_modules/@nativescript/core/ui/styling/converters', '/yourproject/node_modules/@nativescript/core/file-system/file-system', '/yourproject/node_modules/@nativescript/core/ui/layouts/layout-base'. This is probably not a problem, but may cause the compilation of entry points to be out of order.
```

#### Solution

You can silence these by adding `ignorableDeepImportMatchers` options to your `ngcc.config.js` file.

However to be as helpful as possible, here's an example `ngcc.config.js` that handles a few common {N} plugins and you can follow a similar pattern for your project:

```
module.exports = {
  "packages": {
    "@nativescript/angular": {
      entryPoints: {
        ".": {
          override: {
            main: "./index.js",
            typings: "./index.d.ts",
          },
          ignoreMissingDependencies: true,
        }
      },
      ignorableDeepImportMatchers: [
        /zone.js\//,
        /tns-core-modules\//,
        /@nativescript\/core\//
      ]
    },
    "nativescript-localize": {
      entryPoints: {
        ".": {
          override: {
            main: "./angular.js",
            typings: "./angular.d.ts",
          },
          ignoreMissingDependencies: true,
        },
      },
      ignorableDeepImportMatchers: [
        /@nativescript\/core\//
      ]
    },
    "nativescript-datetimepicker": {
      entryPoints: {
        ".": {
          override: {
            main: "./index.js",
            typings: "./index.d.ts",
          },
          ignoreMissingDependencies: true,
        },
        "angular": {
          override: {
            main: "./index.js",
            typings: "./index.d.ts",
          },
          ignoreMissingDependencies: true,
        }
      },
      ignorableDeepImportMatchers: [
        /tns-core-modules\//,
        /@nativescript\/core\//,
        /@nativescript\/angular\//
      ]
    },
    "nativescript-ui-sidedrawer": {
      entryPoints: {
        "angular": {
          override: {
            main: "./side-drawer-directives.js",
            typings: "./side-drawer-directives.d.ts",
          },
          ignoreMissingDependencies: true,
        }
      },
      ignorableDeepImportMatchers: [
        /tns-core-modules\//,
        /@nativescript\/core\//,
        /@nativescript\/angular\//
      ]
    },
    "nativescript-ui-listview": {
      entryPoints: {
        "angular": {
          override: {
            main: "./listview-directives.js",
            typings: "./listview-directives.d.ts",
          },
          ignoreMissingDependencies: true,
        }
      },
      ignorableDeepImportMatchers: [
        /tns-core-modules\//,
        /@nativescript\/core\//,
        /@nativescript\/angular\//
      ]
    }
  }
}
```

## Additional Issues?

[Post an issue](https://github.com/NativeScript/nativescript-angular/issues)
