### 证书规则
假如我们的域名有：
1. my.ttt.com.cn pay.ttt.com.cn
2. my.yyy.com pay.yyy.com
3. my.xxx.com pay.xxx.com
我们要生成一个仅有的一个证书包含以上的三个或以上的域名。

如google.com的证书:
![](http://liaoph.com/img/in-post/openssl-san/youtube-ssl.png)
![](http://liaoph.com/img/in-post/openssl-san/youtube-san-1.png)
> _**common name 中定义的域名必须要出现在subject alertnative name中，如*.google.com**_

***
### 生成证书

使用openssl生成带有san扩展的证书请求文件
首先我们将 openssl 的配置文件复制一份作临时使用，CentOS6 中 openssl 的配置文件在 /etc/pki/tls/openssl.cnf，假如配置为/etc/pki/tls/openssl.fofo.cnf

关键需修改配置文件中的以下几个参数：
1、打开注释req_extetions = v3_req
> 2、[ v3_req ]
# Extensions to add to a certificate request

basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = @alt_names





