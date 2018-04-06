Welcome to the deepwsmeter wiki!

## verbinden met de RPi

De RPi sluit zich automatisch aan op het netwerk van de Nautonomous Server indien deze in de buurt is. De RPi krijgt daarbij een IP adres aangewezen. Dit gebeurt dynamisch dus je kunt niet uitgaan van een statisch IP adres. Om dit adres te vinden log je met je eigen device in op hetzelfde netwerk en voer je het volgende commando uit;

`sudo arp-scan --interface=<interface_name> --localnet`

Je kunt <interface_name> vinden via het commando ifconfig

Zoek naar het IP adres dat hoort bij de RPi (en dus niet je eigen IP adres dat je via ifconfig kunt vinden).

Log in op de RPI via het commando;

`ssh pi@<ip_adres>`

Gebruik het wachtwoord om via SSH in de RPi in te loggen.

Je bent nu verbonden met de RPi

## Bestanden versturen en ontvangen
### Van laptop naar RPi

`scp /path/to/file pi@<ip_adres>:/path/to/file`

### Van RPi naar pc

`scp pi@<ip_adres>:/path/to/file /path/to/file`

