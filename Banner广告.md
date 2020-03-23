#### -创建

    FFBannerManager bannerManager =  new FFBannerManager(mActivity);

------------


#### -请求
    bannerManager.requestAd(mActivity, BuildConfig.appId,BuildConfig.bannerId, new FFBannerListener());

------------

#### -回调处理
    	 new FFBannerListener() {
            @Override
            public void onAdClicked() {
    
            }
    
            @Override
            public void onAdDisplayed() {
    
            }
    
			/**
			*广告加载成功
			*/
            @Override
            public void onAdReceived() {
    
                View bannerView = bannerManager.getBannerView(mActivity);
                if (null == bannerView) return;
                layout.addView(bannerView);//加入布局展示
    
            }
    
            @Override
            public void onAdFailedReceived(String s) {
    
            }
    
            @Override
            public void onAdClosed() {
    
            }
    	}


------------


#### -释放
        @Override
        protected void onDestroy() {
            super.onDestroy();
            bannerManager.destroy();
	}