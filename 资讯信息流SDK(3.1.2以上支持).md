#### -接入

##### 1、初始化
```
FFInformationApi api = new FFInformationApi(this, BuildConfig.appId, new InformationFlowListener());
```

##### 2、回调
```
new InformationFlowListener() {
            /**
             * 资讯数据回调
             * @param datas
             */
            @Override
            public void onInformationFlowLoaded(List datas) {
                list.addAll(datas);//保存数据
                adapter.notifyDataSetChanged();
            }

            @Override
            public void onNoInformation() {
                FFAdLogger.e("获取资讯为空");
                Toast.makeText(InformationActivity.this,"获取资讯为空",Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onInformationFlowError(int errorCode) {
                FFAdLogger.e("获取资讯失败");
                Toast.makeText(InformationActivity.this,"获取资讯失败",Toast.LENGTH_SHORT).show();
            }
        }
```
##### 3、监听曝光
```
//滚动回调，滚动后item变化，调用上报曝光方法
        listView.setOnScrollListener(new AbsListView.OnScrollListener() {
            int scrollState;
            @Override
            public void onScrollStateChanged(AbsListView view, int scrollState) {
                this.scrollState = scrollState;
                if(scrollState == AbsListView.OnScrollListener.SCROLL_STATE_IDLE){
                    api.onScrolledExpouse(view);
                }
            }

            @Override
            public void onScroll(AbsListView view, int firstVisibleItem, int visibleItemCount, int totalItemCount) {
                if(scrollState == AbsListView.OnScrollListener.SCROLL_STATE_IDLE){
                    api.onScrolledExpouse(view);
                }
            }
        });
```
##### 4、请求数据
```
api.loadInformationFlow(FFInformationApi.Channel.SPORTS,dataId,action);
```
##### 5、添加事件
```
 public View getView(int position, View convertView, ViewGroup parent) {
            final InformationFlowData data = getItem(position);
            ......
			......
            //添加曝光
            api.onExpouse(convertView,data);
            //添加点击事件
            convertView.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    api.onClick(v,data);
                }
            });
            return convertView;
        }
```
##### 5、区分类型
```
@Override
        public int getItemViewType(int position) {
            InformationFlowData data = getItem(position);
            if ("titleimg".equals(data.view)) {
			    //图文
                return 0;
            }
            if ("slideimg".equals(data.view)) {
			    //多图
                return 1;
            }
            if ("bigimg".equals(data.view)) {
			    //大图
                return 2;
            }
		if ("ad".equals(data.view)) {
                return 3;
            }
               if("singletitle".equals(data.view)){
                return 4;
            }
            return super.getItemViewType(position);
        }
```

##### 6、获取频道
```
 FFInformationApi.loadInformationChannels(this, dataid, new InformationChannelListener() {
            @Override
            public void onInformationChannelLoaded(List<InformationChannelData> channels) {
                if(channels == null|| channels.isEmpty()){
                    Toast.makeText(InformationTabActivity.this,"获取频道列表为空",Toast.LENGTH_LONG).show();
                    return;
                }
                channelDatas  = channels;

            }

            @Override
            public void onInformationChannelError(int errorCode) {
                Toast.makeText(InformationTabActivity.this,"获取频道列表失败",Toast.LENGTH_LONG).show();
            }
        });
```
##### 7、添加广告
```
convertView = api.getAdContainer(data, new FFNativeLoadListener() {
                        @Override
                        public void onNativeAdReceived(ArrayList<FFNativeInfo> infoArrayList) {
                            if (infoArrayList == null || infoArrayList.isEmpty()) {
                                return;
                            }
                            api.renderAd(data, getAdView(infoArrayList.get(0)), new FFNativeShowListener() {
                                @Override
                                public void onNativeAdShowFail(String failReason) {
                                    FFAdLogger.i("InformationFragment-onNativeAdShowFail:" + failReason);
                                }

                                @Override
                                public void onNativeAdClicked() {
                                    FFAdLogger.i("InformationFragment-onNativeAdClicked");
                                }

                                @Override
                                public void onNativeAdExposured() {
                                    FFAdLogger.i("InformationFragment-onNativeAdExposured");
                                }
                            });
                        }

                        @Override
                        public void onNativeAdReceiveFailed(String failReason) {
                            FFAdLogger.i("InformationFragment-onNativeAdReceiveFailed:" + failReason);
                        }

                        @Override
                        public void onDownloadStatusChange(int status) {

                        }
                    });
                }
return convertView；
```

------------
#### -API

-  com.fengfei.ffadsdk.AdViews.informationflow.InformationChannelData

|字段|类型|注释|
|:----      |:-------       |:--- |
|cname      |String       |频道名称 |
|cid  |String       |频道id |
------------
-  com.fengfei.ffadsdk.AdViews.informationflow.InformationFlowData

|字段|类型|注释|
|:----      |:-------       |:--- |
|title      |String       |资讯标题 |
|thumbnail  |String       |资讯图片 |
|source     |String       |资讯来源 |
|view       |String       |展示样式（titleimg，slideimg，bigimg，ad，singletitle）   |
|iimage     |List<String> |样式slideimg时展示的图片列表   |

- 备注：titleimg图文，slideimg3图，bigimg大图，ad广告，singletitle置顶

------------
-  com.fengfei.ffadsdk.AdViews.informationflow.FFInformationApi

|方法|返回值|注释|
|:----      |:-------       |:--- |
|FFInformationApi(Context context, String appId, InformationFlowListener listener)      |void       |初始化 |
|clear()  |void       |清空数据 |
|onExpouse(View view, InformationFlowData data)   |void   |添加曝光  |
|onClick(View view, InformationFlowData data)     |void |添加点击 |
|onScrolledExpouse(View listView)     |void |滚动监听曝光 |
|loadInformationFlow(String channel, String dataId,String action)  |void |请求数据（频道，内容id，动作） |
|loadInformationChannels(Context context,String dataid, InformationChannelListener channelListener)  |void |请求频道 |
|getAdContainer(InformationFlowData data，FFNativeLoadListener listener)  |FFNativeViewContainer |获取广告容器|
|renderAd(InformationFlowData data，View adView,FFNativeShowListener listener)  |void |展示广告|
|isCurrentAd(InformationFlowData data)  |boolean |广告id是否变化|
|setAdContainer(InformationFlowData data,FFNativeViewContainer container,FFNativeLoadListener listener)  |void |设置广告容器|

------------
-  com.fengfei.ffadsdk.AdViews.informationflow.InformationFlowListener

|方法|说明|注释|
|:----      |:-------       |:--- |
|onInformationFlowLoaded(List datas) |   数据回调    | |
|onNoInformation() |   未获取到    | |
|onInformationFlowError(int errorCode) |   获取数据错误    |参考错误码 |

------------
-  com.fengfei.ffadsdk.AdViews.informationflow.InformationChannelListener

|方法|说明|注释|
|:----      |:-------       |:--- |
|onInformationChannelLoaded(List datas) |   数据回调    | |
|onInformationChannelError(int errorCode) |   获取数据错误    |参考错误码 |