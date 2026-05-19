# Rapport d’audit de sécurité Android avec Drozer

## 1. Informations générales

- **Application analysée** : Uncrackable Level 2
- **APK analysé** : UnCrackable-Level2.apk
- **Package** : owasp.mstg.uncrackable2
- **Version** : 1.0
- **Outil utilisé** : Drozer 3.1.0
- **Agent Drozer** : com.withsecure.dz
- **Environnement** : Émulateur Android Google sdk_gphone16k_x86_64
- **Version Android** : 17
- **Auditeur** : [Ton nom]
- **Date d’audit** : [Date]

---

## 2. Objectif du laboratoire

L’objectif de ce laboratoire est d’utiliser Drozer pour analyser la surface d’attaque d’une application Android dans un environnement contrôlé.

L’analyse porte principalement sur les composants Android exposés :

- Activities ;
- Services ;
- Broadcast Receivers ;
- Content Providers.

Le but est d’identifier les composants accessibles depuis l’extérieur de l’application, d’évaluer les risques associés et de proposer des remédiations conformes aux bonnes pratiques de sécurité mobile.

---

## 3. Contexte et périmètre

Ce laboratoire s’inscrit dans un cadre d’audit défensif et autorisé.  
Toutes les manipulations ont été réalisées sur un émulateur Android contrôlé.

L’application analysée est une application de test appelée **Uncrackable Level 2**.  
Elle est utilisée uniquement à des fins pédagogiques.

Le périmètre du TP est limité à :

- l’émulateur Android ;
- l’application Uncrackable Level 2 ;
- l’analyse des composants Android exposés ;
- l’identification des risques de configuration ;
- la documentation des résultats ;
- la proposition de remédiations.

Aucune donnée réelle n’a été manipulée pendant ce TP.

---

## 4. Architecture du laboratoire

L’architecture utilisée repose sur trois éléments principaux :

- un PC hôte Windows ;
- un émulateur Android lancé avec Android Studio ;
- Drozer Agent installé dans l’émulateur.

Le PC hôte communique avec l’émulateur via ADB.  
Drozer Agent est lancé dans l’émulateur avec l’option **Embedded Server** activée.  
La console Drozer installée sur le PC se connecte ensuite à l’agent grâce au port forwarding sur le port `31415`.

Architecture logique :

```text
PC Windows
   |
   | ADB + Port forwarding tcp:31415
   |
Émulateur Android
   |
   | Drozer Agent
   |
Application cible : Uncrackable Level 2
```

---

## 5. Configuration de l’environnement

### 5.1 Vérification de l’émulateur

La commande suivante a été utilisée pour vérifier que l’émulateur est bien détecté :

```powershell
adb devices
```

Résultat obtenu :

```text
List of devices attached
emulator-5554   device
```

Ce résultat confirme que l’émulateur Android est bien connecté et disponible pour ADB.

---

### 5.2 Installation de Drozer Agent

L’agent Drozer a été installé avec la commande suivante :

```powershell
adb install -r .\drozer-agent.apk
```

Résultat obtenu :

```text
Performing Streamed Install
Success
```

Le package installé pour Drozer Agent est :

```text
com.withsecure.dz
```
<img width="468" height="800" alt="image" src="https://github.com/user-attachments/assets/0d13fa35-886c-4ddb-a3a0-51cb720f0bc7" />

---

### 5.3 Installation de l’application cible

L’application analysée a été installée avec la commande suivante :

```powershell
adb install -r .\UnCrackable-Level2.apk
```

Résultat obtenu :

```text
Performing Streamed Install
Success
```

La liste des applications installées a été vérifiée avec :

```powershell
adb shell pm list packages -3
```

Résultat obtenu :

```text
package:com.withsecure.dz
package:owasp.mstg.uncrackable2
package:com.example.lab18
```

L’application cible est donc :

```text
owasp.mstg.uncrackable2
```

---

## 6. Configuration du port forwarding

Pour permettre la communication entre la console Drozer sur le PC et l’agent Drozer dans l’émulateur, le port forwarding suivant a été configuré :

```powershell
adb forward tcp:31415 tcp:31415
```

La configuration a été vérifiée avec :

```powershell
adb forward --list
```

Résultat obtenu :

```text
emulator-5554 tcp:31415 tcp:31415
```

Ce résultat confirme que le port `31415` est correctement transféré entre le PC hôte et l’émulateur Android.

---

## 7. Connexion à Drozer

Après activation de l’option **Embedded Server** dans Drozer Agent, la console Drozer a été lancée avec la commande suivante :

```powershell
drozer console connect
```

Résultat obtenu :

```text
drozer Console (v3.1.0)
dz>
```
<img width="938" height="391" alt="image" src="https://github.com/user-attachments/assets/f056a17c-b31e-4880-b19c-fcf7d0e8dca7" />

La présence de l’invite `dz>` confirme que la console Drozer est connectée à l’agent installé dans l’émulateur.

---

## 8. Validation de la communication Drozer

La connexion Drozer a été validée avec plusieurs commandes.

### 8.1 Vérification des permissions de Drozer

Commande utilisée :

```text
permissions
```

Résultat obtenu :

```text
Has ApplicationContext: YES
Available Permissions:
 - android.permission.ACCESS_LOCAL_NETWORK
 - android.permission.INTERNET
 - android.permission.QUERY_ALL_PACKAGES
 - android.permission.USE_LOOPBACK_INTERFACE
 - com.withsecure.dz.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION
```
<img width="957" height="163" alt="image" src="https://github.com/user-attachments/assets/d5f17819-40e1-4611-a09e-45e2aec12a8f" />

Ce résultat montre que Drozer dispose bien d’un contexte applicatif Android et qu’il peut interagir avec l’environnement de l’émulateur.

---

### 8.2 Vérification de l’identité du processus Drozer

Commande utilisée :

```text
shell id
```

Résultat obtenu :

```text
uid=10230(u0_a230) gid=10230(u0_a230) groups=10230(u0_a230),3003(inet),9997(everybody),20230(u0_a230_cache),50230(all_a230) context=u:r:untrusted_app_32:s0:c230,c256,c512,c768
```
<img width="975" height="96" alt="image" src="https://github.com/user-attachments/assets/267b49c1-1af1-44dd-9625-0042d7679f57" />

Ce résultat confirme que Drozer s’exécute comme une application Android classique dans le contexte utilisateur de l’émulateur.

---

### 8.3 Informations sur l’appareil

Commandes utilisées :

```text
shell getprop ro.build.version.release
shell getprop ro.product.model
shell getprop ro.product.manufacturer
```

Résultats obtenus :

```text
Android version: 17
Model: sdk_gphone16k_x86_64
Manufacturer: Google
```
<img width="527" height="232" alt="image" src="https://github.com/user-attachments/assets/dd82b71d-3d20-451e-917f-cc3701c5beda" />


L’environnement d’analyse est donc un émulateur Android Google basé sur l’image `sdk_gphone16k_x86_64`.

---

### 8.4 Remarque sur le module information.deviceinfo

La commande suivante a été testée :

```text
run information.deviceinfo
```

Résultat obtenu :

```text
/proc/version: open failed: EACCES (Permission denied)
```

<img width="900" height="136" alt="image" src="https://github.com/user-attachments/assets/c36890aa-c28c-4926-9e0d-4d66909a30c6" />

Cette erreur n’est pas bloquante.  
Elle signifie que Drozer n’a pas l’autorisation de lire le fichier `/proc/version` sur cette version d’Android.  
La connexion a tout de même été validée avec les commandes `permissions`, `shell id` et `shell getprop`.

---

## 9. Identification de l’application cible

La commande suivante a été utilisée pour rechercher l’application cible :

```text
run app.package.list -f uncrackable
```

Résultat obtenu :

```text
owasp.mstg.uncrackable2 (Uncrackable Level 2)
```

<img width="690" height="65" alt="image" src="https://github.com/user-attachments/assets/e24eb415-29e3-4b40-82aa-adfcdb90b3b9" />

Le package de l’application analysée est donc :

```text
owasp.mstg.uncrackable2
```

Dans ce TP, ce package remplace le package générique fourni dans l’énoncé.

---

## 10. Informations générales de l’application

Commande utilisée :

```text
run app.package.info -a owasp.mstg.uncrackable2
```

Résultat obtenu :

```text
Package: owasp.mstg.uncrackable2
  Application Label: Uncrackable Level 2
  Process Name: owasp.mstg.uncrackable2
  Version: 1.0
  Data Directory: /data/user/0/owasp.mstg.uncrackable2
  APK Path: /data/app/.../base.apk
  UID: 10231
  GID: []
  Shared Libraries: [/system/framework/android.test.base.jar]
  Shared User ID: null
  Uses Permissions:
  - android.permission.POST_NOTIFICATIONS
  Defines Permissions:
  - None
```

<img width="952" height="350" alt="image" src="https://github.com/user-attachments/assets/1ee7eebf-b46a-4f42-8e16-460fb77400ad" />

### Interprétation

L’application analysée est **Uncrackable Level 2**, identifiée par le package `owasp.mstg.uncrackable2`.

Elle utilise la permission suivante :

```text
android.permission.POST_NOTIFICATIONS
```

Elle ne définit aucune permission personnalisée.

---

## 11. Surface d’attaque globale

La surface d’attaque de l’application a été analysée avec la commande suivante :

```text
run app.package.attacksurface owasp.mstg.uncrackable2
```

Résultat obtenu :

```text
Attack Surface:
  1 activities exported
  0 broadcast receivers exported
  0 content providers exported
  0 services exported
```

<img width="688" height="148" alt="image" src="https://github.com/user-attachments/assets/7e55471d-5b0a-470f-b4a6-e9c7f78b63e0" />

### Interprétation

L’application expose :

- 1 Activity exportée ;
- 0 Service exporté ;
- 0 Broadcast Receiver exporté ;
- 0 Content Provider exporté.

La surface d’attaque de l’application est donc limitée principalement à une seule Activity exportée.

---

## 12. Cartographie des composants Android

### 12.1 Analyse des Activities

Commande utilisée :

```text
run app.activity.info -a owasp.mstg.uncrackable2
```

Résultat obtenu :

```text
Package: owasp.mstg.uncrackable2
  sg.vantagepoint.uncrackable2.MainActivity
    Permission: null
```

<img width="598" height="131" alt="image" src="https://github.com/user-attachments/assets/22900dcd-e5c9-4957-acae-197c53bf06f0" />

Commande utilisée pour afficher les intent-filters :

```text
run app.activity.info -a owasp.mstg.uncrackable2 -i
```

Résultat obtenu :
<img width="635" height="226" alt="image" src="https://github.com/user-attachments/assets/731e1743-2586-41bb-8d9d-bd11755ddc19" />

### Interprétation

Une seule Activity exportée a été identifiée :

```text
sg.vantagepoint.uncrackable2.MainActivity
```

Cette Activity possède :

- l’action `android.intent.action.MAIN` ;
- la catégorie `android.intent.category.LAUNCHER` ;
- aucune permission associée.

Cela signifie que cette Activity correspond à l’écran principal de l’application.  
Son exportation est donc attendue, car Android doit pouvoir lancer l’application depuis le menu des applications.

Cependant, l’absence de permission signifie que cette Activity peut être appelée directement par une autre application.  
Dans ce cas précis, le risque est considéré comme modéré, car il s’agit de l’Activity principale et non d’un écran interne sensible.

---

### 12.2 Analyse des Services

Commande utilisée :

```text
run app.service.info -a owasp.mstg.uncrackable2
```

Résultat obtenu :
<img width="593" height="112" alt="image" src="https://github.com/user-attachments/assets/58e9b524-9abc-4a4a-91b0-0ab989fd48b9" />


### Interprétation

Aucun Service exporté n’a été identifié.  
Cela réduit la surface d’attaque, car aucune fonctionnalité de type service ne semble accessible depuis une application externe.

---

### 12.3 Analyse des Broadcast Receivers

Commande utilisée :

```text
run app.broadcast.info -a owasp.mstg.uncrackable2
```

Résultat obtenu :



<img width="615" height="112" alt="image" src="https://github.com/user-attachments/assets/1c87119b-6d23-4557-9e1f-a0fe8640cf7e" />


### Interprétation

Aucun Broadcast Receiver exposé n’a été identifié.  
Cela signifie qu’aucun composant de type receiver ne semble accessible par des intents externes.

---

### 12.4 Analyse des Content Providers

Commande utilisée :

```text
run app.provider.info -a owasp.mstg.uncrackable2
```

Résultat obtenu :


<img width="612" height="87" alt="image" src="https://github.com/user-attachments/assets/4b7484c3-d0ce-4f45-8d92-218157bb0e56" />

Commande utilisée pour rechercher les URI accessibles :

```text
run scanner.provider.finduris -a owasp.mstg.uncrackable2
```

Résultat obtenu :

```text
Scanning owasp.mstg.uncrackable2...

None of the content URIs replied.
Use `app.provider.info` to check for each URI's permissions.
Use `app.provider.query` to send custom queries.
```

### Interprétation

Aucun Content Provider exposé n’a été identifié.  
Aucune URI de Content Provider n’a répondu aux tests de Drozer.  
Le risque d’accès externe aux données via un Content Provider est donc faible dans le cadre de cette analyse.

---

## 13. Tableau de cartographie des composants

| Type de composant | Nom / Résultat | Exporté | Protection | Risque |
|---|---|---:|---|---|
| Activity | `sg.vantagepoint.uncrackable2.MainActivity` | Oui | Aucune permission | Lancement direct possible, mais normal pour l’Activity principale |
| Service | Aucun service exporté | Non | Non applicable | Surface d’attaque réduite |
| Broadcast Receiver | Aucun receiver identifié | Non | Non applicable | Aucun déclenchement externe observé |
| Content Provider | Aucun provider identifié et aucune URI accessible | Non | Non applicable | Aucun accès externe aux données observé |

---

## 14. Analyse des risques

### 14.1 Risque lié à l’Activity exportée

L’Activity `sg.vantagepoint.uncrackable2.MainActivity` est exportée sans permission.

Cette exposition est attendue, car elle correspond à l’Activity principale de l’application avec l’intent-filter `MAIN/LAUNCHER`.

Risque potentiel :

- lancement direct de l’application par une autre application ;
- accès direct à l’écran principal ;
- contournement possible du flux normal si des contrôles sensibles étaient effectués avant l’ouverture de cette Activity.

Dans ce cas précis, le risque est considéré comme **moyen**, car l’Activity exportée correspond à l’écran principal.

---

### 14.2 Risque lié aux Services

Aucun Service exporté n’a été identifié.

Le risque d’exécution externe d’une fonctionnalité interne via un Service est donc faible.

---

### 14.3 Risque lié aux Broadcast Receivers

Aucun Broadcast Receiver exporté n’a été identifié.

Le risque de déclenchement d’actions non autorisées via des intents externes est donc faible.

---

### 14.4 Risque lié aux Content Providers

Aucun Content Provider exposé et aucune URI accessible n’ont été identifiés.

Le risque d’accès externe aux données via un Content Provider est donc faible.

---

### 14.5 Risque lié aux permissions

L’application utilise la permission `android.permission.POST_NOTIFICATIONS`.

Cette permission n’est pas directement liée à l’exposition des composants Android analysés avec Drozer.  
Elle doit toutefois être justifiée selon le principe du moindre privilège.

---

## 15. Tableau de triage

| ID | Composant | Observation | Confiance | Sévérité | Impact | Recommandation | Statut |
|---|---|---|---|---|---|---|---|
| V1 | `sg.vantagepoint.uncrackable2.MainActivity` | Activity principale exportée sans permission | Élevée | Moyenne | Lancement direct possible de l’application | Vérifier que seule l’Activity principale est exportée | À vérifier |
| V2 | Services | Aucun service exporté identifié | Élevée | Faible | Surface d’attaque réduite | Garder les services internes non exportés | Conforme |
| V3 | Broadcast Receivers | Aucun receiver identifié | Élevée | Faible | Aucun déclenchement externe observé | Éviter les receivers exportés sans permission | Conforme |
| V4 | Content Providers | Aucun provider identifié et aucune URI accessible | Élevée | Faible | Aucun accès externe aux données observé | Protéger tout provider futur avec permission | Conforme |
| V5 | Permissions | Permission `POST_NOTIFICATIONS` déclarée | Moyenne | Faible | Permission non critique pour l’analyse IPC | Appliquer le principe du moindre privilège | À vérifier |

---

## 16. Mapping OWASP MASVS / MASTG

| ID | Observation | Référence OWASP | Description |
|---|---|---|---|
| V1 | Activity exportée | MASVS-PLATFORM | Les composants exposés doivent être strictement nécessaires et protégés si besoin |
| V2 | Aucun service exporté | MASVS-PLATFORM | Réduction de la surface d’attaque liée aux composants IPC |
| V3 | Aucun receiver exporté | MASVS-PLATFORM | Limitation des déclenchements externes par intents |
| V4 | Aucun provider exporté | MASVS-STORAGE / MASVS-PLATFORM | Réduction du risque d’accès externe aux données |
| V5 | Permission `POST_NOTIFICATIONS` | MASVS-PRIVACY | Les permissions doivent être nécessaires et justifiées |

---

## 17. Remédiations proposées

### 17.1 Vérifier l’exposition de l’Activity principale

L’Activity principale peut rester exportée si elle possède un intent-filter `MAIN/LAUNCHER`.

Exemple acceptable :

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

Cependant, cette Activity ne doit pas afficher directement des informations sensibles sans vérification préalable.

---

### 17.2 Désactiver l’export des Activities internes

Si une Activity interne est ajoutée à l’application, elle ne doit pas être exportée inutilement.

Configuration vulnérable :

```xml
<activity
    android:name=".InternalActivity"
    android:exported="true" />
```

Configuration recommandée :

```xml
<activity
    android:name=".InternalActivity"
    android:exported="false" />
```

---

### 17.3 Protéger les Services

Même si aucun Service exporté n’a été trouvé, les services internes doivent rester non exportés.

Configuration recommandée :

```xml
<service
    android:name=".InternalService"
    android:exported="false" />
```

Si un Service doit être exposé, il doit être protégé par une permission forte :

```xml
<permission
    android:name="owasp.mstg.uncrackable2.permission.INTERNAL_SERVICE"
    android:protectionLevel="signature" />

<service
    android:name=".InternalService"
    android:exported="true"
    android:permission="owasp.mstg.uncrackable2.permission.INTERNAL_SERVICE" />
```

---

### 17.4 Protéger les Broadcast Receivers

Les Broadcast Receivers internes doivent être non exportés.

Configuration recommandée :

```xml
<receiver
    android:name=".InternalReceiver"
    android:exported="false" />
```

Si un Receiver doit recevoir des intents externes, il faut valider l’action reçue dans le code :

```java
@Override
public void onReceive(Context context, Intent intent) {
    if (intent == null) {
        return;
    }

    if (!"ACTION_ATTENDUE".equals(intent.getAction())) {
        return;
    }

    // Traitement autorisé
}
```

---

### 17.5 Protéger les Content Providers

Les Content Providers internes doivent rester non exportés.

Configuration recommandée :

```xml
<provider
    android:name=".InternalProvider"
    android:authorities="owasp.mstg.uncrackable2.provider"
    android:exported="false" />
```

Si un provider doit être exposé, il doit être protégé par des permissions de lecture et d’écriture :

```xml
<permission
    android:name="owasp.mstg.uncrackable2.permission.READ_DATA"
    android:protectionLevel="signature" />

<provider
    android:name=".InternalProvider"
    android:authorities="owasp.mstg.uncrackable2.provider"
    android:exported="true"
    android:readPermission="owasp.mstg.uncrackable2.permission.READ_DATA"
    android:writePermission="owasp.mstg.uncrackable2.permission.READ_DATA" />
```

---

### 17.6 Appliquer le principe du moindre privilège

L’application déclare la permission suivante :

```text
android.permission.POST_NOTIFICATIONS
```

Cette permission doit être justifiée par un besoin réel de l’application.  
Toute permission non nécessaire doit être supprimée afin de réduire les risques.

---

## 18. Organisation des preuves

Les preuves doivent être organisées dans le dossier suivant :

```text
preuves/
  activities/
  services/
  receivers/
  providers/
  manifest/
  screenshots/
```

Captures recommandées :

| Capture | Description |
|---|---|
| Capture 01 | Dossier `C:\DrozerLab` avec les APK |
| Capture 02 | Résultat de `adb devices` |
| Capture 03 | Packages installés avec `pm list packages -3` |
| Capture 04 | Drozer Agent avec Embedded Server activé |
| Capture 05 | Résultat de `adb forward --list` |
| Capture 06 | Console Drozer connectée |
| Capture 07 | Validation avec `permissions`, `shell id` et `getprop` |
| Capture 08 | Résultat de `app.package.list -f uncrackable` |
| Capture 09 | Résultat de `app.package.info` |
| Capture 10 | Résultat de `app.package.attacksurface` |
| Capture 11 | Résultat de `app.activity.info` |
| Capture 12 | Résultat de `app.service.info` |
| Capture 13 | Résultat de `app.broadcast.info` |
| Capture 14 | Résultat de `app.provider.info` |
| Capture 15 | Résultat de `scanner.provider.finduris` |

---

## 19. Checklist de fin d’audit

- [x] ADB fonctionne correctement
- [x] L’émulateur est détecté avec le statut `device`
- [x] Drozer Agent est installé
- [x] L’application cible est installée
- [x] Le serveur Drozer Agent est activé
- [x] Le port forwarding `31415` est configuré
- [x] La console Drozer est connectée
- [x] Le package cible est identifié
- [x] Les informations générales de l’application sont collectées
- [x] La surface d’attaque globale est analysée
- [x] Les Activities sont vérifiées
- [x] Les Services sont vérifiés
- [x] Les Broadcast Receivers sont vérifiés
- [x] Les Content Providers sont vérifiés
- [x] Les URI de Content Providers sont testées
- [x] Le tableau de cartographie est rempli
- [x] Le tableau de triage est rempli
- [x] Le mapping OWASP MASVS est présent
- [x] Les remédiations sont proposées

---

## 20. Conclusion

L’analyse de l’application **Uncrackable Level 2** avec Drozer a permis d’identifier une surface d’attaque limitée.

Une seule Activity exportée a été détectée :

```text
sg.vantagepoint.uncrackable2.MainActivity
```

Cette Activity correspond à l’écran principal de l’application grâce à son intent-filter `MAIN/LAUNCHER`.  
Son exposition est donc attendue pour permettre le lancement normal de l’application depuis Android.

Aucun Service exporté, aucun Broadcast Receiver exposé et aucun Content Provider accessible n’ont été identifiés.  
Les tests de recherche d’URI n’ont retourné aucune URI répondante.

Le risque principal reste donc limité au lancement direct de l’Activity principale.  
Les recommandations principales sont :

- vérifier que seule l’Activity principale est exportée ;
- désactiver l’export des composants internes ;
- protéger les composants exposés avec des permissions fortes ;
- valider les intents reçus ;
- appliquer le principe du moindre privilège pour les permissions.

Ce TP a permis de comprendre comment Drozer peut être utilisé dans un cadre défensif pour cartographier les composants Android exposés, évaluer les risques associés et proposer des remédiations adaptées.
