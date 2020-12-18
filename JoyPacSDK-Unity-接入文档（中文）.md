欢迎使用JoyPacSDK 
# JoyPacSDK Unity3D 接入文档 - (中文)
## 1 介绍

JoyPac聚合SDK主要目的是帮助开发者简化接入游戏所需SDK流程。JoyPacSDK聚合了AdjustSDK、GameAnalyticsSDK、TopOnSDK，一旦在应用中部署了JoyPacSDK，就可以在相应的第三方管理后台查看相关数据。

本文档介绍了如何集成JoyPac Unity3d SDK。

JoyPac在Unity 3D平台中支持以下广告形式：

 |广告样式 | 说明 |
 | ------ | ------ |
 |Video | 视频广告，带有UI |
 |Interstitial | 插屏广告，带有UI |
 |Banner | 横幅广告，带有UI |


## 2 支持功能

统计分析：用户分析，保留分析，终端属性

归因：将应用程序用户与推动其安装的来源进行匹配。 这些归因数据可用于监视促销效果，进行有效的再营销促销并优化广告素材。

事件跟踪：在游戏代码中触发与IAP，广告收入，虚拟货币，等级进度，错误或游戏的特定情况相关的自定义事件。

在线参数：通过管理平台配置自定义参数后，服务器API将发送到SDK，并且SDK将通过接口传递参数。

广告：基于TopOnSDK。


## 3 配置
### 3.1 基础设置

在Unity编辑器中打开项目，转到Assets→Import Package→Custom Package并选择下载的Unity Package包

JoyPac.Package包含：GA_SDK_UNITY.unitypackage，Adjust_v4.23.2.unitypackage，JoyPac.unitypackage

其中，GA_SDK_UNITY.unitypackage和Adjust_v4.23.2.unitypackage是Tracking统计数据包，其余是Ads数据包


### 3.2 广告相关

如果您有使用Admob的广告，请在JoyPacXCodeBuildEditor文件中修改相应的Admob值。
    
## 4 API 

|API | 参数 | 描述 |
| ------ | ------ |------ |
|InitSDK | string JoyPacAppID | 在JoyPac后台创建应用程序后获取 |
|InitSDK | string adjustToken, string GAKey, string GASecret | AdjustToken, GAKey and GASecret |
|InitSDK | string JoyPacAppID,string adjustToken,string GAKey,string GASecret | JoyPac后台对应APPID, AdjustToken, GAKey and GASecret |
|SetLogEnable | bool enable | 设置是否有调试日志输出 |


## 4.1 示例代码

    JoyPac.Instance().SetLogEnable(true);
    JoyPac.Instance().InitSDK("004ac97c41", "qetw4jo08iss", "5b7b3eb6d9092d71619615d44b497ab1", "7d20ef439c720d168afc0d8f5df95d486ccacbf6");

## 5 激励视频广告
### 5.1 API

|API | 参数 | 描述 |
| ------ | ------ |------ |
|LoadRewardVideo | string unitId | 加载广告 |
|IsReadyRewardVideo | string unitId | 判断是否有广告缓存 |
|ShowRewardVideo | string unitId | 展示广告 |

### 5.2 加载激励视频广告

    public void loadRV()
    {
      JoyPac.Instance().LoadRewardVideo("Your UnitID");
    }

### 5.3 展示激励视频广告
    public void showRV()
    {
       if (JoyPac.Instance().IsReadyRewardVideo("Your UnitID"))
        {
            JoyPac.Instance().ShowRewardVideo("Your UnitID");
        }
    }
### 5.4 实现激励视频的监听器

    JoyPacUniversalFunc.onSetRewardListener_onRewardedVideoAdLoaded += onSetRewardListener_onRewardedVideoAdLoaded;
    JoyPacUniversalFunc.onSetRewardListener_onRewardedVideoAdFailedToLoad += onSetRewardListener_onRewardedVideoAdFailedToLoad;
    JoyPacUniversalFunc.onSetRewardListener_onRewardedVideoAdClosed += onSetRewardListener_onRewardedVideoAdClosed;
    JoyPacUniversalFunc.onSetRewardListener_onRewardedVideoStarted += onSetRewardListener_onRewardedVideoStarted;
    JoyPacUniversalFunc.onSetRewardListener_onRewardedVideoAdEnd += onSetRewardListener_onRewardedVideoAdEnd;
    JoyPacUniversalFunc.onSetRewardListener_onRewardedVideoDidRewardedSuccess += onSetRewardListener_onRewardedVideoDidRewardedSuccess;


## 6 插屏广告
### 6.1 API

|API | 参数 | 描述 |
| ------ | ------ |------ |
|LoadInterstitial | string unitId | 加载广告 |
|IsReadyInterstitial | string unitId | 判断是否有广告缓存 |
|ShowInterstitial | string unitId | 展示广告 |

### 6.2 加载广告

    public void loadInterstitial()
    {
      JoyPac.Instance().LoadInterstitial("Your UnitID");
    }

### 6.3 展示广告
    public void showInterstitial()
    {
       if (JoyPac.Instance().IsReadyInterstitial("Your UnitID"))
        {
            JoyPac.Instance().ShowInterstitial("Your UnitID");
        }
    }
### 6.4 实现插屏广告的监听器

    JoyPacUniversalFunc.onSetInterstitialListener_onAdLoaded += onSetInterstitialListener_onAdLoaded;
    JoyPacUniversalFunc.onSetInterstitialListener_onAdFailedToLoad += onSetInterstitialListener_onAdFailedToLoad;
    JoyPacUniversalFunc.onSetInterstitialListener_onAdClosed += onSetInterstitialListener_onAdClosed;
    JoyPacUniversalFunc.onSetInterstitialListener_onShowSuccess += onSetInterstitialListener_onShowSuccess;
    JoyPacUniversalFunc.onSetInterstitialListener_onStartPlayVideo += onSetInterstitialListener_onStartPlayVideo;
    JoyPacUniversalFunc.onSetInterstitialListener_onEndPlaying += onSetInterstitialListener_onEndPlaying;
    
    
## 7 横幅广告
### 7.1 API

|API | 参数 | 描述 |
| ------ | ------ |------ |
|LoadBanner | string unitId | 加载广告 |
|IsReadyBanner | string unitId | 判断是否有广告缓存 |
|ShowBanner | string unitId, JoyPacAdManager.JoyPacBannerAlign align | 展示广告 |
|HideBanner |  | 隐藏横幅广告 |
|RemoveBanner |  | 删除横幅广告 |

### 7.2 加载横幅广告

    public void loadBanner()
    {
      JoyPac.Instance().LoadBanner("Your UnitID");
    }

### 7.3 展示横幅广告
    public void showBanner()
    {
       if (JoyPac.Instance().IsReadyBanner("Your UnitID"))
        {
            JoyPac.Instance().ShowBanner("Your UnitID", JoyPacAdManager.JoyPacBannerAlign.BannerAlignBottom | JoyPacAdManager.JoyPacBannerAlign.BannerAlignHorizontalCenter);
        }
    }
### 7.4 实现横幅广告的监听器

    JoyPacUniversalFunc.onSetBannerListener_onAdLoaded += onSetBannerListener_onAdLoaded;
    JoyPacUniversalFunc.onSetBannerListener_onShowSuccess += onSetBannerListener_onShowSuccess;
    JoyPacUniversalFunc.onSetBannerListener_onClick += onSetBannerListener_onClick;
    
      
## 8 自渲染横幅广告
### 8.1 API

|API | 参数 | 描述 |
| ------ | ------ |------ |
|LoadNativeBanner | string unitId | 加载广告 |
|IsReadyNativeBanner | string unitId | 判断是否有广告缓存 |
|ShowNativeBanner | string unitId, JoyPacAdManager.JoyPacBannerAlign align | 展示广告 |
|HideNativeBanner |  | 隐藏自渲染横幅广告 |
|RemoveNativeBanner |  | 删除自渲染横幅广告 |

### 8.2 加载自渲染横幅广告

    public void loadNativeBanner()
    {
      JoyPac.Instance().LoadNativeBanner("Your UnitID");
    }

### 8.3 展示自渲染横幅广告
    public void showNativeBanner()
    {
       if (JoyPac.Instance().IsReadyNativeBanner("Your UnitID"))
        {
            JoyPac.Instance().ShowNativeBanner("Your UnitID", JoyPacAdManager.JoyPacBannerAlign.BannerAlignBottom | JoyPacAdManager.JoyPacBannerAlign.BannerAlignHorizontalCenter);
        }
    }
### 8.4 实现自渲染横幅广告的监听器

    JoyPacUniversalFunc.onSetNativeBannerListener_onAdLoaded += onSetNativeBannerListener_onAdLoaded;
    JoyPacUniversalFunc.onSetNativeBannerListener_onShowSuccess += onSetBNativeannerListener_onShowSuccess;
    JoyPacUniversalFunc.onSetNativeBannerListener_onClick += onSetNativeBannerListener_onClick;
    
    
## 9 事件追踪
### 9.1 API

|API | 参数 | 描述 |
| ------ | ------ |------ |
|Adjust_TrackEvent | string AdjustEventName | Adjust eventName |
|GA_TrackEvent | string GAEventName, float eventValue | GA eventName and eventValue |
|TrackEvent | string AdjustEventName, string GAEventName, float GAEventValue | AdjustEventName, GAEventName,  GAEventValue |
|JoyPacEvent | string event_sort, string event_type, string event_position, string event_extra | Event classification |


### 9.2 示例代码

    public void trackingEvent(string adjustEventName,string GAEventName,float GAEventValue)
    {
       JoyPac.Instance().TrackEvent(adjustEventName,GAEventName,GAEventValue);
    }
  
## 10 在线参数& ABTest

根据JoyPac后台的配置，服务器执行流传输，您可以获取不同的参数以进行ABTest测试。

### 10.1 实现在线参数监听器

    JoyPacUniversalFunc.onGetOnlineParameter += onGetOnlineParameter;
    
### 10.2 示例代码

    public void onGetOnlineParameter(string jsonString)
    {
      Debug.Log("onGetOnlineParameter" + jsonString );
    }
