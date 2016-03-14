Welcome to the ubuntu wiki!

### Set apache run user & group
Should only be necessary once

    sudo vim /etc/apache2/envvars
    Change 'www-data' to user for APACHE_RUN_USER & APACHE_RUN_GROUP

### Add SSH key to SSH agent (for GitHub)
    ssh-add ~/.ssh/id_rsa

### Make directory for new site
    sudo mkdir /var/www/yoursite

### Copy site files to /var/www/yoursite
    git clone github.com/user/repo /var/www/yoursite

### Set permissions on new directory (if needed)
    sudo chown -R user:user .

### Add site to /etc/apache2/sites-available/locals.conf
    <VirtualHost *:80>
        ServerAdmin admin@yoursite.com
        ServerName yoursite.com
        ServerAlias www.yoursite.com
        DocumentRoot /var/www/yoursite	
        <Directory /var/www/yoursite/>
            Options Indexes FollowSymLinks
            AllowOverride All
            Require all granted
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

### Update Apache
    sudo service apache2 reload
    OR
    sudo a2ensite locals.conf (if locals.conf hasn't been enabled yet)

### Add site to /var/etc/hosts
    # yoursite
    142.54.230.252 yoursite.dev www.yoursite.dev

### Import database
    mysql -u root yoursite < db_dump.sql

### Change base URLs
    select * from core_config_data where path like '%base_url%';
    update core_config_data set value = 'http://www.yoursite.dev' where path like '%base_url%';

