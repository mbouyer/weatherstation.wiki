# Connected weather station

Le point de départ de ce projet est un estétique afficheur girouette/anémomètre Vetus:
![Afficheur Vetus](https://github.com/mbouyer/weatherstation/raw/main/hardware/images/vetus.jpg)

Le matériel ayant plus de 30 ans, les pièces de l'aérien ne sont plus disponibles. L'idée est donc de refaire une électronique pour interfacer cet afficheur (analogique) avec un aérien récent. Nous en profiterons pour ajouter des capteurs de pluie/température/humidité/pression, enregistrer les données et les rendre disponible sur internet.

Les capteurs utilisés sont:
* girouette/anémomètre: capteur [V2 Nasa Marine avec sortie NMEA0183](https://www.nasamarine.com/product/tactical-wind-mast-sensor/).
* capteur de pluie: [pluviomètre à godet](https://www.lextronic.fr/pluviometre-a-godet-27641.html)
* capteur extérieur température/humidité: [sonde sht20](https://www.lextronic.fr/sonde-de-temperature-et-humidite-sht20-sen0257-40695.html), associé à un [abri à coupelles](https://www.universmeteo.com/thermometre/sondes-thermo-hygro/fiche/abri)
* capteur intérieur tempérarture/humidité/pression: [module BME280](https://www.lextronic.fr/module-capteur-meteo-bme280-51687.html)

L'électronique est constituée de plusieurs modules connectés par un bus CAN (déjà utilisé pour mon [pilote automatique](https://github.com/mbouyer/canbus_autopilot), il y a donc des circuits et du code réutilisable). Les capteurs et l'afficheur Vetus sont interfacés par un pic18f26k80,
ainsi que l'alimentation avec batterie de sauvegarde. L'archivage et la connection internet se fait via une carte [Olimex A20-lime2](https://www.olimex.com/Products/OLinuXino/A20/A20-OLinuXino-LIME2/open-source-hardware) (utilisée pour mon [traceur de cartes](https://github.com/mbouyer/marine_chartplotter)), qui dispose également d'un petit afficheur LCD pour affichage local. Pour des raisons de cout et de simplicité des cables ethernet RJ45 seront utilisés pour le bus CAN et l'alimentation (voir aussi [CAN sur RJ45](https://github.com/mbouyer/weatherstation/wiki/CAN-sur-RJ45)).

### Module capteur
ce module collecte les données des capteurs extérieurs et les transmets sur le bus CAN.
* le capteur NASA marine envoie des trames NMEA0183, elles sont lues par une UART du pic18. La sortie du capteur est en RS232, un transistor permet l'adaptation au niveau TTL de l'UART. La partie TX de l'UART n'est pas utilisée.
* le pluviomètre ferme un contact à chaque bascule du godet. Le contact est connecté (avec une résistance pull-up et un condensateur de filtrage) à T1CKI du pic18. Le compteur timer1 sera donc incrémenté à chaque bascule du godet, chaque bascule correspondant à 0.2794 mm de précipitation.
* le thermomètre/hygromètre SHT20 est connecté par I2C.
Le module étant situé à l'extérieur, une prise RJ45 étanche est utilisée.

### module vetus
ce module reçoit les informations de vent sur le bus CAN et les convertis pour l'afficheur Vetus:
* la vitesse est convertie en courant via un convertisseur I2C digital/analogique MCP4706 et une résistance. La pleine échelle (50 noeuds)   corresponds à 1mA. La résistance interne est de 300ohms, une résistance de 1,74kohms est ajoutée en série pour adapter l'échelle à la référence de tension du MCP4706 (2.048V).
* la direction est affichée via 8 LEDs.

### module Power
ce module fournit l'énergie au bus CAN. Une petite batterie AGM 12V est utilisée en tampon en cas de coupure éléctrique (la station météo devient intéressante en cas de tempête - et en cas de tempête il y a souvent des coupures EDF). Le module est alimenté en 12V par une alimentation externe. Un convertisseur step-up permet d'atteindre les tensions nécessaire à la recharge de la batterie: 14.5 pendant la charge, puis 13.8 en fonctionnement normal. Un transistor NMOS dans la boucle de régulation du convertisseur DC/DC permet de passer de l'une à l'autre.
La batterie est surveillée par un circuit INA226 qui permet de mesurer précisement tension et courant circulant dans la batterie (il est un peu luxueux ici, mais je voulais tester un INA226). Un circuit de transistors permet d'isoler la batterie en cas de problème (surtention, surchauffe, décharge profonde, ...). La température de la batterie est mesurée par une thermistance. L'ensemble est géré par un pic18, qui transmet l'état de la batterie sur le bus CAN.

### module centrale
ce module est une carte fille pour la carte A20-lime2. Elle convertit le 12V du bus CAN en 5V pour la lime2, et fournit les interfaces:
* à un afficheur LCD MDCOG240128B6W, via une interface SPI (et quelque GPIO pour le reset, DATA/controle, ...)
* à un clavier de 5 boutons pour le contrôle de l'affichage, via le convertisseur analogique/numérique LRADC0 du A20
* à une horloge RTC MCP7940N via I2C, pour conserver la date et l'heure en cas de coupure (la lime2 n'a pas de RTC sauvegardée par pile)
* au thermomètre/baromètre/hygromètre BME280, via I2C
* au bus CAN (via le contrôleur CAN du A20)
