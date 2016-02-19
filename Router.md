# Router support - design overview

Mobile apps built with NativeScript come with their own navigation model based on Page objects which occupy the full screen width. You can navigate between them using animated transitions, but the biggest difference with classical web apps is that your application objects survive navigations.

Our goal is to allow for the usual Angular2 "single-page" navigation model to keep working, and extend it so that users could specify that certain components should be activated in another page (specifying transitions, etc). You should be able (working right now) to nest stock router outlets in components loaded by the page router outlet, and achieve a hybrid navigation that goes to a specific page and then activates some component.

## Page router outlet

The solution we chose was to build a custom router outlet. We named it `<page-router-outlet>` that always creates new pages and loads components inside. Building a router outlet is not a trivial task, but we achieved significant progress using the stock router outlet code and some of the custom router implementations for the web (People seem to build their own outlets to mostly implement component caching)

## Location strategy

We provided our own location strategy implementation that mostly takes care of paged vs. single-page navigation states.

## nsRouterLink directive

## Problems and challenges

## Alternative approaches