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
            return super.getItemViewType(position);
        }
```
------------
#### -API

-  com.fengfei.ffadsdk.AdViews.informationflow.InformationFlowData

|字段|类型|注释|
|:----      |:-------       |:--- |
|title      |String       |资讯标题 |
|thumbnail  |String       |资讯图片 |
|view       |String       |展示样式（titleimg，slideimg，bigimg）   |
|iimage     |List<String> |样式slideimg时展示的图片列表   |

- 备注：titleimg图文，slideimg3图，bigimg大图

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

------------
-  com.fengfei.ffadsdk.AdViews.informationflow.InformationFlowListener

|方法|说明|注释|
|:----      |:-------       |:--- |
|onInformationFlowLoaded(List datas) |   数据回调    | |
|onNoInformation() |   未获取到    | |
|onInformationFlowError(int errorCode) |   获取数据错误    |参考错误码 |