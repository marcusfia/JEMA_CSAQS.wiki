# Hardware User Guide

***

## General Setup / Flashing Your MCU

_to be implemented by hardware team_

***

## Security: How to create and load certificates to the device.


#### After adding your device to AWS IoT Core, select the certificates option in the IoT Core menu and click 'Create Certificate'.

<kbd>
    <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/cert_1.png" width="100%" />
</kbd>

***

#### Upon successful creation of certificates, download only the "Certificate for this thing" and the private key file.  Then click the link to download the 'root CA for AWS IoT'.

<kbd>
    <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/cert_2.png" width="100%" />
</kbd>

***


#### Here you will only need to download the file: Amazon Root CA 1 (circled in the screen capture)

<kbd>
    <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/cert_3.png" width="100%" />
</kbd>

***

#### After downloading the three files, store them in a folder on your computer and open the folder location in a command prompt. Run Openssl by typing 'openssl'. If you do not have OpenSSL installed, you can find instructions to install it on windows here: [https://tecadmin.net/install-openssl-on-windows/](https://tecadmin.net/install-openssl-on-windows/). Will OpenSSL running, run the first of 3 commands: `openssl x509 -in xxx-certificate.pem.crt -out cert.der -outform DER` 

<kbd>
    <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/cert_4.png" width="100%" />
</kbd>

***

#### Then for private key, run `rsa -in xxx-private.pem.key -out private.der -outform DER` and finally for the certificate authority cert: `x509 -in AmazonRootCA1.pem -out ca.der -outform DER`

#### You should now see three new files in the folder: "ca", "cert", and "private".

<img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/cert_5.png" width="100%" />

***

#### Next, navigate to your directory that you have the CSAQS firmware installed in. Create a data folder if the directory does not have one. It should look like this:

</kbd>
     <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/cert_6.png" width="100%" />
<kbd>

***

#### Copy the three files into this directory.

<kbd>
    <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/cert_7.png" width="100%" />
</kbd>

#### Open the Arduino IDE. The next step will be to load the certificates to the device. To do this step you will need to have the ESP8266 Filesystem Loader installed. A great guide to install this is located at [https://randomnerdtutorials.com/install-esp8266-filesystem-uploader-arduino-ide/](https://randomnerdtutorials.com/install-esp8266-filesystem-uploader-arduino-ide/). After installation, you will see the "ESP8266 Sketch Data Upload" option in the Tools menu. Select this option with your device connected.

<kbd>
    <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/dataupload.png" width="100%" />
</kbd>

### Your device will now have all 3 files on it necessary to connect to IoT Core securely. 

***

