假如我们的域名有：
1. my.ttt.com.cn pay.ttt.com.cn
2. my.yyy.com pay.yyy.com
3. my.xxx.com pay.xxx.com
我们要生成一个仅有的一个证书包含以上的三个或以上的域名。

***

如google.com的证书:
![](http://liaoph.com/img/in-post/openssl-san/youtube-ssl.png)
![](http://liaoph.com/img/in-post/openssl-san/youtube-san-1.png)
> _**common name 中定义的域名必须要出现在subject alertnative name中，如*.google.com**_
