Do these things before proceeding

### Install LAMP stack
    sudo apt-get install lamp-server^

### Update MySQL (required for use w/ Magento 2)
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install mysql-server-5.6

### Set apache run user & group
Should only be necessary once

    sudo vim /etc/apache2/envvars
    Change 'www-data' to user for APACHE_RUN_USER & APACHE_RUN_GROUP

### Add SSH key to SSH agent (for GitHub)
    ssh-add ~/.ssh/id_rsa

### Set permissions on sites directory (if needed)
    cd /var/www/
    sudo chown -R user:user .
