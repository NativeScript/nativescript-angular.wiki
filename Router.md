# **Angular ^RC5**
Please refer to the [nativescript-sdk-examples-ng](https://github.com/NativeScript/nativescript-sdk-examples-ng) repository for examples on how to implement the new method of bootstrapping, `platformNativeScriptDynamic().bootstrapModule(AppComponentModule)`.

* [app/main.ts](https://github.com/NativeScript/nativescript-sdk-examples-ng/blob/master/app/main.ts)
* [app/app.routes.ts](https://github.com/NativeScript/nativescript-sdk-examples-ng/blob/master/app/app.routes.ts)


***


# Router support - design overview

Mobile apps built with NativeScript come with their own navigation model based on Page objects which occupy the full screen width. You can navigate between them using animated transitions, but the biggest difference with classical web apps is that your application objects survive navigations.

Our goal is to allow for the usual Angular2 "single-page" navigation model to keep working in the same way as it does on the web, and extend it so that users could specify that certain components should be activated in another page (specifying transitions, etc). You should be able (working right now) to nest stock router outlets in components loaded by "page" router outlets, and achieve a hybrid navigation that goes to a specific page and then activates some component.

## Page router outlet

The solution we chose was to build a custom router outlet. We named it `<page-router-outlet>` that always creates new pages and loads components inside. Building a router outlet is not a trivial task, but we achieved significant progress using the stock router outlet code and some of the custom router implementations for the web. (There are a few outlet implementations on the web that seem to mostly implement component caching.)

The `<page-router-outlet>` works in sync with the native navigation. The way that works is:
 - When navigating **forward** the current components are **not deactivated**. A new page is created to host the new component and the application navigates to that page.
 - When navigation **backwards** the current components are deactivated. However, instead of creating new component instance, native back navigation is executed which shows the previous page and the cached components that were on it (which raises some [problems](#problems-and-challenges)).

[nativescript-angular/router/page-router-outlet.ts](https://github.com/NativeScript/nativescript-angular/blob/master/nativescript-angular/router/page-router-outlet.ts)

## Location strategy

We provided our own location strategy implementation that mostly takes care of paged vs. single-page navigation states. It contains it own navigation stack (similar to browsers `history` object) and triggers the native back navigation if needed.

[nativescript-angular/router/ns-location-strategy.ts](https://github.com/NativeScript/nativescript-angular/blob/master/nativescript-angular/router/ns-location-strategy.ts)

## nsRouterLink directive

This one is similar to the `RouterLink` stock directive. Perhaps we need a better name since you usually use it on tappable items that aren't really links. Other option we are considering it to rename it to `RouterLink` so that developers use the same markup for both web and mobile apps. 

[nativescript-angular/router/ns-router-link.ts](https://github.com/NativeScript/nativescript-angular/blob/master/nativescript-angular/router/ns-router-link.ts)

## Problems and Challenges
When navigating backwards - no new components are created. Instead they are revived form the cache. There are 2 issues here.

### ActivatedRoute
There is no way to re-inject the new instance of ActivatedRoute passed to the outlet [`activate()`](https://github.com/angular/angular/blob/master/modules/%40angular/router/src/directives/router_outlet.ts#L74) method. So any subscribers for the activated-route inside the component will be listening to an outdated activated route instance. To overcome this we have created the [`PageRoute`](https://github.com/NativeScript/nativescript-angular/blob/page-outlet-v3/nativescript-angular/router/page-router-outlet.ts#L27-L32) class which contains an `Observable<ActivatedRoute>` which is updated on every back navigation. The `PageRoute` is injected in the component on initial navigation so that it has a way of getting hold of the actual activatedRoute/params.

### RouterOutletMap
There is no way to re-inject the `routerOutletMap`. In fact child outlets inside the cached component have already registered to the outlet-map injected into them the first time the component was navigated to. So we need [cache the initial instance of the outlet map](https://github.com/NativeScript/nativescript-angular/blob/page-outlet-v3/nativescript-angular/router/page-router-outlet.ts#L163) and [restore its state into the instance that was given to the activate() method on the subsequent navigation](https://github.com/NativeScript/nativescript-angular/blob/page-outlet-v3/nativescript-angular/router/page-router-outlet.ts#L192-L195). Obviously not a sustainable solution.
