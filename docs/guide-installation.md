# Installer Lignée

[English](installation-guide.md)

Ce guide explique comment installer Lignée sur votre ordinateur, ce que vous verrez la première fois, où sont rangés vos arbres, comment nous faire vos retours et comment désinstaller.

Lignée fonctionne **sans internet** : elle ne se connecte jamais, n’envoie rien et ne demande pas de compte. Vos arbres
restent sur votre ordinateur.

## 1. Télécharger le bon fichier

Les fichiers de la dernière version sont sur la [page de téléchargement](https://github.com/sejrenrad/lignee/releases/latest).

| Votre ordinateur | Le fichier à prendre |
|---|---|
| **Windows** 10 ou 11 | [`Lignee-Windows-installation.exe`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Windows-installation.exe) (ou [`Lignee-Windows-portable.exe`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Windows-portable.exe) pour l’essayer sans l’installer, depuis une clé USB par exemple) |
| **Mac** acheté depuis fin 2020 (puce Apple M1, M2, M3…) | [`Lignee-macOS-arm64.dmg`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-macOS-arm64.dmg) |
| **Mac** plus ancien (processeur Intel) | [`Lignee-macOS-x64.dmg`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-macOS-x64.dmg) |
| **Linux** Ubuntu, Debian, Linux Mint | [`Lignee-Linux-amd64.deb`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Linux-amd64.deb) |
| **Linux**, autres distributions | [`Lignee-Linux-x86_64.AppImage`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Linux-x86_64.AppImage) |

Pour savoir quel Mac vous avez : menu  › « À propos de ce Mac ». Si la ligne « Puce » dit « Apple M… », prenez
`arm64` ; si une ligne « Processeur » dit « Intel », prenez `x64`.

## 2. Installer

Lignée n’est **pas signée** : nous n’avons pas acheté les certificats qui permettent à
Windows et au Mac de reconnaître l’éditeur. Votre système va donc vous prévenir qu’il ne connaît pas le logiciel. C’est
normal ; voici comment passer outre.

### Windows

1. Double-cliquez sur `Lignee-Windows-installation.exe`.
2. Une fenêtre bleue s’affiche : **« Windows a protégé votre ordinateur »** (Microsoft Defender SmartScreen a empêché
   le démarrage d’une application non reconnue).
3. Cliquez sur **« Informations complémentaires »** (le lien sous le texte). La fenêtre indique alors
   « Éditeur : Éditeur inconnu ».
4. Cliquez sur **« Exécuter quand même »**.
5. Le programme d’installation s’ouvre. Choisissez **« Juste pour moi »** (pas besoin d’être
   administrateur), gardez le dossier proposé, puis **Installer**.
6. Lignée est dans le menu Démarrer et sur le bureau.

Si votre navigateur (Edge, Chrome) bloque le téléchargement lui-même (« Ce fichier n’est pas téléchargé
fréquemment ») : dans la liste des téléchargements, cliquez sur « … » à côté du fichier › **« Conserver »**, puis
« Afficher plus » › **« Conserver quand même »**.

Si votre antivirus met le fichier en quarantaine, prévenez-nous : il le prend à tort pour un programme dangereux,
parce qu’il n’est pas signé.

### Mac

1. Double-cliquez sur le fichier `.dmg`. Une fenêtre s’ouvre avec l’icône de Lignée et le dossier Applications.
2. **Glissez l’icône de Lignée sur le dossier Applications.** Fermez la fenêtre, puis éjectez « Lignée » dans
   la barre latérale du Finder.
3. Ouvrez Lignée depuis le dossier Applications (ou le Launchpad). Le Mac affiche : **« Impossible d’ouvrir
   « Lignée », car Apple ne peut pas vérifier qu’il ne contient pas de logiciel malveillant »** (ou « …provient d’un
   développeur non identifié »). Cliquez sur **« OK »** ou **« Terminé »** (surtout pas « Placer dans la corbeille »).
4. Ouvrez **Réglages Système › Confidentialité et sécurité**. Descendez jusqu’à la rubrique « Sécurité » : une ligne
   dit « L’ouverture de « Lignée » a été bloquée… ». Cliquez sur **« Ouvrir quand même »**, puis confirmez avec votre
   mot de passe (ou Touch ID).
5. Une dernière fenêtre demande si vous voulez l’ouvrir : **« Ouvrir quand même »**. Les fois suivantes, Lignée
   s’ouvre normalement.

Sur un macOS plus ancien (Ventura 13 ou avant), il suffit souvent de faire un **clic droit** (ou Ctrl + clic) sur
Lignée dans Applications › **« Ouvrir »**, puis « Ouvrir » dans la fenêtre qui suit.

Si le Mac dit **« « Lignée » est endommagé et ne peut pas être ouvert »** : ce n’est pas vrai, c’est la quarantaine
des fichiers téléchargés. Ouvrez l’application Terminal, collez cette ligne puis appuyez sur Entrée :

```
xattr -dr com.apple.quarantine /Applications/Lignee.app
```

puis ouvrez Lignée à nouveau.

La première fois que vous enregistrez un souvenir raconté avec le micro, le Mac demande l’autorisation d’utiliser le
micro : c’est la seule autorisation dont Lignée a besoin.

### Linux

**Ubuntu, Debian, Linux Mint (.deb)** : double-cliquez sur `Lignee-Linux-amd64.deb` (il s’ouvre dans « Logithèque »
ou « Installation de paquets ») › **Installer**, ou dans un terminal :

```
sudo apt install ./Lignee-Linux-amd64.deb
```

Lignée est ensuite dans le menu des applications (Bureautique), et un double-clic sur un fichier `.lignee` l’ouvre.

**AppImage (toutes distributions)** : rendez le fichier exécutable (clic droit › Propriétés › Permissions › « Autoriser
l’exécution du fichier comme un programme », ou `chmod +x Lignee-Linux-x86_64.AppImage`), puis double-cliquez
dessus. Rien n’est installé : le fichier est l’application. Si rien ne se passe, installez `libfuse2`
(`sudo apt install libfuse2`, ou `libfuse2t64` sur Ubuntu 24.04).

## 3. Premiers pas

Lignée s’ouvre en français sur un ordinateur en français, et en anglais sur les autres. Pour changer : **Paramètres › Apparence ›
Langue**.

L’écran d’accueil propose :

- **« Découvrir avec un arbre d’exemple »** : la famille Martin, inventée, pour tout essayer sans rien casser ;
- **« Commencer un nouvel arbre »** ;
- **« Ouvrir ou importer »** : votre arbre venant d’un autre logiciel (Heredis, ou un fichier GEDCOM exporté de
  Geneanet, Ancestry, MyHeritage…). Votre fichier d’origine n’est jamais modifié : Lignée en fait une copie.

Le numéro de votre version est dans **Paramètres › À propos** : indiquez-le dans vos
retours.

## 4. Où sont vos arbres et vos sauvegardes

- **Vos arbres** : là où vous les enregistrez (Lignée propose le dossier Documents). Un arbre est **un seul fichier**
  `.lignee`, que vous pouvez copier, déplacer, mettre sur une clé USB. Les photos et documents copiés par Lignée sont
  dans un dossier « *Nom de l’arbre* - médias » à côté du fichier.
- **Les sauvegardes automatiques** : à chaque enregistrement, Lignée garde une copie des versions précédentes. Elles se
  retrouvent par **Fichier › Sauvegardes…** (et Paramètres › Sauvegardes, où l’on peut aussi choisir un second dossier,
  une clé USB par exemple). Elles sont rangées dans votre profil :

| Système | Dossier du profil de Lignée |
|---|---|
| Windows | `C:\Users\<vous>\AppData\Roaming\Lignée\` (tapez `%APPDATA%\Lignée` dans la barre de l’Explorateur) |
| Mac | `~/Library/Application Support/Lignée/` (Finder › Aller › Aller au dossier…, puis collez ce chemin) |
| Linux | `~/.config/Lignée/` |

Le sous-dossier `sauvegardes` contient un dossier par arbre. Le profil contient aussi la liste des fichiers récents et
vos préférences.

## 5. Nous faire vos retours

Ce qui nous aide le plus :

- ce que vous cherchiez à faire, ce que vous attendiez, ce qui s’est passé ;
- une **capture d’écran** (Windows : touche Windows + Maj + S ; Mac : Cmd + Maj + 4 ; Linux : touche Impr. écran) ;
- votre système (Windows 11, macOS 15, Ubuntu 24.04…) et la **version de Lignée** (Paramètres › À propos) ;
- ce qui vous a plu, aussi !

Écrivez-les sur la [page des retours](https://github.com/sejrenrad/lignee/issues) (il faut un compte GitHub). Cette page est
publique : n’y mettez jamais votre arbre, ni une capture qui montre des personnes réelles. L’arbre d’exemple convient très
bien pour montrer un problème.

## 6. Mettre à jour

Lignée ne vérifie pas toute seule s’il existe une nouvelle version (elle ne va jamais sur internet). Regardez
de temps en temps la [page de téléchargement](https://github.com/sejrenrad/lignee/releases/latest), et installez la nouvelle version **par-dessus** l’ancienne, de la même façon : vos arbres, vos sauvegardes et
vos préférences sont conservés.

## 7. Désinstaller

Vos arbres (les fichiers `.lignee`) ne sont **jamais** supprimés par la désinstallation.

- **Windows** : Paramètres › Applications › Applications installées › Lignée › « … » › **Désinstaller**. La version
  portable se supprime simplement (c’est un seul fichier).
- **Mac** : glissez Lignée du dossier Applications vers la Corbeille.
- **Linux** : `sudo apt remove lignee` (ou depuis la Logithèque) ; pour l’AppImage, supprimez le fichier.

Le profil (sauvegardes, fichiers récents, préférences) est **gardé**, au cas où vous réinstalleriez Lignée. Pour
l’effacer aussi, supprimez le dossier du profil indiqué au point 4 — vérifiez d’abord que vous n’avez plus besoin des
sauvegardes qu’il contient.
