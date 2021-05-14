Example of virtual host file /etc/apache2/sites-available/testing.conf

    <VirtualHost *:8082>

    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/testing
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
    SSLEngine on
    SSLCertificateFile /root/mycertificate.crt
    SSLCertificateKeyFile /root/myprivatekey.key

    <VirtualHost>


enable site by typing

    a2ensite testing.conf


enable ssl by typing

    a2enmod ssl


edit file /etc/apache2/ports.conf

    Listen 80
    Listen *:8080 
    Listen *:8082 #this line must match virtualhost file definition

