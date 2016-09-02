You can use Angular's [Http](https://angular.io/docs/ts/latest/api/http/index/Http-class.html) service with NativeScript. In addition, you can also use it to fetch resources from your app bundle. Instead of using Angular's `HTTP_PROVIDERS`, use `NS_HTTP_PROVIDERS`:

```
import {NS_HTTP_PROVIDERS} from 'nativescript-angular/http';

@NgModule({
  // etc.,
  declarations: [AppComponent],
  bootstrap: [AppComponent],
  providers: [NS_HTTP_PROVIDERS],
  // etc.
})
export class AppModule {}

platformNativeScriptDynamic().bootstrapModule(NativeModule);
```
*OR* you may add them on the component level:

```
import {NS_HTTP_PROVIDERS} from 'nativescript-angular/http';
import {Http} from '@angular/http';

@Component({
    selector: 'app',
    template: `
    <StackLayout>
        <Button text="Load file..." (tap)='loadFile()'></Button>
    </StackLayout>
    `,
    providers: [NS_HTTP_PROVIDERS]
})
export class AppComponent {

  constructor(private http: Http) {}
  ...
```

A nice convenience we have provided is the ability to fetch files from your app bundle just as you would local resources from your web server. With an app directory structure (**in part**) like this:

```
your-folder
  |-- app
     |-- App_Resources
     |-- assets/data.json
     |-- assets/image.png
     |-- app.component.ts
     |-- app.ts
     |-- etc.
```
You can fetch `data.json` like this:
```
this.http.get('~/assets/data.json').map(res => res.json()).subscribe((response: any) => {
  // handle json response data
});
```

This is also consistent with how you may use NativeScript's `Image` component:
```
<Image src="~/assets/image.png"></Image>
```
