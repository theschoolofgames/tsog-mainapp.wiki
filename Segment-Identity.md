Identity function is used to tie a user and their actions to a recognizable ID and traits like their email, name, etc. 
Reference: <https://segment.com/docs/spec/identify>

* iOS: [reference](https://github.com/theschoolofgames/tsog-mainapp/blob/master/frameworks/runtime-src/proj.ios_mac/ios/H102Wrapper.m#L56)

```
+ (void)segmentIdentity:(NSString *)userId traits:(NSString *)traits {
  NSData* traitData = [traits dataUsingEncoding:NSUTF8StringEncoding];
  NSDictionary* traitDict = [NSJSONSerialization JSONObjectWithData:traitData options:0 error:nil];

  [[SEGAnalytics sharedAnalytics] identify:userId traits:traitDict];
}
```

* Android: [reference](https://github.com/theschoolofgames/tsog-mainapp/blob/master/frameworks/runtime-src/proj.android-studio/app/src/org/cocos2dx/javascript/AppActivity.java#L111)

```
public static void segmentIdentity(String userId, String traits) {
    Map<String, Object> retMap = new Gson().fromJson(traits, new TypeToken<HashMap<String, Object>>() {}.getType());

    Traits t = new Traits();
    for(Map.Entry<String, Object> entry : retMap.entrySet()) {
        t.putValue(entry.getKey(), entry.getValue());
    }

    Analytics.with(app).identify(userId, t, null);
}
```