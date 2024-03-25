In order to perform Signing and Notarization we need to use "Developer ID Application" certificate. This can be created by the account holder. 

Once the certificate is created open your terminal and encode the certificate to base64, you can also copy it to the clipboard at the same time by running: 

base64 -i Certificates.p12 | bcopy