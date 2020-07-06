## -说明
```
广告平台和广告类型分离打包，自由组合以满足相关定制化需求。
```
## -集成
### -引入基础包（必要）
- sdk必要基础文件

<table>
<tr><td>功能</td><td>包含文件</td></tr>
<tr><td rowspan="2">凤飞sdk基础功能</td><td>ffcore-release.aar</td></tr>
<tr><td>ffplatform_fengfei-release.aar</td></tr>
</table>

- 配置build.gradle

```
dependencies {
    implementation fileTree(include: ['*.jar', '*.aar'], dir: 'libs')
    implementation 'com.android.support:support-v4:28.0.0'
    implementation 'com.android.support:appcompat-v7:28.0.0'
}
```
- 配置xml

```
将/res/xml下的ff_file_paths.xml件复制到工程
```

- 配置AndroidManifest.xml

```
<!--权限-->
<uses-permission android:name="android.permission.INTERNET" /> <!--允许访问网络-->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /><!--允许访问网络的状态-->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" /><!--允许程序访问Wi-Fi网络状态信息 -->
<uses-permission android:name="android.permission.READ_PHONE_STATE" /><!--允许访问手机的各种状态-->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /><!--获取粗略的位-->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /><!--访问精确位置-->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /><!--允许程序访问外部存储设备-->
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" /><!--需要动态申请以上权限-->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
<!--凤飞配置-->
<provider
android:name="com.fengfei.ffadsdk.Common.Downloader.FFFileProvider"
android:authorities="${applicationId}.FFFileProvider"
android:grantUriPermissions="true"
android:exported="false">
<meta-data
    android:name="android.support.FILE_PROVIDER_PATHS"
    android:resource="@xml/ff_file_paths" />
</provider>
```

- 在AndroidManifest里声明的Application子类中进行初始化

```java
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
//            try {
//                //msasdk初始化 , 没有msa忽略
//                com.bun.miitmdid.core.JLibrary.InitEntry(this);
//            } catch (Throwable e) {
//                e.printStackTrace();
//            }
        FFAdInitConfig.init(this, BuildConfig.appId,"test channel");
		//FFAdLogger.openDebugLog();//打开debug日志，上线时注释掉
    }
}
```
- 混淆配置

```
#凤飞
-dontwarn com.fengfei.ffadsdk.AdViews.**
-keep public class * extends android.support.v4.**
-keep interface android.support.v4.** { *; }
-keep class android.support.v4.** { *; }
-keep class android.support.design.widget.**{ *; }
-keep class com.fengfei.ffadsdk.AdViews.** { *; }
-keep class com.fengfei.ffadsdk.Common.Constants.** { *; }
-keep class com.fengfei.ffadsdk.Common.Util.** { *; }
-keep class com.fengfei.ffadsdk.Common.Downloader.** { *; }
-keep class com.fengfei.ffadsdk.FFAdInitConfig { *; }
-keepclassmembers class com.fengfei.ffadsdk.FFAdInitConfig {
    public <fields>;
    public <methods>;
}
# miitmdid
-keep class com.bun.miitmdid.core.** {*;}
-dontwarn com.bun.miitmdid.core.**
```
------------
### -集成广告类型（至少一个）
- 根据集成需要引入对应文件

<table><tr><td>功能</td><td>包含文件</td></tr><tr><td>Banner广告</td><td>ffbanner-release.aar</td></tr><tr><td>全屏视频广告</td><td>fffullscreenvideo-release.aar</td></tr><tr><td>原生信息流广告</td><td rowspan="2">ffnative-release.aar</td></tr><tr><td>模板信息流广告</td></tr><tr><td>开屏广告</td><td>ffsplash-release.aar</td></tr><tr><td>插屏广告</td><td>ffinsert-release.aar</td></tr><tr><td>激励视频广告</td><td>ffrewardvideo-release.aar</td></tr><tr><td>竖版视频广告</td><td>ffdrawvideo-release.aar</td></tr><tr><td>贴片广告</td><td>ffstickvideo-release.aar</td></tr><tr><td>资讯内容</td><td>ffinformation-release.aar(依赖ffnative-release.aar)</td></tr></table>

------------

### -集成平台广告
- 根据需要集成对应平台

##### -百度
- 集成文件

```
Baidu_MobAds_SDK5.83-release.aar
ffplatform_baidu-release.aar
```
- 配置AndroidManifest.xml

```
<!--百度-->
<provider
    android:name="com.baidu.mobads.openad.FileProvider"
    android:authorities="${packageName}.bd.provider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/bd_file_paths" />
</provider>
<activity
    android:name="com.baidu.mobads.AppActivity"
    android:configChanges="keyboard|keyboardHidden|orientation"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" />
```

- 配置xml

```
将/res/xml下的bd_file_paths.xml复制到工程
```

- 混淆配置

```
#百度
-keepclassmembers class * extends android.app.Activity {
 public void *(android.view.View);
}
-keepclassmembers enum * {
 public static **[] values();
 public static ** valueOf(java.lang.String);
}
-keep class com.baidu.mobads.** { *; }
-keep class com.baidu.mobad.** { *; }
```
------------
##### -广点通
- 集成文件

```
ffplatform_gdt-release.aar
GDTSDK.unionNormal.4.211.1081.aar
```

- 配置AndroidManifest.xml

```
<!--广点通-->
<provider
    android:name="android.support.v4.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
<meta-data
    android:name="android.support.FILE_PROVIDER_PATHS"
    android:resource="@xml/gdt_inmobi_xiaomi_file_path" />
</provider>
```

- 配置xml

```
将/res/xml下的gdt_inmobi_xiaomi_file_path.xml复制到工程
```

- 混淆配置

```
#广点通（当前版本广点通aar已经集成了混淆配置）
```
------------
##### -穿山甲
- 集成文件

```
ffplatform_csj-release.aar
open_ad_sdk_2.9.5.8.aar
```


- 配置AndroidManifest.xml

```
<!--穿山甲-->
<provider
android:name="com.bytedance.sdk.openadsdk.multipro.TTMultiProvider"
    android:authorities="${applicationId}.TTMultiProvider"
    android:exported="false" />
<provider
android:name="com.bytedance.sdk.openadsdk.TTFileProvider"
android:authorities="${applicationId}.TTFileProvider"
android:exported="false"
android:grantUriPermissions="true">
<meta-data
    android:name="android.support.FILE_PROVIDER_PATHS"
    android:resource="@xml/bu_file_paths" />
</provider>
```

- 配置xml

```
将/res/xml下的bu_file_paths.xml复制到工程
```

- 混淆配置

```
#穿山甲
-keep class com.bytedance.sdk.openadsdk.** { *; }
-keep public interface com.bytedance.sdk.openadsdk.downloadnew.** {*;}
-keep class com.pgl.sys.ces.* {*;}
```
------------
##### -sigmob
- 集成文件

```
ffplatform_sigmob-release.aar
windAdSigMob-2.18.2.aar
```

- 配置AndroidManifest.xml

```
<!--sigmob-->
<provider
android:name="com.sigmob.sdk.SigmobFileProvider"
android:authorities="${applicationId}.sigprovider"
android:exported="false"
android:grantUriPermissions="true">
<meta-data
    android:name="android.support.FILE_PROVIDER_PATHS"
    android:resource="@xml/sigmob_provider_paths"/>
</provider>
<activity android:name="com.sigmob.sdk.base.common.AdActivity"
android:theme="@android:style/Theme.DeviceDefault"
android:configChanges="keyboardHidden|orientation|screenSize" />
```

- 配置xml

```
将/res/xml下的sigmob_provider_paths.xml复制到工程
```

- 混淆配置

```
# WindAdsigmob
-keep class sun.misc.Unsafe { *; }
-dontwarn com.sigmob.**
-keep class com.sigmob.**.**{*;}
```
------------
##### -mobvista
- 集成文件

```
ffplatform_mobvista-release.aar
mintegral_chinacommon.aar
mintegral_interstitialvideo.aar
mintegral_mtgdownloads.aar
mintegral_mtgjscommon.aar
mintegral_playercommon.aar
mintegral_reward.aar
mintegral_videocommon.aar
mintegral_videojs.aar
mintegral_alphab.aar
```

- 配置AndroidManifest.xml

```
<application
    ...
    android:hardwareAccelerated="true">
<!-- MobVista -->
<activity
android:name="com.mintegral.msdk.reward.player.MTGRewardVideoActivity"
android:configChanges="orientation|keyboardHidden|screenSize"
android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
<activity
android:name="com.mintegral.msdk.activity.MTGCommonActivity"
android:configChanges="keyboard|orientation"
android:screenOrientation="portrait"
android:exported="true"
android:theme="@android:style/Theme.Translucent.NoTitleBar">
</activity>
    <!--国内流量版本必需，海外版本可以不添加-->
<receiver android:name="com.mintegral.msdk.click.AppReceiver" >
<intent-filter>
    <action android:name="android.intent.action.PACKAGE_ADDED" />
    <data android:scheme="package" />
</intent-filter>
</receiver>
    <!--国内流量必需，海外版本可以不添加-->
<service android:name="com.mintegral.msdk.shell.MTGService" >
<intent-filter>
    <action android:name="com.mintegral.msdk.download.action" />
</intent-filter>
</service>
<provider
android:name="com.mintegral.msdk.base.utils.MTGFileProvider"
android:authorities="${applicationId}.mtgFileProvider"
android:exported="false"
android:grantUriPermissions="true">
<meta-data
    android:name="android.support.FILE_PROVIDER_PATHS"
    android:resource="@xml/mtg_provider_paths"/>
</provider>

</application>


```

- 配置xml

```
将/res/xml下的mtg_provider_paths.xml复制到工程
```

- 混淆配置

```
#mobvista
-keepattributes Signature
-keepattributes *Annotation*
-keep class com.mintegral.** {*; }
-keep interface com.mintegral.** {*; }
-dontwarn com.mintegral.**
-keep class **.R$* { public static final int mintegral*; }
-keep class com.alphab.** {*; }
-keep interface com.alphab.** {*; }
```

------------
##### -inmobi
- 集成文件

```
ffplatform_inmobi-release.aar
InMobi-7.4.3.jar
msa_mdid_1.0.13.aar
/arm64-v8a/libIMMMASignature.so
/armeabi/libIMMMASignature.so
/armeabi-v7a/libIMMMASignature.so
```
注：请参考[MSA官⽅](http://msa-alliance.cn/col.jsp?id=120 "MSA官⽅")⽂档，加⼊必要的supplierConfig.json⽂件到assets⽬录

- 配置build.gradle

```
android {
	defaultConfig {
	   multiDexEnabled true
	}
	sourceSets {
        main {
            jniLibs.srcDirs = ["libs"]
            jni.srcDirs = []
        }
    }
}
dependencies {
    implementation fileTree(include: ['*.jar', '*.aar'], dir: 'libs')
    implementation 'com.android.support:multidex:1.0.2'
    implementation 'com.squareup.picasso:picasso:2.5.2'
}
```
- 配置AndroidManifest.xml

```
<application
    ...
    android:hardwareAccelerated="true">
<!-- Inmobi -->
        <activity
            android:name="com.inmobi.rendering.InMobiAdActivity"        android:configChanges="keyboardHidden|orientation|keyboard|smallestScreenSize|
screenSize|screenLayout"
            android:hardwareAccelerated="true"
            android:resizeableActivity="false"
            android:theme="@android:style/Theme.NoTitleBar" />
        <service android:name="com.inmobi.ads.ApkDownloader$ApkDownloadService"
            android:enabled="true"/>
	<provider
           android:name="android.support.v4.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/gdt_inmobi_xiaomi_file_path" />
     </provider>

</application>
```
注：和广点通、xiaomi使用同一个provider，同时引入只需声明一次避免冲突

- 配置xml

```
将/res/xml下的gdt_inmobi_xiaomi_file_path.xml复制到工程
```

- 混淆配置

```
#inmobi
-keepattributes SourceFile,LineNumberTable
-keep class com.inmobi.** { *; }
-dontwarn com.inmobi.**
-dontwarn com.squareup.picasso.**
#skip the Picasso library classes
-keep class com.squareup.picasso.** {*;}
-dontwarn com.squareup.picasso.**
-dontwarn com.squareup.okhttp.**
#skip AVID classes
-keep class com.integralads.avid.library.** {*;}
#skip IAB classes
-keep class com.iab.** {*;}
-dontwarn com.iab.**

```
------------
##### -奕池
- 集成文件

```
ffplatform_rus-release.aar
russdk-26.aar
```

- 混淆配置

```
#奕池（当前版本aar已经集成了混淆配置）
```
------------
##### -unityad
- 集成文件

```
ffplatform_unityad-release.aar
unity-ads.aar
```

- 混淆配置

```
#unityad（当前版本aar已经集成了混淆配置）
```

------------

##### -小米（仅在小米系统生效）
- 集成文件

```
ffplatform_xiaomi-release.aar
mimo-ad-sdk5.0.1.aar
```

- 配置build.gradle

```
compileOptions {
        sourceCompatibility 1.8
        targetCompatibility 1.8
}
dependencies {
    implementation fileTree(include: ['*.jar', '*.aar'], dir: 'libs')
    implementation 'com.google.code.gson:gson:2.8.5'
}
```

- 配置AndroidManifest.xml

```
<uses-sdk tools:overrideLibrary="com.miui.zeus.mimo.sdk"/>
<application
    ...
    android:networkSecurityConfig="@xml/network_security_config" >
<!-- xiaomi -->
	<provider
           android:name="android.support.v4.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/gdt_inmobi_xiaomi_file_path" />
     </provider>

</application>
```
注：和广点通、inmobi使用同一个provider，同时引入只需声明一次避免冲突

- 配置xml

```
将/res/xml下的gdt_inmobi_xiaomi_file_path.xml复制到工程
将/res/xml下的network_security_config.xml复制到工程
```


- 混淆配置

```
# mimo SDK
-keep class com.miui.zeus.mimo.sdk.** { *; }
-keep class com.miui.analytics.** { *; }
-keep class com.xiaomi.analytics.* { public protected *; }
-keep class * extends android.os.IInterface{    *; }
# gson
-keep class com.google.gson.examples.android.model.** { <fields>; }
-keep class * implements com.google.gson.TypeAdapterFactory
-keep class * implements com.google.gson.JsonSerializer
-keep class * implements com.google.gson.JsonDeserializer

```