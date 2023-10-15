# Welcome to the ioBroker.SmartMeter wiki!

***

## Top Anleitungen
Bitte unbedingt lesen!  
Hier wird so gut wie alles erklärt.  
https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/  
https://hessburg.de/tasmota-wifi-smartmeter-konfigurieren/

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
Anschluss Lesekopf:  
Das RX Signal des Lesekopfes muss an einem bestimmten GPIO angeschlossen werden.  
Standard ist GPIO 3 (RX).  
Der GPIO kann aber im Tasmota SML Script geändert werden.  
https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/#4d

ESP8266 Pinout Reference  
https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/

Der zum Flashen benötigte Treiber "CH340" kann hier heruntergeladen werden:  
https://www.wemos.cc/en/latest/ch340_driver.html

## Tasmota flashen
Video-Anleitung:  
https://www.youtube.com/watch?v=RbyXqJiBC8Q

Software Tasmotizer herunterladen.  
https://github.com/tasmota/tasmotizer

Tasmota Image herunterladen.  
Für den Wemos D1 Mini das 4M+ Flash Image.  
https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/#Downloads

Falls im WLAN ein MAC-Filter verwendet wird, bitte gleich die in Tasmotizer angezeigt MAC merken.

## Tasmota konfigurieren
Komplette Anleitung:  
https://hessburg.de/tasmota-wifi-smartmeter-konfigurieren/

WLAN konfigurieren:  
https://hessburg.de/tasmota-wifi-smartmeter-konfigurieren/#wlan_konfigurieren

Ersteinrichtung:  
https://hessburg.de/tasmota-wifi-smartmeter-konfigurieren/#ersteinrichtung



Test-Ausleseskript
==================================================
`>D`
`>B`
`=>sensor53 r`
`>M 1`
`+1,3,s,0,9600,Haus`
`#`
==================================================
