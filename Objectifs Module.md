# Objectifs

![image-20240116081804554](assets/image-20240116081804554.png)

---

#### Citer les divers composants en présence dans une infrastructure VOIP

![img](assets/image.png)

```
PSTN/POTS : Public Switched Telephone Network / Plain Old Telephone Service 
LAN : Réseau local
WAN : Réseau distant
Voip Gateway : 
Router NAT
SIP Proxy
UA - User Agent : Téléphone user
Registrar : iPBX / Asterisk
SIP Account : 
ATA : Analog Telephone Adapter
Numéro E164 : 
```



#### Citer et décrire les cas d'utilisation de différents codecs , ainsi que leur avantages et inconvénients

**##** **Exemple Codecs**

| codec       | Bande passante utilisé, avec header | théorique | délai | qualité |
| ------------------ | ---------------------- | ---------- | ----- | ------- |
| LAN{G711a     | 85 kbit/s       | 64 kbit/s |    | >20%  |
| LAN{G711u     | 85 kbit/s       | 64 kbit/s |    | >20%  |
| WAN{G723 (licence) |            | 5-7 kbit/s |    | >50%  |
| WAN{G729 (free)  |            | 8 kbit/s  |    |     |

```markdown
# Cas d'utilisation de différents codecs

Quels codecs utilisés et pourquoi ?
- Mauvais ligne etc, pas utiliser un codec qui a une bande passante théorique nécessaire élevée (64kbit) au lieu d'une plus limitée (5-7kbit)

Les codecs VoIP sont des algorithmes utilisés pour la compression et la décompression des données audio lors des appels VoIP.

Ce qui transforme l'analogique en numérique est la puce DAC, convertiseur analog -> digital ou digital -> analog

# Avantages et inconvénients
Certains sont très précis avec une très bonne qualité de voix mais demande beaucoup de bande passante, alors que d'autres sont plus laxistes et tolère pas mal de pertes (>50%) avec très peu de débit

Tableau en dessous pour plus d'info, en anglais sorry les niveau 1
```

##### Common VoIP Codecs

| **Codec** | **Bandwidth/kbps** | **Comments**                                                 |
| --------- | ------------------ | ------------------------------------------------------------ |
| G.711     | 64                 | Delivers precise speech transmission. Very low processor requirements. Needs at least 128 kbps for two-way. It is one of the oldest codecs around (1972) and works best in high bandwidth, which makes it a bit obsolete for the internet but still good for LANs. It gives a MOS of 4.2 which is quite high, but optimal conditions have to be met. |
| G.722     | 48/56/64           | Adapts to varying compressions and bandwidth is conserved with network congestion. It captures ranges of frequency twice as large as G.711, resulting in better quality and clarity, close to or even better than with PSTN. |
| G.723.1   | 5.3/6.3            | High compression with high-quality audio. Can use with dial-up and with low bandwidth environments, since it works with a very low bit rate. It, however, requires more processor power. |
| G.726     | 16/24/32/40        | An improved version of G.721 and G.723 (different from G.723.1). |
| G.729     | 8                  | Excellent bandwidth utilization. Error-tolerant. This one is an improvement over others of similar naming, but it is licensed, meaning not free. End users indirectly pay for this license when they buy hardware (phone sets or gateways) that implement it. |
| GSM       | 13                 | High compression ratio. Free and available in many hardware and software platforms. The same encoding is used in GSM cellphones (improved versions are often used nowadays). It offers a [MOS](https://www.lifewire.com/measure-voice-quality-3426718) of 3.7, which is not bad. |
| iLBC      | 15                 | Stands for Internet Low Bit Rate Codec. It has now been acquired by Google and is free. Robust to packet loss, it is used by many VoIP apps, especially those with open source. |
| Speex     | 2.15 / 44          | Minimizes bandwidth usage by using variable bit rate. It is one of the most preferred codecs used in many VoIP apps. |
| SILK      | 6 to 40            | SILK has been developed by Skype and is now licensed out, being available as open-source freeware, which has made many other apps and services use it. It is a base for the newest codec named Opus. [WhatsApp](https://www.lifewire.com/what-is-whatsapp-all-about-4781062) is an example of an app using the Opus codec for voice calls. |



#### Citer et décrire les cas d'utilisation de différents protocoles de VOIP, ainsi que les avantages et inconvénients

```markdown
# Cas d'utilisation de différents protocoles de VOIP
Un des premiers était le H.323, téléphonie classique numérique

SIP : Session Initiation Protocole SIP v2
- Flux SIP, fait des commandes ; OK,RINGING,OK,ACK,BYE,OK
- Le flux de voix passe dans un autre socket, le flux RTP, avec les codecs pour passer la voix de analogique en numérique

IAX : Protocole natif de Asterisk
MGCP : Ancien protocole de la téléphonie numérique
Skinny : Protocole Cisco

# Avantages et inconvénients
Check pdf ProtocolesVOIP pour détails, tableau résumé en dessous
```

|                                              | H323                                                         | SIP                                                          | MGCP                                                         | IAX                                 |
| -------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------------------------- |
| Inspiration                                  | Téléphonie                                                   | HTTP                                                         |                                                              |                                     |
| Nombres d'échanges pour établir la connexion | 6 à 7 aller-retour                                           | 1 à 5 aller-retour                                           | 3 à 4 aller-retour                                           | 3 à 4 aller-retour                  |
| Complexité                                   | Elevée                                                       | Faible                                                       | Elevée                                                       | Faible                              |
| Adaptabilité / Modularité protocolaires      | Faible                                                       | Elevée                                                       | Modérée                                                      |                                     |
| Implémentation de nouveaux services          | NON                                                          | OUI                                                          | NON                                                          |                                     |
| Adapté à Internet                            | NON                                                          | OUI                                                          | NON                                                          |                                     |
| Protocoles de transport                      | TCP                                                          | TCP ou UDP                                                   | TCP ou UDP                                                   |                                     |
| Coût                                         | Elevé                                                        | Faible                                                       | Modéré                                                       |                                     |
| Avantages                                    | \- Maturité du protocole  (Version 4)<br />\- Beaucoup de constructeur s utilisent H323 | \- Interopérabili té très bonne<br />- Bonne gestion de la mobilité | \- Bien pour  les opérateurs voulant faire du RTC-IP- RTC ou RNISIP-RNIS | \- Support le NAT                   |
| Inconvénients                                | \- Manque d’inter-opérabilité entre les différentes  implémentations<br />\- Difficultés avec les FireWall<br />\- Support des fonctions avancées de  la téléphonie  très complexe | \- En pleine maturation<br />- Problème avec la  translation d’adresses | \- Service supplémenta ire de téléphonie inexistant<br />- En pleine maturation | - Le flux voix passe par le serveur |



#### Créer, Choisir et modifier des dial-plans sur Asterisk en fonction des CdC

```markdown
# Modifications dans le extention.conf

# Manipulation d'extension

${12345 aka variable EXTEN}

${12345:2} = 345 - Retire les 2 premiers
${12345:-2} = 123 - Retire les 2 derniers
${12345:2:1} = 3 - A partir du 2ème :2, garde :1 
${12345:-3:2} = 34 - A partir du 3ème depuis la fin :-3, garde :2

La personne tape le chiffre avant le = ce qui est après le = est envoyé au Dial

Exemple avec un vrai numéro de tél : 

Si on tape 078'700'49'05 dans le tél
${0787004905} => Dial (SIP/41${EXTEN:1})

# Paternes

« X » : correspond aux nombres entre 0 à 9 
« Z » : correspond aux nombres entre 1 à 9
« N » : correspond aux nombres entre 2 à 9
« . » : correspond à un ou plusieurs chiffres
« ! » : correspond à zéro ou plusieurs chiffres
« _ » : obligé de commencer par après le _

10[0-2]x = 1000 -> 1029
_07[6-9]. = mobile en suisse

Exemple utilisation :
exten => _07[6-9]. ,1, Dial (SIP/41${EXTEN:1})@trunk

@trunk l'envoie a la gateway voip
```

#### Expliquer le fonctionnement d'un iPBX open source et propriétaire

```markdown
# iPBX

iPBX => Contient toute l'inteligence du sip,extention, dial plan etc

Exemples

Registrer : Asterisk
	Contient inteligence DialPlan, UserAgent, Protocoles Supportés, Registrar
	iPBX : Mets en relation les différents tél
Cisco 

CdC avec commandes Cisco / Asterisk
```

```markdown
# Différences 
> Réponse ChatGTP faites quand même gaffe

## iPBX sur open source
Installation :
Un iPBX open source basé sur un logiciel comme Asterisk peut être installé sur un serveur dédié ou une machine virtuelle.

Configuration :
L'utilisateur configure l'IPBX en définissant les extensions, les utilisateurs, les groupes, les règles d'acheminement des appels, etc., via une interface web ou des fichiers de configuration.

Intégration matérielle :
L'IPBX open source peut fonctionner avec une variété de matériels, y compris des téléphones IP, des passerelles VoIP, des cartes téléphoniques, etc.
Les protocoles standards tels que SIP (Session Initiation Protocol) sont souvent utilisés pour la communication entre les périphériques.

Gestion des appels :
L'IPBX gère les appels en utilisant des règles configurées, acheminant les appels vers les extensions appropriées, voire vers des serveurs VoIP externes si nécessaire.

Fonctionnalités :
Les fonctionnalités peuvent inclure la messagerie vocale, la conférence téléphonique, la supervision des appels, la détection des appels frauduleux, etc.
Des modules ou des add-ons peuvent être ajoutés pour étendre les fonctionnalités.

## IPBX Propriétaire :
Installation :
Un IPBX propriétaire est fourni sous forme de matériel et de logiciel intégrés.
L'installation peut impliquer la configuration initiale de l'IPBX par un technicien du fournisseur.

Configuration :
La configuration se fait généralement à l'aide d'une interface utilisateur propriétaire fournie par le fabricant.
L'utilisateur peut définir des paramètres tels que les extensions, les autorisations, les règles d'acheminement, etc.

Matériel intégré :
Les IPBX propriétaires sont souvent livrés avec du matériel spécifique, y compris des cartes téléphoniques, des processeurs spécialisés, etc.

Assistance technique :
Les utilisateurs bénéficient généralement d'une assistance technique du fournisseur en cas de problèmes ou de mises à niveau logicielles.

Fonctionnalités intégrées :
Les fonctionnalités sont souvent préintégrées dans le système, et des mises à jour peuvent être fournies par le fabricant.
Les options de personnalisation peuvent être limitées par rapport à un IPBX open source.
```

#### Appliquer une configuration sur une infra Cisco pour répondre à un CdC (Physique)

```markdown
# Config Louc Cisco Physique

## Router

### DHCP
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.20.1 192.168.20.9
!
ip dhcp pool DATA_SCOPE
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1 
!
ip dhcp pool VOICE_SCOPE
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1 
 option 150 ip 192.168.20.1 
 
 ### Interface config
 interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 
 ## Vlans
 vlan 10
 name Data
 vlan 20
 name Voice
 
 ### Créer ignes téléphoniques
 ephone-dn  1
 number 2000
!
!
ephone-dn  2
 number 1000
!         
!
ephone-dn  3
 number 3000
 
 ### Ajouter des téléphones
 ephone  1
 mac-address 0015.F9ED.436D
 type 7960
 button  1:1
!
!
!
ephone  2
 mac-address 0015.F9ED.47B9
 type 7960
 button  1:2
 
 ## Switch
 ### Config interface
 interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
 spanning-tree portfast
!
!
interface GigabitEthernet0/1
 switchport mode trunk
!
```

#### Calculer une bande passante nécessaire pour optimiser une infrastructure VOIP

```markdown
# Calcul a faire 

Codec - Gère la partie voix (DATA), ajoute un en-tête en plus qui charge plus la bande passante

Dans cet exemple le header fait 224 bits
Le codec envoie des paquets toutes les 20ms
64kbits = le codec genere ce DATA toute les 20ms

20 ms = 0.02 secondes
1 seconde / 0.02 = 50
Donc il envoie des paquets 50 fois par seconde

HEADER | DATA
224 bits * 50 fois/sec (20ms)

Header = 11,2 kbits 

=> total : 64kbits/s + 11,2kbits/s = 75,2kbits/s
```

![image-20240116101227293](assets/image-20240116101227293.png)

---

```
Les codecs les plus souvent utilisés sont : G.711, G.729, GSM, G.722, G.723.1.

Noter qu’un appel voix est composé de la partie signalisation et du flux audio.

Le flux audio est constitué de l’entête (Ethernet/IP/UDP/RTP), le FCS et la partie voix.
```

![img](assets/1520212519338.jpeg)

```
Sachant que la signalisation consomme une faible bande passante, la bande passante d’un appel voix sur IP se résume à la somme des bande passante de l’entête et de la partie voix.
```

![img](assets/1520215551581.jpeg)

```
La bande passante- de la partie audio égale au débit binaire du codec utilisé. Elle varie alors selon le codec utilisé comme indiqué sur le tableau ci après :
```

![img](assets/1520240768900.jpeg)

```
L’entête a une taille fixe de 58 octets. La bande passante se calcule selon le codec comme suit : La Bande Passante pour l’entête= Taille de l’entête * PPS

PPS= PPS représente le nombre de paquets par seconde devant être transmis pour assurer le débit binaire du Codec. Par exemple pour une communication G.711 avec une charge utile vocale par paquet de 160 octets, 50 paquets par seconde devront être transmis pour respecter le débit de 64 Kbit/s [50 pps = (64 Kbps) / (160 octets par paquet)].

Exemple de Calcul pour le G.711 :

La bande passante totale utilisée par un appel= (58850) .10 -3+ 64=87.2 Kbps.

Ce qui implique, pour une minute d’appel 5.2 Mbits est utilisée.
```

#### Citer les caractéristiques de fonctionnement de la téléphonie classique et ISDN

```
PDF Téléphonie Classique a check

Téléphonie analogique restreint la QOS, besoin de tension éléctrique, contrairemnt au RJ45 de la téléphonie numérique
la prise RJ11 a quand meme 11 Volt ~

Analog : 2 Fils - RJ11 + Alim : Utilisée uniquement utilisé jusqu'a l'ATA (Analog Telephone Adapter), qui traduit en numérique
Voip : 1 fils - RJ45 avec Power Over Ethernet
```

#### Evaluer des infrastructures, proposer et identifier différents problèmes potentiels au niveau de la sécurité et de la QOS

```
QOS = Quality of Services, prioritée de trafic

Schéma, check banda passante, nb clients etc

```

#### Analyser et déduire différentes information d'une communication VOIP

```
Wireshark communication

Fichier Wireshark a analyser
```

