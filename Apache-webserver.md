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

edit file /etc/apache2/ports.conf
<pre>

Listen 80
Listen *:8080 
Listen *:8082 #this line must match virtualhost file definition

<IfModule ssl_module>
        Listen 443
</IfModule>

<IfModule mod_gnutls.c>
        Listen 443
</IfModule>


</pre>