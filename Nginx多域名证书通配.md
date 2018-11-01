架构沿用 nginx+resin 的结构

需要注意几点：

1、在使用jdk1.6时，默认打开resin.properties的https端口配置，resin启动时，会有两个端口启动分别是http与https。但当环境升级到jdk1.8之后，resin启动的时候，https没有成功启动。

2、证书的配置可架构在nginx上，无需让resin启动两个端口。

3、由于是多域名，请好好研读一下正则表达式规则。获取二级域名$1作为跳转resin的输入参数，跳转nginx后不同的resin_server

      server {

        listen  443;
        server_name ~^(.+)\.(ttt|yyy|xxx)\.com(\.cn)?$ ;

        ssl                  on;
        ssl_certificate      /opt/nginx_1.9.4/cert/makeKey/v2/server.crt;
        ssl_certificate_key  /opt/nginx_1.9.4/cert/makeKey/v2/server.key;
        ssl_session_timeout  5m;

        ssl_protocols  SSLv2 SSLv3 TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers  HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers   on;

        location / {
                proxy_pass        http://$1_ooo_com;
                proxy_set_header   Host             $host;
                proxy_set_header   X-Real-IP        $remote_addr;
                proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
                proxy_set_header   X-Forwarded-Scheme  $scheme;
                proxy_set_header   X-Forwarded-Proto https;#转发配置
                client_max_body_size 8m;
        }
        access_log  /opt/nginx_1.9.4/logs/access_https.log;
    }