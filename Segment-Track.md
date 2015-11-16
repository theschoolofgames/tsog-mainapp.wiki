Track function is usedto record any actions your users perform, along with any properties that describe the action.
Reference: <https://segment.com/docs/spec/track>


* iOS: [reference](https://github.com/theschoolofgames/tsog-mainapp/blob/master/frameworks/runtime-src/proj.ios_mac/ios/H102Wrapper.m#L65)

```
+ (void)segmentTrack:(NSString *)event properties:(NSString *)properties {
  NSData* propertiesData = [properties dataUsingEncoding:NSUTF8StringEncoding];
  NSDictionary* propertiesDict = [NSJSONSerialization JSONObjectWithData:propertiesData options:0 error:nil];
  
  [[SEGAnalytics sharedAnalytics] track:event properties:propertiesDict];
}
```

* Android: [reference](https://github.com/theschoolofgames/tsog-mainapp/blob/master/frameworks/runtime-src/proj.android-studio/app/src/org/cocos2dx/javascript/AppActivity.java#L122)

```
public static void segmentTrack(String event, String properties) {
    Map<String, Object> retMap = new Gson().fromJson(properties, new TypeToken<HashMap<String, Object>>() {}.getType());

    Properties p = new Properties();
    for(Map.Entry<String, Object> entry : retMap.entrySet()) {
        p.putValue(entry.getKey(), entry.getValue());
    }
    Analytics.with(app).track(event, p);
}
```