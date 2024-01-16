# Objectifs

![image-20240116081804554](assets/image-20240116081804554.png)

---

#### Citer les divers composants en présence dans une infrastructure VOIP

![img](assets/image.png)

```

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

```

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
Check pdf ProtocolesVOIP
```

#### Créer, Choisir et modifier des dial-plans sur Asterisk en fonction des CdC

```markdown
# Modifications dans le extention.conf

# Manipulation d'extension

${12345:2} = 345 - Retire les 2 premiers
${12345:-2} = 123 - Retire les 2 derniers
${12345:2:1} = 3 - A partir du 2ème :2, garde :1 
${12345:-3:2} = 34 - A partir du 3ème depuis la fin :-3, garde :2

La personne tape le chiffre avant le = ce qui est après le = est envoyé au Dial

Exemple avec un vrai numéro de tél : 

Si on tape 078'700'49'05 dans le tél
${0787004905} => Dial (SIP/41${EXTEN:1})

# Paternes

« X » : correspond aux chiffres de 0 à 9 
« Z » : correspond aux nombres de 1 à 9
« N » : correspond aux nombres de 2 à 9
« . » : correspond à un ou plusieurs chiffres
« ! » : correspond à zéro ou plusieurs chiffres

10[0-2]x = 1000 -> 1029
_07[6-9]. = mobile en suisse

Exemple utilisation :
exten => _07[6-9]. ,1, Dial (SIP/41${EXTEN:1})@trunk

@trunk l'envoie a la gateway voip
```

#### Expliquer le fonctionnement d'un iPBX open source et propriétaire

```markdown
# iPBX

Registrer : Asterisk
	Contient inteligence DialPlan, UserAgent, Protocoles Supportés, Registrar
	iPBX : Mets en relation les différents tél

Cisco

CdC avec commandes Cisco / Asterisk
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

#### Citer les caractéristiques de fonctionnement de la téléphonie classique et ISDN

```
PDF Téléphonie Classique a check

Téléphonie analogique restreint la QOS, besoin de tension éléctrique, contrairemnt au RJ45 de la téléphonie numérique
la prise RJ11 a quand meme 11 Volt ~

Analog : 2 Fils - Utilisée uniquement utilisé jusqu'a l'ATA, qui traduit en numérique 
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

