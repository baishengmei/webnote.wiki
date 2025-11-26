1、按照文档正常在前端代码中触发了请求

代码块

export const fetchTestMisInfo = (params: any) => put('http://api.xm.test.sankuai.com/api/pub/push', {

fromUid: '137626242260', // 公众号id

receivers: params,

appId: 1,

messageType: 'text',

body: {

text: '恭喜你！',

 },

cts: moment(new Date()).valueOf(), // 当前时间戳，毫秒

toAppId: 1, // 大象Appid为1

}, {

headers: {

// Date: (new Date()).toUTCString(),

'Content-Type': 'application/json;charset=utf-8',

Authorization: 'MWS 225u90l240263421:3d33c282922699eb6d2d8669177576cf',

 },

}).then((data: any) => data || {})

状态：请求都没打到后端，完全是卡在了前端这里呢

报错：Refused to set unsafe [header](https://so.csdn.net/so/search?q=header&spm=1001.2101.3001.7020) "Date"



原因是：w3c规定，当请求的header匹配以下不安全字符时，将被终止

  Accept-Charset
  Accept-Encoding
  Connection
  Content-Length
  Cookie
  Cookie2
  Content-Transfer-Encoding
  Date
  Expect
  Host
  Keep-Alive
  Referer
  TE
  Trailer
  Transfer-Encoding
  Upgrade
  User-Agent
  Via



如何解决？

了解预检逻辑：http://www.ruanyifeng.com/blog/2016/04/cors.html

善用chrome://net-internals：

Type chrome://net-export/ in the address bar and hit enter.

Start Recording. And save Recording file to local.

Open the page that is showing problems.

Go back to net-internals

You can view Recorded Log file Here https://netlog-viewer.appspot.com/#import

click on events (###) and use the textfield to find the event related to your resource (use parts of the URL).

Finally, click on the event and see if the info shown tells you something.

参考：https://stackoverflow.com/questions/21177387/caution-provisional-headers-are-shown-in-chrome-debugger