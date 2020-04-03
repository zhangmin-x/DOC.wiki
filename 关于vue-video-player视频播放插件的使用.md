1.  安装相关npm扩展包 

    `"videojs-contrib-dash": "^2.9.3",
    "videojs-contrib-hls": "^5.14.1",
    "videojs-record": "^2.3.1",
    "vue-video-player": "^5.0.2"
    "videojs-flash": "^2.1.2",`

   **注意：**与视频播放的这几个npm扩展包必须使用**npm安装**不能使用cnpm安装，否则导致rtmp视频 
   流无法播放（使用**rtmp格式播放视频时还必须开启浏览器的flash支持**）。

2.  在入口文件中引入视频播放的相关模块

    `// 引入 vue-video-player视频播放器
     import VueVideoPlayer from 'vue-video-player'
     import 'video.js/dist/video-js.css';
     import 'vue-video-player/src/custom-theme.css';
     import 'videojs-flash'
     require('videojs-contrib-hls');
     Vue.use(VueVideoPlayer);`

3.  示例配置 

   template:

   `<video-player
               ref="videoPlayer"
               :options="playerOptions"
               :playsinline="true"
            >
    </video-player>`

    js:

    playerOptions: {
                    width:400,  //播放器宽度
                    height:300,  //播放器高度
                    muted: true,
                    flash: {
                        hls: { withCredentials: false },
                        swf: '/swf/video-js.swf'
                      //使用flash时要引入该文件，可以在npm安装文件夹的相应模块文件夹中找到。
                    },
                    html5: { hls: { withCredentials: false } },
                    techOrder: ['flash','html5'],  //技术流，优先使用flash播放，不支持则使 
                                                    //用html5播放。
                    sources:[  //数据源配置
                        {
                            type: "application/x-mpegURL",  //视频流类型，支持rtmp,md3u等
                            src: "http://47.94.45.9:2943/live/0018ae7f0da2.m3u8" //流URL
                        }
                    ],
                }