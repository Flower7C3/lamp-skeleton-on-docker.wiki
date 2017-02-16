| Lp. | Problem | Reaseon | Solution |
| --- | --- | --- | --- |
| 1.  | xdebug not works [unix] | Your IP (command `ifconfig` on host) is not same as *xdebug.remote_host* PHP env (command `php -i | grep xdebug.remote_host` on docker container) | Open terminal and go to base project directory, then rebuild *docker-compose.yml* file with `./configure.sh` script and run `docker-compose up -d` |
| 2.  | xdebug not works [windows] | Your IP is not set as *xdebug.remote_host* PHP env (command `php -i | grep xdebug.remote_host` on docker container) | Write Your host IP to `$XDEBUG_HOST` variable in *./docker/_config.local.sh* file, then open terminal and go to base project directory, rebuild *docker-compose.yml* file with `./configure.sh` script and run `docker-compose up -d` |
| 3.  | server not found [windows] | DNS server does not know Your subdomain from xip.io | Clear DNS cache: go to *Windows Start Menu* and select *Run*, then type `cmd /k ipconfig /flushdns` and hit Enter |
