It's not trivial thanks for Docker's VM on macos...

### macos config
You have to set up an alias for your local interface because docker using VM on macos.
```bash
sudo su
ifconfig lo0 alias 10.254.254.254
curl https://gist.githubusercontent.com/manuelselbach/8a214ae012964b1d49d9fb019f5f5d7b/raw/fc57a5c8f13c6f9deb64d70f992a29487c49e494/com.manuelselbach.docker_10254254254_alias.plist  >> /Library/LaunchDaemons/com.manuelselbach.docker_10254254254_alias.plist
```

### php-fpm docker container config
Add this to your Dockerfile:
```Dockerfile
RUN pecl install xdebug; \
    docker-php-ext-enable xdebug; \
    echo "error_reporting = E_ALL" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "display_startup_errors = On" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "display_errors = On" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "xdebug.remote_enable = 1" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "xdebug.remote_autostart = 1" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "xdebug.remote_connect_back = Off" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "xdebug.remote_host = 10.254.254.254" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "xdebug.remote_port = 9005" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "xdebug.idekey = PHPSTORM" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
    echo "xdebug.max_nesting_level = 1500" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini;
```

### PhpStorm config
1) `File -> Settings -> Languages and Frameworks -> PHP -> Debug`

Set Xdebug - Debug port: `9005`

2) `File -> Settings -> Languages and Frameworks -> PHP -> Servers`

Add a new server, where the hostname is your real dev hostname (e.g.: my-app.dev) without the protocol. Set the port regarding the protocol (http: 80, https: 443) or your current local port. NOT the Xdebug port! Select Debugger to Xdebug. Set the path mappings if needed

3) Xdebug configuration toolbar

Select the server you just created and set the IDE key to `PHPSTORM`

### You can start debugging

For example: my-app.dev?XDEBUG_SESSION_START=PHPSTORM


### Sources

* https://dev.to/brpaz/docker-phpstorm-and-xdebug-the-definitive-guide-14og
* https://www.jetbrains.com/help/phpstorm/configuring-xdebug.html
* https://gist.github.com/manuelselbach/8a214ae012964b1d49d9fb019f5f5d7b
