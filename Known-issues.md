| Lp. | Problem | Reason | Solution |
| --- | --- | --- | --- |
| 1.  | xdebug not works [Unix] | Your IP (command `ifconfig` on host) is not same as *xdebug.remote_host* PHP env (command `php -i | grep xdebug.remote_host` on docker container) | Open terminal and go to base project directory, then rebuild *docker-compose.yml* file with `./configure.sh` script and run `docker-compose up -d` |
| 2.  | xdebug not works [Windows] | Your IP is not set as *xdebug.remote_host* PHP env (command `php -i | grep xdebug.remote_host` on docker container) | Write Your host IP to `$XDEBUG_HOST` variable in *./docker/_config.local.sh* file, then open terminal and go to base project directory, rebuild *docker-compose.yml* file with `./configure.sh` script and run `docker-compose up -d` |
| 3.  | server not found [Windows] | DNS server does not know Your subdomain from xip.io | Clear DNS cache: go to *Windows Start Menu* and select *Run*, then type `cmd /k ipconfig /flushdns` and hit Enter |
| 4.  | port forwarding not works | There is already allocated port on Your local machine. | Stop or uninstall local server. |
| 5.  | script `./bin/create-domains.sh` not works | There is problem with local BASH. | Install latest GNU BASH. On OSX You can run `brew install bash` |
| 6.  | script `./configure.sh` does not build docker containers on first run | Docker image _debian-jessie_ is not created. | Please enable in local config only _debian-jessie_ container and run `./configure.sh`, then enable containers that You want to enable. |
| 7.  | application load time is so big [OSX] | --- | Try using [docker sync](https://github.com/EugenMayer/docker-sync) |
