###Preparation

Create a segment app and countly app.

Create a game in our backend http://104.197.109.251/keystone/games

###Analytics
1. Integrate segmentio SDK with countly sdk bundled in: https://segment.com/docs/libraries/ 
2. To send analytic events: 

    * iOS: https://segment.com/docs/libraries/ios/
    * Android: https://segment.com/docs/libraries/android/ 

###Jump between apps

We send base64 encoded string from one app to another to do authentication

1. We need to implement native code to call between apps.

* iOS - App’s scheme is the same as app’s bundle ([reference](https://github.com/theschoolofgames/tsog-mainapp/blob/master/frameworks/runtime-src/proj.ios_mac/ios/H102Wrapper.m#L16))

```
+ (void)openScheme:(NSString *)bundleId withData:(NSString *)data {
  NSURL *theURL = [NSURL URLWithString:[NSString stringWithFormat:@"%@://%@", bundleId, data]];
  if ([[UIApplication sharedApplication] canOpenURL:theURL])
    [[UIApplication sharedApplication] openURL:theURL];
  else {
    NSLog(@"Receiver not found");
    UIAlertView *message = [[UIAlertView alloc] initWithTitle:@"Error"
                                                      message:@"Target game not found"
                                                     delegate:nil
                                            cancelButtonTitle:@"OK"
                                            otherButtonTitles:nil];
    [message show];
  }
}
```

Notice: Because of change in iOS 9, target app scheme need to be put on main app’s `Info.plist` file. For example:

```
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLName</key>
        <string>com.hub102.tsog</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>com.hub102.tsog</string>
        </array>
    </dict>
</array>
```

* Android ([reference](https://github.com/theschoolofgames/tsog-mainapp/blob/master/frameworks/runtime-src/proj.android-studio/app/src/org/cocos2dx/javascript/AppActivity.java#L90))

```
public static boolean openScheme(String bundleId, String data) {
    PackageManager manager = app.getPackageManager();

    Intent i = manager.getLaunchIntentForPackage(bundleId);
    if (i == null) {
        // Notice user no app with that bundleId existed
        return false;
    }
    i.setAction(Intent.ACTION_SEND);
    i.putExtra(Intent.EXTRA_TEXT, data);
    i.setType("text/plain");
    i.addCategory(Intent.CATEGORY_LAUNCHER);
    app.startActivity(i);
    return true;    
}
```

* Data that send from main app has format:

    \<user_name\>:\<user_id\>:\<school_name\>:\<school_id\>:\<game_config\>

* This string need to be encoded Base64 before send to other games

2. Target app receive data

* iOS ([reference](https://github.com/theschoolofgames/tsog-alphabet/blob/master/frameworks/runtime-src/proj.ios_mac/ios/AppController.mm#L140))

```
- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation {
  NSString* receivedData = [url absoluteString];
  NSRange range = [receivedData rangeOfString:@"://"];
  receivedData = [receivedData substringFromIndex:range.location+3];

  return YES;
}
```

* Android ([reference](https://github.com/theschoolofgames/tsog-alphabet/blob/master/frameworks/runtime-src/proj.android-studio/app/src/org/cocos2dx/javascript/AppActivity.java#L72))

```
@Override
protected void onCreate(final Bundle savedInstanceState) {
    ...
    // Intent
    Intent intent = getIntent();
    handleReceiveIntent(intent);
    ...
}

@Override
protected void onNewIntent (Intent intent) {
    handleReceiveIntent(intent);
}

void handleReceiveIntent(Intent intent) {
    String action = intent.getAction();
    String type = intent.getType();

    if (Intent.ACTION_SEND.equals(action) && type != null) {
        if ("text/plain".equals(type)) {
            final String sharedText = intent.getStringExtra(Intent.EXTRA_TEXT);
        }
    }
}
```
