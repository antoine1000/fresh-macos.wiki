<h5 align="center">Rasperry Pi Setup Guide</h5>

#### Installer Raspbian (OS du RPI)
- Téléchargez l'image `.iso` de [Raspbian](https://www.raspberrypi.org/downloads/raspbian/).
- Téléchargez [Etcher](https://etcher.io/), insérez la carte SD ou microSD (avec adaptateur SD) sur l'ordinateur, flashez la carte via Etcher.
- Insérez la carte SD dans le Raspberry Pi, puis démarrez le (branchez l'alimentation).

#### Se connecter via SSH (sans écran)
- Pour se connecter via SSH sans écran, il faut créer un fichier `ssh` sans extension (ex : créer un fichier .txt qui s'appelle `ssh` et supprimer l'extension) et le placer dans le dossier principal (`boot` par défaut) de la carte SD. Cela activera le SSH.
- Branchez votre RPI à votre box internet via un cable Ethernet
- Ensuite, rendez-vous à l'adresse `192.168.1.1` (IP locale) sur laquelle, avec les identifiants de box, vous pourrez détecter l'IP de votre RPI.
- Via PuttY sur Windows, ou via un terminal, vous pouvez vous connecter à votre RPI en SSH. Tapez `pi@IPDURASP` (`IPDURASP` étant l'adresse IP du Raspberry : `192.168.1.15` par exemple) 
- Un mot de passe vous sera demandé. Tapez `raspberry` (mdp par défaut).
- Vous êtes connecté en SSH. Pour être sur que le SSH soit bien activé, tapez `sudo raspi-config`. Une fenêtre apparaît, allez sur la ligne 5 `Interfacing Options`, puis activez le SSH.

#### Se connecter en WiFi (sans écran)
- Connectez-vous en SSH au RPI, puis tapez `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`. Cela ouvrira l'éditeur de texte `nano` qui vous permettra de modifier les paramètres.
- Modifiez le fichier en ajoutant (ou complétant) les lignes suivantes :

```
network={
ssid="YOURSSID" 
psk="YOURPASSWORD"
# Protocol type can be: RSN (for WP2) and WPA (for WPA1)
proto=WPA
```
- `YOURSSID` = le nom de votre box WiFi ; `YOURPASSWORD` = le mot de passe de votre box ; pour `proto`, vérifiez si votre mot de passe est en WPA ou WPA2 dans les réglages de votre box (toujours à l'adresse `192.168.1.1`)

- Faites `CTRL + O` pour enregistrer, `ENTER` pour valider, puis `CTRL + X` pour quitter l'éditeur `nano`.
- Redémarrez le Raspberry en tapant la commande suivante : `sudo reboot`
- Déconnectez le cable Ethernet, puis retournez sur `192.168.1.1` sur votre navigateur internet.
- Vérifiez que votre Raspberry Pi est connecté à la WiFi (⚠️ Son adresse IP aura normalement changé, connectez vous en SSH comme avant en modifiant l'adresse IP du Raspberry)

#### Ecran VGA + Raspberry Pi (avec adaptateur HDMI)
- [Config Wiki](http://elinux.org/RPiconfig)
- [Screen Config HDMI-VGA](https://thepihut.com/blogs/raspberry-pi-tutorials/34512708-troubleshooting-a-raspberry-pi-hdmi-vga-adapter)

Pour faire fonctionner un vieil écran VGA avec le Raspberry Pi, il faut se procurer un adaptateur **actif** de VGA vers HDMI. Ensuite, il faut modifier le fichier `config.txt` qui se trouve à la racine du Raspberry. Par exemple, j'ajoute les lignes suivantes à la fin du fichier (configuration perso, à customiser selon les écrans) : 

```
hdmi_ignore_edid=0xa5000080
hdmi_drive=2
hdmi_group=2
hdmi_mode=36  //changez en fonction de la résolution de l'écran, voir lien ci-dessous
```

[config.txt options](https://www.raspberrypi.org/documentation/configuration/config-txt/video.md)

#### Jouer une vidéo en boucle
- Lancez le terminal, avec la commande `cd` dirigez-vous à l'emplacement de la vidéo sur le raspberry pi, par exemple : 

```cd /home/pi/Pictures```

- Avec omxplayer, lancez la vidéo avec les options suivantes (en boucle (`--loop`) + pas d'informations écrites au début de la vidéo (`--no-osd`) + fond noir (`--blank`) : 

```omxplayer --loop --no-osd --blank [NOMDELAVIDEO].mp4```
