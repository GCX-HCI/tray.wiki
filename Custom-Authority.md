## Change authority

Tray uses `<applicationId>.tray` as authority for the internal `ContentProvider`. 
If you don't want to use the "default" authority you can define your own with the following code inside your `AndroidManifest`:

```xml
<provider
    android:name="net.grandcentrix.tray.provider.TrayContentProvider"
    android:authorities="your.custom.authority"
    android:exported="false"
    tools:replace="android:authorities" />
```

Changing the authority from one app version to another app version is no problem! Tray always uses the same database.

## Warning

A ContentProvider requires a **unique** authority. When you use the same authority for multiple apps you will be unable to install the app due to a authority conflict with the error message:

```
Failure [INSTALL_FAILED_CONFLICTING_PROVIDER]
```

Make sure you set a different authority for debug and release builds as well as different build flavours.  

If you are using different applicationIds for different buildTypes of flavors read [this](https://blog.grandcentrix.net/how-to-install-different-app-variants-on-one-android-device/) article.