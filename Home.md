**EasyVideo**初创于2019/10月，基于个人喜爱，所以写了视频播放的库，该库纯原生写的，添加这个库，不需要担心项目与其它第三方冲突问题，该库3.5.0的时候适配了androidX,3.4.0是support包，用的是kotlin语言

## 使用方法:
        1. 添加依赖 implementation 'com.github.dkf962464:EasyVideo:4.1.0'以至于更高版本       
        2. 在project的build.gradle里面添加 maven {  url "https://jitpack.io" }

## 自定义属性:
        progressDrawable > 设置seekbar的属性颜色
        thumb  >  设置seekbar的thumb
        fullScreen > 设置全屏按钮的图标
        exitFullScreen > 设置退出全屏按钮的图标
        playPauseIcon  > 设置暂停播放图标的selecter_drawable 
        startTimeColor > 设置当前播放时间的字体颜色
        endTimeColor > 设置视频总时间的字体颜色
        bottomBackgroundColor > 设置seekbar底部背景颜色
        seekBarHeight > 设置seekbar高度
        autoPlay > 是否自动播放  play ：自动播放 display：不自动播放 默认不自动播放
        isTounch > 是否需要手势操作
        isShowSeekbarController > 是否显示底部进度视图
        playUrl > 自动播放视频的url，需要和autoplay一起使用
        radius >  圆角
        topRightRadius > 右上圆角
        topLeftRadius > 左上圆角
        bottomRightRadius > 右下圆角
        bottomLeftRadius > 左下圆角
## 使用api
        loadVideo(url:String?)  >  该方法是加载视频，参数为String类型的url
        destroyMedially > 解除绑定的服务，在ondestory中调用此方法
        invalidateVideo > 如果视频有黑屏现象，或者只有声音没有图片的情况，调用此方法即可解决
## 示例代码
        <com.media.kvideo.surfaceview.EasyVideo
            android:id="@+id/video"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            android:layout_width="match_parent"
            app:autoPlay="play"
            app:playUrl="@string/on_my_way"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            android:layout_height="wrap_content"/>

        这种写法不需要在java中写任何代码就可以实现播放，更多内容，小伙伴们自己去探索吧.
        需要注意的是，接入这个库，需要接入kotlin依赖，在3.5.0以上（包括3.5.0），同一项目不能出现support和androidX两种依赖方式

## 常见问题

       1. 为什么按照以上流程集成完毕，缺在横竖屏切换的时候，视频没有真正的全屏，只显示半屏?
       
       answer:在你AndroidManifest.xml中对应的activity里添加以下代码即可解决
                  android:screenOrientation="portrait"
                  android:configChanges="screenSize|keyboardHidden|orientation"
       
       2. 为什么在横屏时按键返回键，有的手机可以切换成竖屏，有的手机直接返回桌面?

       answer:重写onKeyDown拦截返回键，可以解决此问题


       3. 有时候在第二次启动页面的时候，这个库会崩掉？

       answer:在对应的activity或者fragment的ondestory方法里面调用 destroyMedially方法即可解决
        

        

       
           
       






