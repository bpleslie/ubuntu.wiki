Do these things before proceeding

### Set apache run user & group
Should only be necessary once

    sudo vim /etc/apache2/envvars
    Change 'www-data' to user for APACHE_RUN_USER & APACHE_RUN_GROUP

### Add SSH key to SSH agent (for GitHub)
    ssh-add ~/.ssh/id_rsa

### Set permissions on sites directory (if needed)\
    cd /var/www/
    sudo chown -R user:user .
