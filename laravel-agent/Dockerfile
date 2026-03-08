FROM jenkins/ssh-agent:latest
# install dependencies for laravel (use php 8.4 from sury repo)
RUN apt-get update \
	&& apt-get install -y --no-install-recommends \
	curl unzip ca-certificates apt-transport-https lsb-release gnupg \
	&& mkdir -p /etc/apt/keyrings \
	&& curl -fsSL https://packages.sury.org/php/apt.gpg | gpg --dearmor -o /etc/apt/keyrings/sury-php.gpg \
	&& echo "deb [signed-by=/etc/apt/keyrings/sury-php.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list \
	&& apt-get update \
	&& apt-get install -y --no-install-recommends \
	php8.4 php8.4-cli php8.4-xml php8.4-mbstring php8.4-curl php8.4-zip \
	npm \
	&& rm -rf /var/lib/apt/lists/*
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
	&& php -r "if (hash_file('sha384','composer-setup.php') === trim(file_get_contents('https://composer.github.io/installer.sig'))) { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }" \
	&& php composer-setup.php -- --install-dir=/usr/local/bin --filename=composer \
	&& php -r "unlink('composer-setup.php');"
