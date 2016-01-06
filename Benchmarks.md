# Versions

* Angular 2 Beta 0
* NativeScript modules 1.5.1
* webpack (http://webpack.github.io/) 1.1

# Tree Bench

* Baseline: use plain NativeScript `Layout.addChild` calls
* Component: insert Angular components.
* Browser Baseline: load the web app in Google Chrome mobile and insert using the DOM API.
* Browser Component: web app in Google Chrome mobile using Angular components.

<table>
<tr><th>Device</th><th>OS</th><th>Test</th><th>Time</th></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Baseline</td><td>7965 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Component</td><td>14630 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Browser Baseline</td><td>101 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Browser Component</td><td>1112 ms</td></tr>

<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Baseline</td><td>14028 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Component</td><td>25803 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Browser Baseline</td><td>158 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Browser Component</td><td>2110 ms</td></tr>

<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Baseline</td><td>2710 ms</td></tr>
<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Component</td><td>7595 ms</td></tr>
</table>

# Startup Time

* Baseline: Plain NativeScript app using the "Hello world" template. Time measured between importing the `application` module and loading the main page.
* Angular: An app containing the Angular codebase and the `nativescript-angular` package. Time measured between importing the `application` module including the base Angular objects (Component, View, etc) and the main page load. We also track the time it takes for the Angular bootstrap function to complete.
* Cold: measuring startup time after installing the app.
* Warm: measuring startup time after closing the app and then restarting it.

* **Note - load times in Android are still not perfect! This will improve dramatically when we start using V8's memory cache as part of our next release. Use the metrics below to see the relative difference when using webpack only and stay tuned for much better Android load perf. See here for more info - https://github.com/NativeScript/android-runtime/issues/257**

<table>
<tr><th>Device</th><th>OS</th><th>Test</th><th>Time</th></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Baseline start (cold)</td><td>1601 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Baseline start (webpack not minified)</td><td>1431 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Baseline start (webpack minified)</td><td>1332 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Baseline start (warm)</td><td>1039 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Angular start (cold)</td><td>2941 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Angular start (webpack not minified)</td><td>2349 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Angular start (webpack minified)</td><td>2050 ms</td></tr>
<tr><td>Nexus 5</td><td>Android 4.4.4</td><td>Angular bootstrap (cold)</td><td>839 ms</td></tr>

<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Baseline start (cold)</td><td>2896 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Baseline start (webpack not minified)</td><td>2449 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Baseline start (webpack minified)</td><td>2446 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Angular start (cold)</td><td>5398 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Angular start (webpack not minified)</td><td>3534 ms</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Angular start (webpack minified)</td><td>3838 ms !!!</td></tr>
<tr><td>Galaxy S4</td><td>Android 4.4.2</td><td>Angular bootstrap (warm)</td><td>1462 ms</td></tr>

<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Baseline start (cold)</td><td>603 ms</td></tr>
<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Baseline start (cold webpack not minified)</td><td>346 ms</td></tr>
<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Baseline start (cold webpack minified)</td><td>352 ms</td></tr>
<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Angular start (cold)</td><td>1875 ms</td></tr>
<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Angular start (webpack not minified)</td><td>736 ms</td></tr>
<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Angular start (webpack minified)</td><td>650 ms</td></tr>
<tr><td>iPhone 5s</td><td>iOS 8.4</td><td>Angular bootstrap (cold)</td><td>520 ms</td></tr>
</table>