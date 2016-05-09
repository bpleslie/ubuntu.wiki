Do these things before proceeding

### Install LAMP stack
    sudo apt-get install lamp-server^
    # (don't set a MySQL user password, just hit 'enter' when prompted)

### Update MySQL (required for use w/ Magento 2)
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install mysql-server-5.6
    # (still no password)

### Install & enable mcrypt
    sudo apt-get install php5-mcrypt php5-curl php5-gd libcurl3 php5-intl php5-xsl
    sudo php5enmod mcrypt

### Install Postfix (email)
    # https://help.ubuntu.com/community/Postfix
    sudo apt-get install postfix

### Install vim
    # (you know you want to)
    sudo apt-get install vim

### Set apache run user & group
    sudo vim /etc/apache2/envvars
    Change 'www-data' to user & group for APACHE_RUN_USER & APACHE_RUN_GROUP

### Add SSH key to SSH agent (for GitHub)
    ssh-add ~/.ssh/id_rsa

### Set permissions on sites directory (if needed)
    cd /var/www/
    sudo chown -R user:group .

### Enable Apache rewrites & headers
    sudo a2enmod rewrite
    sudo service apache2 restart
    sudo a2enmod headers
    sudo service apache2 restart

### Create config file for local environments
    cd /etc/apache2/sites-available
    sudo touch locals.conf
    sudo a2ensite locals
    sudo service apache2 reload

### Install Magerun & add-ons
    cd /var/www/
    sudo curl -L -o n98-magerun.phar http://files.magerun.net/n98-magerun-latest.phar
    sudo chmod +x ./n98-magerun.phar
    sudo cp ./n98-magerun.phar /usr/local/bin/
    sudo mkdir ~/.n98-magerun/ && sudo mkdir ~/.n98-magerun/modules/
    cd ~/.n98-magerun/modules/ && sudo git clone https://github.com/peterjaap/magerun-addons.git pj-addons
    cd ~/.n98-magerun/modules/ && sudo git clone https://github.com/kalenjordan/magerun-addons.git
    cd ~/.n98-magerun/modules/ && sudo git clone https://github.com/steverobbins/magescan
    cd ~/.n98-magerun/modules/ && sudo git clone https://github.com/AOEpeople/mpmd.git

Useful links:

* https://github.com/netz98/n98-magerun/wiki/Commands
* https://github.com/kalenjordan/magerun-addons

## Optional
Run Windows applications within Ubuntu

    sudo apt-get install wine

Add colors and git branch to terminal

    vim ~/.bashrc

    # (Paste in the bottom of .bashrc)
    # Add git branch if its present to PS1
    parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
    }

    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[01;31m\] $(parse_git_branch) \[\033[00m\]\$ '

    unset color_prompt force_color_prompt

Install Redis
    
    # http://blog.gaiterjones.com/magento-redis-system-session-and-full-page-cache-management-solution/
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install redis-server
    sudo apt-get install php5-redis
    sudo php5enmod redis

Install Xdebug

    # http://www.magentotips.info/useful-extras/setting-xdebug-phpstorm/#.VwQRKnUrJcY
    sudo apt-get install php-pear
    sudo apt-get install php5-dev
    sudo pecl install xdebug
    sudo bash
    echo "zend_extension=/usr/lib/php5/20121212/xdebug.so" >> /etc/php5/apache2/php.ini
    echo "xdebug.remote_enable = 1" >> /etc/php5/apache2/php.ini
    echo "xdebug.remote_connect_back = 1" >> /etc/php5/apache2/php.ini
    sudo service apache2 restart
    