
# JavaScript DOM编程艺术（第2版）
## http://domscripting.com/   (作者开设的JS探讨网站)
Safari和Chrome采用同一个开源Web浏览器引擎_WebKit_，Firefox采用_Gecko_开源引擎。

***
###第一章
* 如果字符串包含"",就把整个字符串放入'';如果包含'',则把整个字符串放进""<br/>
`var mood = "happy";
     var mood = 'happy';`
* 或者可以用\进行转义<br/>
`var mood = "don't ask";var mood = 'don\'t ask;'`