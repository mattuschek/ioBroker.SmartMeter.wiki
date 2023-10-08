# Welcome to the ioBroker.SmartMeter wiki!

***

## Top Anleitung. Bitte unbedingt lesen.
[https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/](https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/)
https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/

## Zwei mögliche Leseköpfe mit WLAN
Hichi IR Lesekopf mit 1,5m Kabel und Wemos D1 Mini
(WLAN kann außerhalb Zählerkasten platziert werden)
https://www.ebay.de/itm/314727468492

Hichi IR WIFI Lesekopf
(WLAN direkt im Lesekopf, deshalb WLAN innerhalb Zählerkasten)
https://www.amazon.de/dp/B0CH95T7X4/

Ich habe den "Hichi IR Lesekopf mit 1,5m Kabel und Wemos D1 Mini" gekauft:
https://www.ebay.de/itm/314727468492

## Benötigte ioBroker-Adapter
"Sonoff" - Zum Auslesen der Daten vom IR Lesekopf mit Tasmota.

## Wemos D1 Mini
Das RX Signal des Lesekopfes muss an einem bestimmten GPIO angeschlossen werden.
Standard ist GPIO 3.
Der GPIO kann aber im Tasmota SML Script geändert werden.
https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/#4d
ESP8266 Pinout Reference:
https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/
