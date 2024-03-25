In order to perform Signing and Notarization we need to use "Developer ID Application" certificate. This can be created by the account holder. 

Once the certificate is created open your terminal and encode the certificate to base64, you can also copy it to the clipboard at the same time by running: 

base64 -i Certificates.p12 | bcopy

Go to your Github project and navigate to Settings -> Secrets where you can add new secrets. Create a new repository secret, I’ve called it MACOS_CERTIFICATE, and paste the encoded certificate. Create another secret name, for example MAOS_CERTIFICATE_PWD, where you store the certificate password (created by or someone else).

![image](https://github.com/SasView/sasview/assets/4189922/eef599ec-9c5f-4e86-a12c-aad92bef05df)
