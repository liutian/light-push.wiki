### APNs 客户端证书生成
```
openssl pkcs12 -in key.p12 -clcerts -nokeys -out cert.pem -nodes
openssl pkcs12 -in key.p12 -nocerts -out key.pem -nodes
```
> 检验证书是否正确的方法：
> $ telnet gateway.sandbox.push.apple.com 2195
> Trying 17.172.232.226…
> Connected to gateway.sandbox.push-apple.com.akadns.net.
> Escape character is ‘^]’.
> 它将尝试发送一个规则的，不加密的连接到APNS服务。如果你看到上面的反馈，那说明你的MAC能够到达APNS。按下Ctrl C 关闭连接。如果得到一个错误信息，那么你需要确保你的防火墙允许2195端口。

> 然后再次连接，这次用我们的SSL证书和私钥来设置一个安全的连接：
> $ openssl s_client -connect gateway.sandbox.push.apple.com:2195
> -cert cert.pem -key key.pem
> Enter pass phrase for key.pem:
> 你会看到一个完整的输出，让你明白OpenSSL在后台做什么。如果连接是成功的，你可以键入一些字符。当你按下回车后，服务就会断开连接。如果在建立连接时有问题，OpenSSL将会给你一个错误消息，但是你不得不向上翻输出LOG，来找到它。
> 当然上面要测试prodution版本是否正确的话，把 `gateway.sandbox.push.apple.com` 换成 `gateway.push.apple.com` 就好。
