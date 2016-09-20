
#SSL TLS
Afin d'utilisé WebRTC il est nécessaire d'utilisé SSL (Secure Socket Layer) / TLS (Transport Layer Security).
Je vous conseil de suivre le tutorial suivant : [Tutorial ssl](https://datacenteroverlords.com/2012/03/01/creating-your-own-ssl-certificate-authority/) 


Ceux qu'il faut retenir est qu'il est nécessaire de créer une autorité de certification (CA) et de l'installer sur tous les ordinateur qui souhaiterons piloté un Robair. 
Dans le cas où un ordinateur serait amené a piloté plusieurs Robair, il est judicieux de faire une unique CA et de crée les certificat de chaque Robair avec celle-ci. 
A noté également qu'un certificat est lié à une adresse IP. Si un Robair est connecté a un nouveau réseau il faut donc refaire son certificat (device.crt, device.key, device.csr).
