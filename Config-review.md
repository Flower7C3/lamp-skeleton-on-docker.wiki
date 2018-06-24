## WWW containers

* proxy - nginx proxy host with exposed *80* port to *80* port at 127.0.0.1, it has configured master domain in `./domains/default/web/` with address [127.0.0.1](http://127.0.0.1)
* php55 - Apache server with PHP 5.5.x available on localhost via proxy container (domains __*.php55.127.0.0.1.xip.io__ from `./domains/*.php55.127.0.0.1.xip.io/web/` path)
* php56 - Apache server with PHP 5.6.x available on localhost via proxy container (domains __*.php56.127.0.0.1.xip.io__ from `./domains/*.php56.127.0.0.1.xip.io/web/` path)
* php70 - Apache server with PHP 7.0.x available on localhost via proxy container (domains __*.php70.127.0.0.1.xip.io__ from `./domains/*.php70.127.0.0.1.xip.io/web/` path)
* php71 - Apache server with PHP 7.1.x available on localhost via proxy container (domains __*.php71.127.0.0.1.xip.io__ from `./domains/*.php71.127.0.0.1.xip.io/web/` path)

All Apache servers will have 192.168.33.1 IP in `$_SERVER['REMOTE_ADDR']` variable.


## Database containers

* mysql55 - mySQL server with exposed *3306* port to *3306* port and *3355* port at 127.0.0.1
* mysql56 - mySQL server with exposed *3306* port to *3356* port at 127.0.0.1
* elastic1 - ElasticSearch version 1 with exposed *9200* port to *9201* port at 127.0.0.1


## node containers

* node4 - Node 4 and npm with exposed *8080* port to *9004* port at [127.0.0.1](http://127.0.0.1:9004)
* node5 - Node 5 and npm with exposed *8080* port to *9005* port at [127.0.0.1](http://127.0.0.1:9005)
* node6 - Node 6 and npm with exposed *8080* port to *9006* port at [127.0.0.1](http://127.0.0.1:9006)
* node8 - Node 8 and npm with exposed *8080* port to *9008* port at [127.0.0.1](http://127.0.0.1:9008)
