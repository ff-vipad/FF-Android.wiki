## -说明
```
广告平台和广告类型分离打包，自由组合以满足相关定制化需求。
```
## -集成
### -引入基础包（必要）
- sdk必要基础文件
<table><tr><td>功能</td><td>包含文件</td></tr><tr><td rowspan="2">凤飞sdk基础功能</td><td>ffcore-release.aar</td></tr><tr><td>ffplatform_fengfei-release.aar</td></tr></table>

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
        FFAdInitConfig.init(this, BuildConfig.appId,"test_channel");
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
Baidu_MobAds_SDK-release_v9.141.aar
ffplatform_baidu-release.aar
msa_mdid_1.0.13.aar
```
注：请参考[MSA官⽅](http://msa-alliance.cn/col.jsp?id=120 "MSA官⽅")⽂档，加⼊必要的supplierConfig.json⽂件到assets⽬录



- 混淆配置

```
#百度
-ignorewarnings
-dontwarn com.baidu.mobads.sdk.api.**
-keepclassmembers class * extends android.app.Activity {
   public void *(android.view.View);
}

-keepclassmembers enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}

-keep class com.baidu.mobads.** { *; }
-keep class com.style.widget.** {*;}
-keep class com.component.** {*;}
-keep class com.baidu.ad.magic.flute.** {*;}
-keep class com.baidu.mobstat.forbes.** {*;}
```
------------
##### -广点通
- 集成文件

```
ffplatform_gdt-release.aar
GDTSDK.unionNormal.4.380.1250.aar
```

- 配置AndroidManifest.xml

```
<!--广点通-->
<provider
            android:name="com.qq.e.comm.GDTFileProvider"
            android:authorities="${applicationId}.gdt.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/gdt_file_path" />
        </provider>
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
open_ad_sdk_3.9.0.0.aar
```


- 配置AndroidManifest.xml

```
<!--必要权限-->
    <uses-permission android:name="android.permission.INTERNET" />
    <permission      android:name="${applicationId}.openadsdk.permission.TT_PANGOLIN"
        android:protectionLevel="signature" />

    <uses-permission android:name="${applicationId}.openadsdk.permission.TT_PANGOLIN" />
 <!-- 穿山甲3400版本新增：建议添加“query_all_package”权限，穿山甲将通过此权限在Android R系统上判定广告对应的应用是否在用户的app上安装，避免投放错误的广告，以此提高用户的广告体验。若添加此权限，需要在您的用户隐私文档中声明！ -->
    <uses-permission android:name="android.permission.QUERY_ALL_PACKAGES"/>

<!--穿山甲-->
<provider        android:name="com.bytedance.sdk.openadsdk.multipro.TTMultiProvider"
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
-keep class ms.bd.c.**
-keep class com.bytedance.mobsec.metasec.ml.MS { *;}
-keep class com.bytedance.embed_dr.** {*;}
-keep class com.bytedance.embedapplog.** {*;}
```
------------
##### -sigmob
- 集成文件

```
ffplatform_sigmob-release.aar
windAd-2.25.2.aar
```

- 配置AndroidManifest.xml

```
<!--sigmob-->

<provider
<!--androidsupport使用-->
android:name="com.sigmob.sdk.SigmobFileProvider"
android:authorities="${applicationId}.sigprovider"
android:exported="false"
android:grantUriPermissions="true">
<meta-data
    android:name="android.support.FILE_PROVIDER_PATHS"
    android:resource="@xml/sigmob_provider_paths"/>
</provider>
<!--androidx使用-->
<!--<provider
     android:name="com.sigmob.sdk.SigmobXFileProvider"
     android:authorities="${applicationId}.sigprovider"
     android:exported="false"
     android:grantUriPermissions="true">
     <meta-data android:name="android.support.FILE_PROVIDER_PATHS"
     android:resource="@xml/sigmob_provider_paths"/>
</provider>-->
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



------------
##### -快手
- 集成文件

```
ffplatform_ksad-release.aar
kssdk-ad--3.3.13-publishRelease.aar
```

- 混淆配置

```
#快手（当前版本aar已经集成了混淆配置）
```

------------
##### -华为(华为手机专用)
- 集成文件

```
ffplatform_huawei-release.aar
```
- 配置build.gradle

```
buildscript {
    repositories {
        google()
        jcenter()
        maven {url 'http://developer.huawei.com/repo/'}
    }
}
allprojects {
    repositories {
        google()
        jcenter()
        maven {url 'http://developer.huawei.com/repo/'}
    }
}
dependencies {
    implementation fileTree(include: ['*.jar', '*.aar'], dir: 'lib_huawei')
    implementation 'com.huawei.hms:ads-lite:13.4.45.308'
}
```


- 混淆配置


```
#华为
-keep class com.huawei.** { *; }
```