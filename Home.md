Welcome to the ubuntu wiki!

    <VirtualHost *:80>
        ServerAdmin admin@yoursite.com
        ServerName yoursite.com
        ServerAlias www.yoursite.com
        DocumentRoot /var/www/html	
        <Directory /var/www/html/>
            Options Indexes FollowSymLinks
            AllowOverride All
            Require all granted
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>