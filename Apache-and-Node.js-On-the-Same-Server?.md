[StackOverflow - Apache and Node.js On the Same Server? ](https://stackoverflow.com/questions/9831594/apache-and-node-js-on-the-same-server)

[ProxyPass - Apache Documentation](http://httpd.apache.org/docs/2.2/mod/mod_proxy.html#proxypass)

```
ProxyPass /mirror/foo/ http://backend.example.com/
ProxyPassReverse /mirror/foo/ http://backend.example.com/
```