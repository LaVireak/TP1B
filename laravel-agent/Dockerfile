FROM jenkins/ssh-agent:latest
# install dependencies for laravel (use default PHP package available in base repos)
RUN apt update \
	&& apt install -y --no-install-recommends \
	   php php-cli php-xml php-mbstring php-curl php-zip php-fileinfo \
	   npm curl unzip ca-certificates \
	&& rm -rf /var/lib/apt/lists/*
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
	&& php -r "if (hash_file('sha384','composer-setup.php') === trim(file_get_contents('https://composer.github.io/installer.sig'))) { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }" \
	&& php composer-setup.php -- --install-dir=/usr/local/bin --filename=composer \
	&& php -r "unlink('composer-setup.php');"
