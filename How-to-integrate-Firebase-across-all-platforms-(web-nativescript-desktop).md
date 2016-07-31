This page shows how to integrate Firebase into the seed. Huge thank you to [Scott Lowe](https://twitter.com/scott_d_lowe).

There's a [plugin](https://github.com/EddyVerbruggen/nativescript-plugin-firebase) for adding firebase to nativescript, but it doesn't have the same API as the web SDK. To accomodate this, we create one service for each platform (web and native), then swap the implementation during setup, depending on the platform.

## Setup nativescript-plugin-firebase for native
Open your Firebase project at the [Google console](https://console.firebase.google.com/?pli=1) and follow the instructions for adding Firebase to your Android/iOS app to get the `google-services.json` and `GoogleService-Info.plist` files. (Make sure the package name for android matches your `nativescript.id` in `./nativescript/package.json`)

**Android**

1. Copy `google-services.json` into `./nativescript/platforms/android/`
2. Update `./nativescript/platforms/android/build.gradle`:

  * Add google-services classpath dependency:
    ```
    ...
      dependencies {
        classpath "com.android.tools.build:gradle:1.5.0"
        classpath "com.google.gms:google-services:3.0.0"
      }
      ...
    ```

  * Add `applicationId` and `multiDexEnabled` to the defaultConfig (replace `com.yourdomain.appname` with your `nativescript.id` from `./nativescript/package.json`):
    ```
    ...
    defaultConfig {
      minSdkVersion 17
      targetSdkVersion computeTargetSdkVersion()
      applicationId "com.yourdomain.appname"
      multiDexEnabled true
    }
    ...
    ```

  * Apply plugin at the end of the file:
    ```
    ...
      dependsOn deleteExplodedAarFolder
    }
    apply plugin: "com.google.gms.google-services"
    ```
4. Verify you have the [correct versions](http://stackoverflow.com/questions/37310188/failed-to-resolve-com-google-firebasefirebase-core9-0-0/37310513#37310513) of Google Play Services (rev 30) and Google Repository (rev 26) installed

**iOS**

1. Copy `GoogleService-Info.plist` into `./nativescript/app/App_Resources/iOS/`

## Setup firebase for web/desktop
1. From the root of the seed (not the nativescript folder) run `npm install firebase --save`
2. Update project config (`./tools/config/project.config.ts`) to add dependency for web support:

  ```
    this.APP_ASSETS = [
      ...this.APP_ASSETS,
      // {src: `${this.APP_SRC}/your-path-to-lib/libs/jquery-ui.js`, inject: true, vendor: false}
      // {src: `${this.CSS_SRC}/path-to-lib/test-lib.css`, inject: true, vendor: false},
    ];  // don't add this, it's already there, just showing where to add the next 2 lines

    this.SYSTEM_CONFIG.paths['firebase'] = `${this.APP_BASE}node_modules/firebase/firebase`;
    this.SYSTEM_BUILDER_CONFIG.paths['firebase'] = `node_modules/firebase/firebase.js`;
  ```

We will be using `your-framework` folder as an example here.

## Add OpaqueToken to abstract underlying firebase dependency

1. `src/client/app/frameworks/your-framework/index.ts` to contain the token

  ```
  import {OpaqueToken} from '@angular/core';

  export const FIREBASE: OpaqueToken = new OpaqueToken('firebase');
  ```

2. Create `NSDatabaseService` in `./nativescript/app/shared/core/services/database.service.ts`:
  ```
  import {Injectable, Inject, NgZone} from '@angular/core';
  import {FIREBASE} from '../../../app/frameworks/your-framework/index'

  @Injectable()
  export class NSDatabaseService {
    private database:any;
    private onSync:Function;
    private userID:string;
    constructor(@Inject(FIREBASE) firebase:any, private ngZone: NgZone) {
      console.log('Constructing NSDatabaseService');
      this.database = firebase;
      this.database.init({
        persist: true // Allow disk persistence. Default false.
      }).then((instance:any) => {
        console.log('firebase.init successful');
      }, (error:any) => {
        console.log('firebase.init error: ' + error);
      });
    }

    sync(path: string, onValueReceived: Function):void {
      this.database.addValueEventListener((result:any) => {
        this.ngZone.run(() => {
          onValueReceived(result.value);
        });
      }, path);
    }

    addChild(path:string, data:any, callback?:Function):void {
      this.database.push(path, data).then((result:any) => {
        console.log('created key: ' + result.key);
        if (callback) {
          this.ngZone.run(() => {
            callback(result.key);
          });
        }
      });
    }
  }
  ```

3. Add a line to `./nativescript/app/shared/core/index.ts` to export your new service:

```
export * from './services/database.service';
```

3. Create `DatabaseService` in `./src/client/app/frameworks/your-framework/services/database.service.ts`:

  ```
  import {Injectable, Inject, NgZone} from '@angular/core';
  import {FIREBASE} from '../../your-framework/index';

  @Injectable()
  export class DatabaseService {
    private database:any;
    private onSync:Function;
    private userID:string;
    constructor(@Inject(FIREBASE) firebase:any, private ngZone: NgZone) {
      console.log('Constructing DatabaseService');
      // Initialize Firebase
      var config = {
        // your web config from Firebase console
      };
      firebase.initializeApp(config);
      this.database = firebase.database();
    }

    sync(path: string, onValueReceived: Function):void {
      this.database.ref(path).on('value', (snapshot:any) => {
        this.ngZone.run(() => {
          onValueReceived(snapshot.val());
        });
      });
    }

    addChild(path: string, data:any, callback?:Function):void {
      this.database.ref(path).push(data, (err:any) => {
        if (callback && !err) {
          this.ngZone.run(() => {
            callback();
          });
        }
      });
    }
  }
  ```

4. Modify `./src/client/app/frameworks/your-framework/index.ts` to export your new service:

```
export * from './services/database.service';
```

5. Configure `./nativescript/app/app.ts` to use `NSDatabaseService` on native
  ```
  ...
  // config
  import {Config, WindowService, HttpService, DatabaseService} from './app/frameworks/core/index';
  import {FIREBASE} from './app/frameworks/your-framework/index';
  CoreConfigService.PLATFORM_TARGET = CoreConfigService.PLATFORMS.MOBILE_NATIVE;
  CoreConfigService.DEBUG.LEVEL_4 = true;
  CoreConfigService.ROUTER_DIRECTIVES = NS_ROUTER_DIRECTIVES;

  // app
  import {NS_APP_PROVIDERS} from './shared/nativescript/index';
  import {NSAppComponent} from './pages/app/app.component';
  import {WindowNative, ModalNative, NSHttpService, NSDatabaseService} from './shared/core/index';
    
  // Uncomment when ready to publish to App Stores:
  // enableProdMode();

  var firebase = require('nativescript-plugin-firebase');

  nativeScriptBootstrap(NSAppComponent, [
    provide(WindowService, { useClass: WindowNative }),
    ModalNative,
    provide(HttpService, { useClass: NSHttpService }),
    provide(FIREBASE, { useValue: firebase }),
    provide(DatabaseService, { useClass: NSDatabaseService }),
    NS_ROUTER_PROVIDERS,
    provide(TranslateLoader, {
      useFactory: () => {
        return new TNSTranslateLoader('assets/i18n');
      }
    }),
    NS_APP_PROVIDERS
  ]);
  ```

6. Configure `./src/client/main.web.ts` to use `DatabaseService` on web/desktop
  ```
  ...
  // config
  import {Config, DatabaseService} from './app/frameworks/core/index';
  import {FIREBASE} from './app/frameworks/your-framework/index';
  CoreConfigService.PLATFORM_TARGET = CoreConfigService.PLATFORMS.WEB;
  CoreConfigService.DEBUG.LEVEL_4 = true;

  // app
  import {WindowService, ConsoleService, CORE_PROVIDERS} from './app/frameworks/core/index';
  import {ANALYTICS_PROVIDERS} from './app/frameworks/analytics/index';
  import {MultilingualService} from './app/frameworks/i18n/index';
  import {APP_PROVIDERS, AppConfigService} from './app/frameworks/app/index';
  import {AppComponent} from './app/components/app/app.component';
  // custom i18n language support
  MultilingualService.SUPPORTED_LANGUAGES = AppConfigService.SUPPORTED_LANGUAGES;

  var firebase = require('firebase');

  const ENV_PROVIDERS: Array<any> = [];
  if ('<%= ENV %>' === 'prod' || '<%= TARGET_DESKTOP_BUILD %>' === 'true') {
    enableProdMode();
  } else {
    ENV_PROVIDERS.push(ELEMENT_PROBE_PROVIDERS);
  } 

  let BOOTSTRAP_PROVIDERS: any[] = [
    ENV_PROVIDERS,
    provide(FIREBASE, { useValue: firebase }),
    provide(APP_BASE_HREF, { useValue: '<%= APP_BASE %>' }),
    provide(WindowService, { useValue: window }),
    provide(ConsoleService, { useValue: console }),
    CORE_PROVIDERS,
    ANALYTICS_PROVIDERS,
    APP_PROVIDERS,
    DatabaseService
  ];
  ...
  ```

## Using the DatabaseService

Simply inject the DatabaseService as you would any other provider to interact with firebase, regardless of which platform you're on.

Example with the home component, `./src/client/app/components/home/home.component.ts`:
  ```
  // libs
  import {Store} from '@ngrx/store';

  // app
  import {FormComponent} from '../../frameworks/core/index';
  import {NameListService} from '../../frameworks/app/index';
  import {DatabaseService} from '../../frameworks/core/services/database.service';

  @FormComponent({
    moduleId: module.id,
    selector: 'sd-home',
    templateUrl: 'home.component.html',
    styleUrls: ['home.component.css']
  })
  export class HomeComponent {
    public newName: string = '';
    constructor(private store: Store<any>, public nameListService: NameListService, private databaseService: DatabaseService) { 
      let count = 0;
      databaseService.sync('counters', (data:any) => {
        console.log('Synced path updated', data);
      });
      setInterval(() => {
        databaseService.addChild('counters', count++);
      }, 3000);
    }
    
    /*
     * @param newname  any text as input.
     * @returns return false to prevent default form submit behavior to refresh the page.
     */
    addName(): boolean {
      this.nameListService.add(this.newName);
      this.newName = '';
      return false;
    }
  }
  ```

## Adding functionality

Our service currently only supports `addChild` and `sync`. To add more functionality (such as auth), simply add new methods to `DatabaseService`/`NSDatabaseService` that consume their respective `web`/`native` firebase dependencies.
