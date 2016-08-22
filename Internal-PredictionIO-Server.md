Internal PredictionIO server is on the server 192.168.50.118, which is the VM machine on server 192.168.50.116. Please follow the instructions below to setup the internal PredictionIO server.

1. Upload all the files in folder `PredictionIO` into folder `/var/PredictionIO.src` on the server.
2. SSH to the server with root credential.
3. Navigate to `/var/PredictionIO.src`
4. Execute command `find . -type f -exec dos2unix {} \;` 

