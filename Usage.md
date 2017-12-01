After installing WsdlToClass the command becomes available in the ```vendor/bin``` folder. 

As an example, wanting to implement the IP address to location web service offered by Cdyne available at http://ws.cdyne.com/ip2geo/ip2geo.asmx?WSDL which should be outputted into ```src/IpGeolocation/Soap``` with the namespace IpGeolocation\Soap using the PHP7 template run the following command:
```
$ ./vendor/bin/wsdltoclass wsdltoclass:generate http://ws.cdyne.com/ip2geo/ip2geo.asmx?WSDL --destination src/IpGeolocation/Soap --template php7  --namespace="IpGeolocation\Soap"
