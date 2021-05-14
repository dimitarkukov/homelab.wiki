    sudo openssl genrsa -aes128 -out private.key 2048

    sudo openssl req -new -days 365 -key private.key -out request.csr

    sudo openssl x509 -in request.csr -out certificate.crt -req -signkey private.key -days 365

    