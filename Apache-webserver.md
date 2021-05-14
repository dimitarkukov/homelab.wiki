Example of virtual host file /etc/apache2/sites-available/testing.conf
<pre>
<VirtualHost *:8082>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/testing
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
    SSLEngine on
    SSLCertificateFile /root/mycertificate.crt
    SSLCertificateKeyFile /root/myprivatekey.key

</VirtualHost>
</pre>

enable site by typing
<pre>
a2ensite testing.conf
</pre>

enable ssl by typing
<pre>
a2enmod ssl
</pre>