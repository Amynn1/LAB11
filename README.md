# LAB11
# LAB 11 : Bypass de la Détection de Root Android avec Frida (Hooks Java & Natif)


---

## Objectif du laboratoire

Dans ce laboratoire, je mets en pratique l’utilisation de **Frida** afin de comprendre et contourner les mécanismes de détection de root sur Android.

Je vais analyser comment une application détecte si l’environnement est rooté, puis intercepter ces vérifications pour les neutraliser au niveau :

* Java (haut niveau)
* Natif (JNI / C / C++)

---

## Prérequis

Avant de commencer, je m’assure d’avoir :

* Frida installé sur mon PC (`frida`, `frida-tools`)
* `frida-server` installé et lancé sur Android (versions compatibles)
* ADB installé et configuré dans le PATH
* Un appareil Android (8.0+) avec :

  * Débogage USB activé
  * Mode développeur activé
* Une application cible avec détection de root (ex : RootBeer Sample, RootChecker)
* Un terminal PowerShell (Windows) ou Bash (Linux/Mac)

### Vérification rapide

```bash
frida --version
python -c "import frida; print(frida.__version__)"
adb devices
```
![version frida ](images/frida_version_check.png)
![adb_devices ](images/adb_devices.png)

---

## Étape 1 — Lancement de frida-server

Je commence par identifier l’architecture de mon appareil Android :

```bash
adb shell getprop ro.product.cpu.abi
```
![cpu abi ](images/cpu_abi.png)


Puis je pousse frida-server :

```bash
adb push frida-server /data/local/tmp/
```
![frida server ](images/adb_push_frida.png)

Je change les permissions :

```bash
adb shell chmod 755 /data/local/tmp/frida-server
```

Je lance frida-server :

```bash
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

Je vérifie les applications détectées :

```bash
frida-ps -Uai
```
![ps list](images/frida_ps_list.png)


---

## Étape 2 — Comprendre la détection de root

Je retiens que les applications peuvent détecter le root via :

### 🔸 Java

* Build.TAGS
* fichiers système (/system/xbin/su)
* Runtime.exec("su")
* RootBeer

### 🔸 Natif

* open / access / stat
* /proc/mounts

---

## Étape 3 — Bypass côté Java

Je crée le script : `bypass_root.js`

Je lance l’injection :

![injection java ](images/injection_java.png)

Résultat :
![resultat ](images/root_bypass_success.png)

## Conclusion

Dans ce laboratoire, j’ai compris comment une application détecte le root et comment Frida permet de contourner ces mécanismes.

