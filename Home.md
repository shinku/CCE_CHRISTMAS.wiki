Welcome to the CCE_CHRISTMAS wiki!
之前公司的项目尝试过使用在azure的web应用服务（pass服务，别于虚拟机）下构建基于nodejs的socket的项目。
技术点上需要满足
1.socket通信
2.常规的http请求通信。
但在构建过程中发现socket的通信一直无法成功，遂将socket的模块单独移至一台虚拟机内实现互通。

这次构建公司的抽奖程序，亦是基于nodejs搭建相关服务。为了避免socket 和 常规http 请求无法同步实行的情况（至少之前认定为无法同步），但也处于想要尝试解决这样的问题的出发点去做一些相关开发。
实际上socket 和 http的请求可以同时进行。
1：azure 下的socket 需要开启是最主要的。
2：其次，前端的socket.io在新建socket的时候用默认的方式建立连接
既常规的 var socket =io.connect("xxxx.xxxx")这样的方式改成 var socket=io();已起到默认的连接即可，或者io.connect(url)中的url就指定当前大azure目录，如:ccetestforshin.chinacloudsites.cn 而不用再跟端口号。
即便是域名相同，常规的http请求的80端口和socket请求时候使用的ws协议 访问时不会有冲突。

SOCKET：
本次的抽奖活动为了应对之前遇到的问题，采用了单一的通信方式：socket
通信步骤为：
step1：用户进入页面，建立socket 链接
step2：用户基于当前的socket 连接发送登录命令:emit('baomin',{email:'ab.come'});
step3: 用户基于当前的socket 链接检测登录反馈：
前端代码
    on('ok',function(){...});//报名成功
    on('illegal',function(){...});//报名失败
step4：监听其他的与实时聊天相关的socket 事件。并做相关处理。
由于一个用户只带来一条socket 链接，而且之后的所有通信都会建立在此socket 的基础上。并发的量便更加的显而易见。
一个用户哪怕处理了更多的数据请求，在实际项目运行中似乎并发承载可以更好的量化。

HTTP：
基于express的开发，为常规的数据请求也留了入口：
server代码：
app.get('/chat/', function(req, res){
    res.send('Welcome Realtime Server');
});
实际访问中也可正常访问，所以是基本解决了azure下基于nodejs 的socket 应用下同时应用常规 http请求的问题。




