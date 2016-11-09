<h1>Client 接口</h1>

<h4 style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">Pomelo客户端介绍</h4>

<p><strong>当前服务器仅支持TCP和WebSocket两种方式</strong></p>

<p><span style="font-family:courier new,courier,monospace;"><strong>连接服务器</strong><br />
<span style="font-size:12px;">pomelo.init({<br />
&nbsp; &nbsp; host: host, &nbsp; // 主机<br />
&nbsp; &nbsp; port: port, &nbsp; // 端口<br />
&nbsp; &nbsp; user: {}, &nbsp; &nbsp; // 不用<br />
&nbsp; &nbsp; handshakeCallback : function(){} &nbsp; // hanshake时回调<br />
}, function() { &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;// 连接后回调<br />
&nbsp; &nbsp; console.log(&#39;success&#39;); &nbsp; &nbsp;<br />
});</span></span></p>

<p><span style="font-family:courier new,courier,monospace;"><span style="font-size:12px;"><span style="color: rgb(51, 51, 51); line-height: 1.45; background-color: rgb(247, 247, 247);"><strong>发起请求</strong><br />
pomelo.request(<br />
&nbsp;&nbsp; &nbsp;route, &nbsp; // 类似命令字 如&nbsp;</span><span style="background-color: rgb(255, 255, 255);">gate.gateHandler.lookupConnector</span><br />
<span style="color: rgb(51, 51, 51); line-height: 1.45; background-color: rgb(247, 247, 247);">&nbsp;&nbsp; &nbsp;msg, &nbsp; &nbsp; // 消息<br />
&nbsp;&nbsp; &nbsp;function(responseMsg){ &nbsp; &nbsp;</span><span style="color: rgb(51, 51, 51); line-height: 17.9752044677734px; background-color: rgb(247, 247, 247);">// 返回消息回调</span><br />
<span style="color: rgb(51, 51, 51); line-height: 1.45; background-color: rgb(247, 247, 247);">&nbsp;&nbsp; &nbsp;}&nbsp;&nbsp;<br />
)</span></span></span></p>

<p><span style="font-family:courier new,courier,monospace;"><strong>事件监听</strong><br />
pomelo.on(<br />
&nbsp;&nbsp; &nbsp;route, &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // route消息或者pomelo内部消息<br />
&nbsp; &nbsp; function(event) &nbsp;// 回调函数<br />
);&nbsp;<br />
<br />
js里pomelo会抛出如下几个事件:<br />
pomelo.emit(&#39;io-error&#39;, event);<br />
pomelo.emit(&#39;error&#39;, &#39;handshake fail&#39;);<br />
pomelo.emit(&#39;close&#39;,event);<br />
pomelo.emit(&#39;disconnect&#39;, event);<br />
pomelo.emit(msg.route, msg.body);</span></p>

<p>&nbsp;</p>

<h4 style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><span style="font-size: 11.8181819915771px;">查询连接服务器</span></span></h4>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>ROUTE &nbsp; &nbsp;</strong>gate.gateHandler.lookupConnector<span style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">&nbsp; &nbsp;&nbsp;</span></span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>Request</strong><br />
{<br />
&nbsp;&nbsp; &nbsp;userId: 用户ID<br />
&nbsp;&nbsp; &nbsp;channelId: 频道ID<br />
}</span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>Response</strong><br />
{<br />
&nbsp; &nbsp; code: 错误码 参考 [[ErrorCode]]<br />
&nbsp; &nbsp; host: connector IP或域名 code为SUCC时有效<br />
&nbsp;&nbsp; &nbsp;port: connector 的端口&nbsp;<span style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">code为SUCC时有效</span><br />
}</span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>代码示例（JS）</strong></span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;">function lookupConnector(uid, callback) {<br />
&nbsp; &nbsp; pomelo.init({<br />
&nbsp; &nbsp; &nbsp; &nbsp; host: window.location.hostname,<br />
&nbsp; &nbsp; &nbsp; &nbsp; port: 13021<br />
&nbsp; &nbsp; }, function() {<br />
&nbsp; &nbsp; &nbsp; &nbsp; pomelo.request(&#39;gate.gateHandler.lookupConnector&#39;, {<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; userId: userId,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; channelId: channelId<br />
&nbsp; &nbsp; &nbsp; &nbsp; }, function(res) {<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; pomelo.disconnect();<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if(res.code !== 0) {<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; showError(&#39;error: &#39; + res.code);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; callback(res.host, res.port);<br />
&nbsp; &nbsp; &nbsp; &nbsp; });<br />
&nbsp; &nbsp; });<br />
};</span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">&nbsp;</p>

<h4 style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;">登录连接服务器</span></h4>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>ROUTE &nbsp; &nbsp;</strong>connector.connectorHandler.login</span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong style="font-size: 11.8181819915771px;">Request</strong><br style="font-size: 11.8181819915771px;" />
<span style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">{</span><br style="font-size: 11.8181819915771px;" />
<span style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">&nbsp;&nbsp; &nbsp;userId: 用户ID</span><br style="font-size: 11.8181819915771px;" />
<span style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">&nbsp;&nbsp; &nbsp;channelId: 频道ID<br />
&nbsp;&nbsp; &nbsp;token: &nbsp;令牌</span><br style="font-size: 11.8181819915771px;" />
<span style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">}</span></span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>Response</strong><br />
{<br />
&nbsp; &nbsp; code:&nbsp;<span style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">错误码 参考 [[ErrorCode]]</span><br />
}</span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>代码示例（JS）</strong></span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;">lookupConnector(userId, function(host, port) {<br />
&nbsp; &nbsp; pomelo.init({<br />
&nbsp; &nbsp; &nbsp; &nbsp; host: host,<br />
&nbsp; &nbsp; &nbsp; &nbsp; port: port,<br />
&nbsp; &nbsp; &nbsp; &nbsp; log: true<br />
&nbsp; &nbsp; }, function() {<br />
&nbsp; &nbsp; &nbsp; &nbsp; pomelo.request(&quot;connector.connectorHandler.login&quot;, {<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; userId: userId,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; channelId: channelId,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; token: token<br />
&nbsp; &nbsp; &nbsp; &nbsp; },&nbsp;<br />
&nbsp; &nbsp; &nbsp; &nbsp; function(res) {<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if (res.code != 0) {<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; showError(&#39;error: &#39; + res.code);<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; } &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; setId();<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; setChannelId();<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; showChat();<br />
&nbsp; &nbsp; &nbsp; &nbsp; });<br />
&nbsp; &nbsp; });<br />
});</span></p>

<p style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);">&nbsp;</p>

<h4 style="font-size: 11.8181819915771px; background-color: rgb(255, 255, 255);"><span style="font-family:courier new,courier,monospace;"><strong>消息到达事件</strong></span></h4>

<p><span style="font-family:courier new,courier,monospace;"><strong>ROUTE &nbsp; </strong>msg （暂定，由php确定，或传入参数）</span></p>

<p><span style="font-family:courier new,courier,monospace;"><strong>代码示例（JS）</strong></span></p>

<p><span style="font-family:courier new,courier,monospace;">pomelo.on(&#39;msg&#39;, function(msg) {<br />
&nbsp; &nbsp; console.log(msg)<br />
});</span></p>
