# Jeep Fire Launcher

Écran d'accueil simple pour Fire TV : de grandes tuiles, l'heure, et rien d'autre. Projet personnel, sans lien avec Amazon ni avec la marque Jeep.

## Installer

Il faut une Fire TV sous Android (Fire OS 6 ou plus récent), pas sous Vega OS. Essayé sur une seule Fire TV Stick 4K Max (Fire OS 8).

### Avec un PC Windows (recommandé)

Le PC doit être sur le même réseau que la Fire TV. Il ne sert qu'une fois.

1. Sur la Fire TV : Paramètres, Ma Fire TV, À propos. Appuyer sept fois sur le nom de l'appareil, puis activer le débogage ADB dans « Options pour développeurs ». Noter l'adresse IP dans À propos, Réseau.
2. Sur le PC : télécharger [installateur-windows.zip](https://github.com/Jeep85-GH/jeep-fire-launcher/releases/download/v1.2.2/installateur-windows.zip), puis clic droit, « Extraire tout ».
3. Dans le dossier extrait, double-cliquer sur `Installer.cmd` et suivre les questions. Si Windows affiche un avertissement : « Informations complémentaires », puis « Exécuter quand même ».
4. Accepter le débogage sur la télé quand le message apparaît.
5. Choisir les applications avec la tuile « + », puis couper le débogage ADB.

L'installateur télécharge `adb` depuis le site de Google s'il manque, et la dernière version du launcher. Il autorise aussi l'ouverture automatique.

### Sans PC, avec Downloader

1. Dans l'application Downloader, ouvrir cette adresse :

   `https://github.com/Jeep85-GH/jeep-fire-launcher/releases/latest/download/jeep-fire-launcher.apk`

2. Installer, ouvrir, puis choisir les applications avec la tuile « + ».

Sans la suite, le launcher ne s'ouvre pas tout seul.

## Ouverture automatique, à la main

Inutile après l'installateur Windows. Pour s'afficher à l'allumage et avec la touche Maison, l'application a besoin d'une autorisation, à donner une seule fois depuis un ordinateur avec `adb`. Activer d'abord le débogage ADB sur la Fire TV, puis :

```bash
adb connect <ip-fire-tv>:5555
```

```bash
adb shell settings get secure enabled_accessibility_services
```

Si la réponse est `null` ou vide :

```bash
adb shell settings put secure enabled_accessibility_services fr.jeep85.launcher/fr.jeep85.launcher.HomeWatcherService
```

```bash
adb shell settings put secure accessibility_enabled 1
```

Si d'autres services sont déjà listés, les garder : les écrire d'abord, puis `:`, puis celui-ci. Couper ensuite le débogage ADB.

L'ouverture automatique se coupe et se remet dans les réglages de l'application.

## Mettre à jour

Réglages, puis OK sur « Mise à jour » : un premier OK cherche, un second installe. L'écran se ferme pendant l'installation. Il revient tout seul si l'ouverture automatique a été autorisée ; sinon, rouvrir l'application. Les tuiles et l'autorisation sont conservées.

La première fois, la Fire TV demande d'autoriser Jeep Fire Launcher à installer des applications inconnues : choisir « Paramètres », l'activer, puis Retour. On peut aussi le faire à l'avance dans Paramètres, Ma Fire TV, Options pour développeurs, Installer des applications inconnues.

## Vie privée

L'application n'enregistre que la liste des tuiles et les réglages, sur l'appareil. Elle ne se connecte qu'à GitHub, quand on appuie sur « Mise à jour ». Le service d'accessibilité repère l'accueil Amazon ; il ne lit pas le contenu de l'écran.
