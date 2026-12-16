

# Audit Wyze — Sonnette Grille

Document de référence technique — Projet d'archivage local des événements vidéo Wyze.
- **Statut global :** audit exploratoire en cours ; événement GW_BE1 du 23 novembre identifié avec ressource KVS v3 ; analyse statique d'Optimyze approfondie ; récupération et reconstruction d'un véritable clip Wyze non encore démontrées.
- **Dernière mise à jour :** 9 décembre 2026 — analyse statique de `requestDownloadUrlV2`, du filtre KVS et du préchargement Media3.
- **NAS cible :** Synology SERVOR — DSM 7.4.1-90080 — x86_64.
- **Caméra pilote :** Wyze Video Doorbell Pro — « Sonnette Grille ».
- **Modèle :** GW_BE1.
- **Firmware et hardware :** valeurs précédemment relevées dans l'inventaire Wyze ; leur preuve brute expurgée n'est pas reproduite dans ce document. Elles restent à rattacher à une source vérifiable avant d'être considérées comme des preuves documentaires autonomes.

---

## 1. Objectif du projet

Construire un système local, autonome et sécurisé sur SERVOR permettant de récupérer les clips d'événements déjà enregistrés dans le cloud Wyze, de les archiver sur le NAS et de les consulter depuis une interface Web.

L'objectif est de ne plus dépendre quotidiennement de l'application mobile Wyze pour consulter les événements archivés.

Il ne s'agit pas d'un système de vidéosurveillance en direct.

### 1.1 Périmètre des caméras

Le système devra être conçu dès le départ pour gérer trois caméras, avec une activation progressive.

| Caméra | Modèle | État du projet |
|---|---|---|
| Sonnette Grille | Wyze Video Doorbell Pro — GW_BE1 | Caméra pilote |
| Outdoor Cam 1 | À identifier précisément | À réparer |
| Outdoor Cam 2 | À identifier précisément | À réparer |

La Sonnette Grille est la seule caméra actuellement autorisée pour les essais.

Les deux Outdoor Cam devront être intégrées ultérieurement, après diagnostic, réparation et autorisation explicite.

L'architecture devra permettre l'ajout d'une caméra par configuration, sans réécriture du collecteur ni modification fondamentale du système.

Chaque caméra devra disposer de :
- son identifiant Wyze ;
- sa configuration indépendante ;
- son répertoire d'archives ;
- son historique d'événements ;
- ses règles de déduplication ;
- son état de fonctionnement et de synchronisation.

### 1.2 Résultat attendu

Le système final devra assurer :

1. La collecte des métadonnées et événements cloud.
2. La récupération des clips enregistrés, si un mécanisme fiable est démontré.
3. L'archivage local des vidéos.
4. L'indexation des événements.
5. La déduplication et la gestion des erreurs.
6. La consultation des archives depuis une interface Web.
7. La lecture vidéo avec son directement dans le navigateur.
8. Le fonctionnement autonome sur SERVOR.

Le système devra rester utilisable pour consulter les archives même si le Mac mini est indisponible.

### 1.3 Périmètre explicitement exclu

- Flux vidéo en direct.
- RTSP et ONVIF.
- WebRTC.
- Capture vidéo continue.
- Surveillance permanente.
- Modification du firmware ou des paramètres des caméras.

Le projet concerne exclusivement les clips d'événements déjà enregistrés dans le cloud Wyze.

---

## 2. Règles impératives et sécurité

### 2.1 Périmètre des opérations

- Travailler uniquement sur les événements déjà enregistrés.
- Ne jamais appeler `markEventsRead()`.
- Ne jamais modifier les paramètres des caméras.
- Ne jamais modifier leur firmware.
- Ne pas installer l'extension Optimyze ni lui donner accès au compte Wyze.
- Ne pas effectuer de nouvel appel réseau Wyze sans autorisation explicite.
- Ne pas télécharger de clip sans autorisation explicite donnée au moment de l'étape de téléchargement.
- Ne pas intégrer les Outdoor Cam avant leur réparation et une autorisation explicite.
- Ne pas installer de conteneur ou modifier une configuration de production sans validation explicite.

La procédure de récupération d'un véritable clip est progressive :

1. Obtenir une ressource ou une URL de lecture.
2. Examiner la réponse en masquant les URL signées, jetons, identifiants et paramètres sensibles.
3. Présenter les informations utiles et demander confirmation avant tout téléchargement effectif.
4. Télécharger uniquement après cette confirmation.
5. Vérifier le fichier localement sans publier de données sensibles.

Les trois tentatives précédentes auprès de l'endpoint Kinesis Replay ont renvoyé HTTP 500. Aucune nouvelle tentative sur cet endpoint ne doit être effectuée sans nouvelle autorisation explicite.

### 2.2 Protection de l'environnement existant

Aucune modification ne doit perturber les services existants sur SERVOR :

- Jellyfin ;
- AnythingLLM ;
- Open WebUI ;
- Homer ;
- Home Assistant ;
- les autres services et caméras.

Le futur système devra être isolé dans son propre conteneur Docker, avec des volumes dédiés.

### 2.3 Protection des secrets

- Aucun mot de passe, API Key, Key ID ou jeton dans GitHub.
- Aucune URL signée ou URL temporaire dans les journaux.
- Aucun manifeste contenant des paramètres secrets dans les sorties de diagnostic.
- Secrets stockés hors de l'image Docker.
- Permissions restrictives sur les fichiers sensibles.
- Journaux expurgés des informations confidentielles.
- Interface Web sans accès aux identifiants Wyze.
- Accès aux vidéos limité aux utilisateurs autorisés.
- Aucun accès public direct.

Les hypothèses de sécurité devront être vérifiées avant tout déploiement.

---

## 3. Environnement technique

### 3.1 NAS SERVOR

- Synology SERVOR.
- DSM 7.4.1-90080.
- Architecture x86_64.
- Adresse LAN : 192.168.1.103.
- Node.js : v22.23.4.
- npm : 10.9.9.
- curl : 7.86.0.
- Docker disponible.

Le projet Wyze ne dispose actuellement d'aucun conteneur dédié.

FFmpeg 7 est installé via le paquet SynoCommunity :
- version observée : 7.1.5-10 ;
- binaire utilisé pour les essais : `/var/packages/ffmpeg7/target/bin/ffmpeg` ;
- binaire FFmpeg système non modifié.

Les essais MP4 décrits dans ce document ont été effectués avec FFmpeg 7 et Node.js sur le NAS.

### 3.2 Dossier d'audit temporaire

Dossier principal :

`/tmp/wyze-audit.hiRZRx`

Sources locales :

`/tmp/wyze-audit.hiRZRx/noelportugal-wyze-node-d556f1b`

`/tmp/wyze-audit.hiRZRx/optimyze/extracted`

Dossier des secrets :

`/tmp/wyze-audit.hiRZRx/secrets`

Fichiers utilisés :
- `api-keypair`
- `session-tokens.json`

Permissions constatées lors de la création :
- dossier secrets : 700 ;
- fichiers secrets : 600.

Attention : `/tmp` est temporaire. Les fichiers peuvent disparaître lors d'un redémarrage ou d'un nettoyage du NAS.

### 3.3 Laboratoire MP4 synthétique

Répertoire de travail :

`/tmp/wyze-audit.hiRZRx/mp4-lab`

Ce laboratoire contient des médias DASH synthétiques, les fragments, les moteurs extraits et corrigés, les scripts de test et les fichiers MP4 reconstruits.

Ces données ne proviennent pas d'une caméra Wyze. Elles servent exclusivement à valider le fonctionnement du moteur MP4 hors réseau.

---

## 4. Sources étudiées

### 4.1 Wyze Web View

Adresse :

https://my.wyze.com/events

Constats :
- Le compte Wyze est accessible dans le navigateur.
- La Sonnette Grille apparaît dans l'interface.
- Les événements enregistrés sont visibles.
- La consultation des événements est prise en charge pour la Video Doorbell Pro.
- Le direct n'est pas proposé pour ce modèle dans Web View.

La visibilité des événements dans le navigateur est confirmée. Cela ne prouve pas à elle seule qu'un téléchargement autonome par API est possible.

### 4.2 Bibliothèque communautaire wyze-node

Dépôt :

https://github.com/noelportugal/wyze-node

Version étudiée : 2.12.2.

Référence de commit consignée lors du téléchargement : `d556f1b`.

Le code a été téléchargé et inspecté sans installation du paquet ni exécution.

Méthodes pertinentes identifiées dans `src/index.js` :
- `login()`
- `getRefreshToken()`
- `getObjectList()`
- `getEventList()`
- `getEventVideoURL()`
- `markEventsRead()` — formellement exclue du projet.

Le module utilise notamment Axios, MD5 et moment.

Il initialise un stockage local dans `./scratch` et les jetons y sont enregistrés en clair par défaut.

**Décision :** ne pas utiliser la bibliothèque telle quelle sur le NAS.

Les éléments utiles pourront éventuellement être réutilisés après audit et adaptation.

L'analyse n'a pas mis en évidence de signature HMAC spécifique à l'endpoint Kinesis Replay.

La méthode `signature2` et son HMAC-MD5 concernent les appels Ex Services. Il ne faut pas en déduire une exigence de signature pour Kinesis Replay.

### 4.3 Extension Optimyze — Wyze Events Downloader

Fiche Chrome Web Store :

https://chromewebstore.google.com/detail/optimyze-wyze-events-down/kafelmbogbomkiliailedndiknnecjak

Identifiant :

`kafelmbogbomkiliailedndiknnecjak`

Version examinée : 0.5.1.

Archive CRX téléchargée depuis le service de distribution Chrome.

SHA-256 du CRX :

`fd67487dd0f1c6fedf7db53e45a854656fa3b9c32eb6bccb67ec0da33a57438e`

Fichier JavaScript source analysé :

`/tmp/wyze-audit.hiRZRx/optimyze/extracted/src/content.js`

Taille : 69 902 octets.

SHA-256 de `content.js` :

`ed6210d52a85cbe161581e54c09f574068462360f10efaefa43bf42aa4eb91e1`

Second fichier JavaScript analysé :

`/tmp/wyze-audit.hiRZRx/optimyze/extracted/src/inject.js`

Taille : 1 109 octets.

SHA-256 de `inject.js` :

`e86d804af5453d215ddc54bac78f3db7db16522dc6743dc8c68c0fb13a3cb50e`

Ces empreintes identifient précisément l'archive et les deux fichiers JavaScript utilisés pour les constats de cette section.

L'extension a été extraite et inspectée statiquement.

Elle n'a pas été installée et aucun script de l'extension n'a été exécuté.

#### 4.3.1 Analyse du manifeste

- Manifest V3.
- Permission déclarée : `storage`.
- Scripts `inject.js` et `content.js` sur les pages Wyze.
- `inject.js` s'exécute dans le monde MAIN.
- `content.js` s'exécute dans le monde isolé.
- `login-fix.js` cible le callback de connexion Wyze.

Les affirmations du développeur concernant le traitement local des données n'ont pas été auditées indépendamment.

#### 4.3.2 Analyse statique de inject.js

Le fichier intercepte :
- `window.fetch` ;
- `XMLHttpRequest.prototype.open`.

Les fonctions natives sont conservées et les appels originaux continuent d'être exécutés.

Le script filtre les URL correspondant aux routes DASH suivantes :

- `/dash/vN/.../getMP4InitFragment`
- `/dash/vN/.../getMP4MediaFragment`
- `/dash/vN/.../getDASHManifest`
- `/dash/vN/.../getMPDManifest`

Les URL détectées sont communiquées à `content.js` par `window.postMessage`, avec le marqueur `__wyzeDownloader: "url"`.

Le script peut également répondre à une demande `ask-src` en recherchant l'élément DOM associé et en lisant `player.currentSrc()` lorsque cette méthode est disponible.

La réponse est transmise avec le marqueur `__wyzeDownloader: "src"`.

**Détail de la communication entre contextes :**

- Le script tente d'abord d'envoyer les messages à `window.location.origin`.
- Si cet envoi échoue, il prévoit un repli vers `window.postMessage(..., "*")`.
- Le listener vérifie que `event.source === window`.
- Le code examiné ne permet pas, à lui seul, de conclure à une validation complète de l'origine et du contenu de chaque message dans l'ensemble du dispositif.

Cette observation doit être prise en compte dans l'analyse de sécurité de la frontière entre le monde MAIN et le monde isolé. Elle ne démontre pas qu'une exploitation est possible.

Le fichier `inject.js` ne constitue pas un téléchargeur autonome : il observe les requêtes effectuées par la page et transmet les URL reconnues à l'autre contexte.

#### 4.3.3 Analyse statique de content.js

Les extraits examinés montrent que le script :

- reçoit les messages `__wyzeDownloader` ;
- reconnaît les URL de manifestes et de fragments ;
- associe les URL aux cartes vidéo et au lecteur actif ;
- conserve notamment `manifestUrl`, `mediaTemplate` et `initTemplate` ;
- récupère et analyse le manifeste DASH/MPD ;
- construit des URL de fragments avec les paramètres `TrackNumber` et `SequenceNumber` ;
- effectue des appels `fetch()` avec gestion des credentials et `cache: "no-store"` ;
- contient des fonctions de traitement et de reconstruction MP4 ;
- crée un Blob de type `video/mp4`.

Interprétation :

Optimyze semble observer les requêtes de lecture déjà effectuées par Wyze Web View, récupérer les URL des ressources DASH/MP4 et télécharger ou assembler les fragments dans le contexte du navigateur.

Cette découverte constitue une piste technique importante pour le projet.

Elle ne démontre pas que les mêmes ressources peuvent être récupérées depuis un NAS sans session de navigateur.

#### 4.3.4 Extraction et validation du moteur MP4

Le moteur de reconstruction MP4 a été extrait de `content.js` à des fins de test isolé.

L'extraction a été réalisée après identification du bon constructeur MP4 et du bon parseur d'initialisation.

**Précaution importante concernant le JavaScript minifié :**

Ne jamais identifier une fonction par son seul nom ni retenir automatiquement sa première occurrence.

Il faut :
1. rechercher toutes les déclarations portant ce nom ;
2. comparer leurs positions et signatures ;
3. confirmer le rôle de la fonction à partir de ses appels et de son contexte ;
4. tenir compte des fonctions locales et des portées lexicales ;
5. conserver le SHA-256 du fichier source utilisé.

Des noms de fonctions minifiées sont réutilisés dans `content.js`. Une extraction fondée uniquement sur la première occurrence conduirait à sélectionner une fonction incorrecte.

##### 4.3.4.1 Moteur original

Fichier de laboratoire :

`optimyze-mp4-core.js`

SHA-256 :

`65c2dba13b0738f5422dd07dcaa180ee2d98a13ed7ccd55c202e0adf6e35b9cf`

Le moteur expose la fonction de reconstruction MP4 sous la forme :

`module.exports = { mux: b };`

Le script de test utilise les fragments d'initialisation et les fragments média pour construire les pistes audio et vidéo, puis appelle le moteur avec les deux pistes.

##### 4.3.4.2 Problème identifié : edit lists MP4

Le premier essai synthétique a révélé un problème dans la reconstruction des pistes audio AAC.

Le média de référence contenait une edit list (`edts/elst`) indiquant un décalage de priming AAC de 1024 échantillons.

Le parseur d'initialisation original ne conservait pas cette information et le constructeur MP4 ne recréait pas la boîte `edts/elst`.

Conséquence constatée sur le premier fichier reconstruit :
- une trame AAC supplémentaire au début ;
- 376 trames audio décodées au lieu de 375 ;
- les 375 trames de référence correspondaient aux 375 dernières trames du fichier reconstruit ;
- la gestion du délai de priming n'était donc pas préservée.

Le problème était lié à la perte de l'edit list et non à une corruption générale des échantillons audio.

##### 4.3.4.3 Correction isolée

Un moteur corrigé a été produit dans le laboratoire :

`optimyze-mp4-core-editlist.js`

SHA-256 :

`57961306d545a496821745a1c6fd917faf3889b4eaa8c1c96b74c2f25045e7ca`

Taille observée : 11 316 octets.

Le fichier original `optimyze-mp4-core.js` a été conservé sans modification.

La correction :
- analyse l'edit list présente dans l'initialisation ;
- conserve le `media_time` ;
- prend en charge les versions 0 et 1 d'`elst` ;
- vérifie le nombre d'entrées et le taux de lecture ;
- refuse les structures non prises en charge plutôt que de les interpréter silencieusement ;
- calcule la durée de présentation à partir de la durée des échantillons moins le décalage de média ;
- recrée une boîte `edts/elst` dans la piste reconstruite ;
- conserve une taille de sortie déterministe lors des deux passages du constructeur.

Limites de cette correction :
- une seule entrée d'edit list est prise en charge ;
- les segments vides ne sont pas pris en charge ;
- les taux de lecture autres que 1,0 sont refusés ;
- les `media_time` négatifs sont refusés ;
- les structures non conformes ou non prises en charge doivent provoquer une erreur explicite.

Cette correction est un candidat expérimental local. Elle ne constitue pas encore une modification validée du code source complet de l'extension.

##### 4.3.4.4 Médias synthétiques utilisés

Un média synthétique DASH a été généré sur SERVOR avec FFmpeg 7.

Caractéristiques :
- vidéo H.264 ;
- résolution 640 × 360 ;
- fréquence 25 images/s ;
- audio AAC ;
- fréquence audio 48 kHz ;
- audio mono ;
- durée nominale : 8 secondes.

Les fichiers de référence comprennent :
- `probe-video.mp4`
- `probe-audio.mp4`

Les fragments DASH comprennent les initialisations et quatre fragments média pour chacune des deux pistes.

Ces fichiers sont entièrement synthétiques. Aucun média Wyze réel n'a été utilisé dans cette validation.

##### 4.3.4.5 Résultat de la reconstruction corrigée

Script de test :

`run-mux-test-editlist.js`

Fichier produit :

`optimyze-rebuilt-editlist.mp4`

Résultat de l'exécution :
- reconstruction réussie ;
- taille : 1 934 631 octets ;
- durée calculée : 8 secondes ;
- code retour Node.js : 0.

Résultat FFprobe :
- piste vidéo H.264, 640 × 360, durée 8,000000 secondes ;
- piste audio AAC, 48 kHz, mono, durée 8,000000 secondes ;
- durée du conteneur : 8,000000 secondes.

Le décodage complet avec FFmpeg 7 s'est terminé avec le code retour 0, sans erreur de décodage.

##### 4.3.4.6 Vérification directe des edit lists

Une lecture directe des boîtes MP4 a confirmé :

| Piste | Boîte `edts` | Boîte `elst` | Version | Entrées | `segment_duration` | `media_time` | Vitesse |
|---|---:|---:|---:|---:|---:|---:|---|
| Vidéo H.264 | 1 | 1 | 0 | 1 | 8000 | 0 | 1,0 |
| Audio AAC | 1 | 1 | 0 | 1 | 8000 | 1024 | 1,0 |

Les durées sont exprimées dans l'échelle de temps du film, ici en millisecondes.

La piste audio conserve le décalage de priming de 1024 échantillons. La durée de présentation est correctement ramenée à 8000 ms.

La piste vidéo possède également une edit list avec un décalage nul.

##### 4.3.4.7 Comparaison des trames décodées

Les trames des fichiers de référence et du fichier reconstruit ont été comparées avec le format `framemd5` de FFmpeg 7.

Résultats :

| Média | Trames de référence | Trames reconstruites | Empreintes identiques |
|---|---:|---:|---|
| Audio AAC | 375 | 375 | Oui |
| Vidéo H.264 | 200 | 200 | Oui |

Les empreintes MD5 de toutes les trames audio sont identiques entre la référence et le fichier reconstruit.

Les empreintes MD5 de toutes les trames vidéo sont également identiques.

Il n'y a donc ni trame audio supplémentaire ni différence de contenu décodé dans cet essai.

##### 4.3.4.8 Conclusion de cette validation

**Résultat : validation synthétique réussie.**

Le moteur MP4 extrait d'Optimyze, après correction de la gestion des edit lists, a démontré qu'il peut :

1. reconstruire un conteneur MP4 avec deux pistes ;
2. préserver les données décodées H.264 et AAC ;
3. conserver le décalage de priming AAC ;
4. produire une durée cohérente ;
5. générer un fichier décodable sans erreur par FFmpeg 7.

Cette validation porte uniquement sur le cas synthétique testé.

Elle ne démontre pas encore :
- la compatibilité avec les fragments DASH réellement fournis par Wyze ;
- la compatibilité avec toutes les variantes d'initialisation MP4 ;
- la compatibilité avec les edit lists multiples ou complexes ;
- la récupération des fragments sans session de navigateur ;
- l'autonomie complète du processus sur SERVOR ;
- la compatibilité avec les trois modèles de caméra prévus.

Le moteur corrigé reste donc un candidat expérimental.

##### 4.3.4.9 Analyse détaillée de la récupération DASH et des credentials

Cette sous-section complète l'analyse précédente à partir des déclarations et extraits identifiés dans le `content.js` version 0.5.1.

Les offsets sont des positions en octets dans le fichier source de 69 902 octets identifié par le SHA-256 :

`ed6210d52a85cbe161581e54c09f574068462360f10efaefa43bf42aa4eb91e1`

Aucun code n'a été exécuté pour produire ces constats.

**A. État de session construit par `y()`**

À l'offset 20607, le code contient une fonction fléchée :

`const y=()=>({manifestUrl:null,mediaTemplate:null,initTemplate:null,tracks:new Set})`

Elle construit un objet d'état initial comprenant :
- `manifestUrl` ;
- `mediaTemplate` ;
- `initTemplate` ;
- `tracks`, initialisé sous forme de `Set`.

Cet objet constitue un enregistrement de suivi des informations nécessaires à la récupération et à l'assemblage des fragments DASH.

L'offset 20607 correspond à l'initialisation de cet état. Une autre occurrence de `manifestUrl` apparaît à l'offset 23401 dans le traitement d'un message associé à la source du lecteur.

Le code observé adopte ou corrige alors l'URL du manifeste à partir de la source du lecteur, puis réinitialise les informations de templates et de pistes lorsque cet état doit être actualisé.

L'association des informations au lecteur et à la carte événement dépend également de la logique de suivi de la carte survolée. Une fenêtre temporelle de 2500 ms intervient dans la détection d'un changement récent de carte.

**Interprétation :** les URL et modèles de fragments ne sont pas présentés comme des constantes globales indépendantes. Ils sont associés à un état de lecture construit et actualisé dans le contexte de l'interface Wyze.

Cela renforce la dépendance fonctionnelle à l'observation du lecteur et de ses requêtes.

Cela ne prouve toutefois pas qu'une URL capturée ne puisse jamais être réutilisée hors du navigateur. Cette possibilité reste à tester séparément.

**B. Reconstruction d'une URL de fragment par `D()`**

À l'offset 23714 :

`function D(e,t,n,o)`

Cette fonction reconstruit une URL de fragment à partir des modèles observés.

Son comportement visible est le suivant :

1. Pour un fragment de type `init`, elle privilégie `initTemplate`, avec repli sur `mediaTemplate`.
2. Pour un fragment de type média, elle privilégie `mediaTemplate`, avec repli sur `initTemplate`.
3. Si aucun modèle n'est disponible, elle lève `Error("No fragment URL has been observed yet")`.
4. Elle construit un objet `URL` à partir du modèle retenu.
5. Elle remplace le dernier composant du chemin par `getMP4InitFragment.mp4` ou `getMP4MediaFragment.mp4`, selon le type demandé.
6. Elle ajoute `TrackNumber` lorsque le numéro de piste est fourni.
7. Elle ajoute `SequenceNumber` lorsque le numéro de séquence est fourni, ou supprime ce paramètre lorsqu'il ne l'est pas.
8. Elle restitue l'URL en restaurant la notation `$Number$` lorsque celle-ci avait été encodée sous la forme `%24Number%24`.

Le code démontre donc la reconstruction d'une URL à partir d'un modèle observé dans le contexte du lecteur.

Il ne démontre pas que cette URL reste valide après expiration de la session, ni qu'elle puisse être utilisée depuis le NAS avec les mêmes droits.

**C. Récupération HTTP par `L()`**

Déclaration identifiée à l'offset 23938 :

`async function L(e,n=0,o=t,r=null)`

La fonction effectue notamment :

`fetch(e,{credentials:o,cache:"no-store"})`

Elle reçoit donc une URL, un compteur de tentative, un mode de credentials et un objet facultatif de suivi de progression.

Le comportement observé :
- La première requête utilise le mode de credentials transmis.
- En cas d'exception réseau avec `credentials: "omit"`, la fonction tente une seconde requête avec `credentials: "include"`.
- Si cette tentative réussit, la variable de configuration `t` est modifiée en `"include"`.
- En cas de réponse HTTP 401 ou 403 avec `omit`, une tentative avec `include` est également effectuée.
- Les réponses 4xx autres que ces cas sont examinées via l'en-tête `x-amzn-ErrorType`.
- Les valeurs correspondant à `Expired`, `InvalidArgument` ou `NotAuthorized` déclenchent une erreur identifiée comme `Wyze streaming session expired`.
- Les autres réponses 4xx conduisent à `null`.
- Les réponses non réussies de type 5xx sont réessayées jusqu'à deux fois supplémentaires avant qu'une erreur HTTP soit levée.
- Lorsque la réponse contient un flux lisible, la fonction lit le corps progressivement et actualise les informations de progression.
- Lorsque le flux n'est pas disponible, elle utilise `arrayBuffer()`.

**D. Valeur initiale de la variable de credentials**

Le relevé de `content.js` identifie à l'offset 19728 le début d'une fermeture contenant :

`let t="omit",n={...e.DEFAULTS}`

Cette initialisation est dans le contexte fonctionnel qui contient la logique de récupération examinée.

La valeur initiale de `t` est donc bien `"omit"`.

Le comportement de repli décrit dans la section précédente est ainsi confirmé par deux éléments du même code :
- valeur initiale `omit` ;
- changement de `t` vers `include` après réussite d'une tentative utilisant les credentials.

La bascule est persistante dans cette variable de contexte pour les appels ultérieurs qui utilisent sa valeur.

**Conséquence :** Optimyze essaie d'abord de récupérer les ressources sans transmettre les credentials du navigateur, mais sait utiliser les credentials lorsque cette première stratégie échoue.

Cela constitue un indice fort d'une dépendance possible aux cookies ou à l'état d'authentification du navigateur.

Il ne faut cependant pas conclure que les cookies sont l'unique mécanisme d'authentification, ni que leur copie suffirait à rendre les requêtes autonomes sur SERVOR.

**E. Wrapper `N()`**

Le code définit immédiatement après `L()` un wrapper de la forme :

`const N=(e,n=null)=>L(e,0,t,n).catch(()=>null)`

Ce wrapper :
- appelle `L()` avec le mode de credentials courant ;
- transmet éventuellement l'objet de progression ;
- transforme les erreurs rejetées en résultat `null`.

Cela signifie que certains appelants de `N()` ne reçoivent pas nécessairement le détail de l'erreur HTTP ou réseau d'origine.

Il faudra tenir compte de cette perte d'information lors de l'analyse des chemins d'échec.

**F. Récupération et analyse du manifeste par `P()`**

Le code contient :

`async function P(e)`

La fonction :
- lit `e.manifestUrl` ;
- retourne une liste vide si aucune URL de manifeste n'a été observée ;
- effectue un `fetch()` du manifeste avec le mode de credentials courant ;
- vérifie le statut HTTP ;
- lit le contenu texte ;
- analyse le document XML avec `DOMParser` ;
- vérifie la présence d'un élément `MPD` ;
- extrait notamment la durée de présentation, l'heure de disponibilité et les structures `AdaptationSet` et `SegmentTemplate` ;
- récupère les modèles d'URL média nécessaires à la suite du traitement.

Le code de journalisation du manifeste applique une expurgation à certains paramètres nommés `Token`, `Signature` et `Key`.

Cette protection est un constat positif, mais sa portée est limitée à cette opération de journalisation identifiée.

Elle ne démontre pas que toutes les autres fonctions de journalisation, tous les messages d'erreur ou toutes les sorties de diagnostic expurgent systématiquement les URL et paramètres sensibles.

Une vérification distincte des autres chemins de journalisation reste nécessaire avant toute réutilisation du mécanisme.

**G. Préparation du fragment d'initialisation par `B()`**

Déclaration unique repérée à l'offset 27525 :

`async function B(e,t,n)`

Les recherches `async function B(` et `function B(` retrouvent la même déclaration. Elles ne correspondent pas à deux fonctions différentes.

Le comportement du corps est le suivant :

1. Si `t.init` est présent, la fonction tente de le récupérer via `N(t.init)`.
2. Si cette récupération réussit, elle retourne les données obtenues.
3. En cas d'échec, elle journalise l'échec de l'URL d'initialisation.
4. Elle inspecte ensuite `n[0]` en parcourant les boîtes MP4.
5. Si une boîte `moov` est trouvée avant une boîte `moof` ou `mdat`, elle considère ce premier bloc comme contenant déjà le fragment d'initialisation attendu et le retourne.
6. Sinon, si un modèle `mediaTemplate` ou `initTemplate` est disponible, elle reconstruit une URL d'initialisation avec `D()` et tente de la récupérer via `N()`.
7. Si aucune voie ne fonctionne, elle retourne `null`.

Le rôle visible est celui d'une routine de préparation ou de récupération du fragment d'initialisation MP4 d'une piste DASH.

**Limite d'interprétation :** le contrat complet des paramètres `e`, `t` et `n` ne doit pas être déduit du seul corps de la fonction. Les appelants de `B()` doivent encore être examinés pour confirmer précisément la nature des données transmises, notamment celle de `n[0]`.

**H. Synthèse du chemin DASH observé**

Les éléments examinés permettent de décrire le mécanisme général suivant :

1. `inject.js` observe les requêtes du lecteur Wyze.
2. Les URL reconnues sont transmises à `content.js`.


3. `content.js` associe les URL à un état de lecture contenant le manifeste et les modèles de fragments.
4. `P()` récupère et analyse le manifeste DASH.
5. `D()` reconstruit les URL de fragments à partir des modèles observés.
6. `L()` récupère les ressources en essayant d'abord les requêtes sans credentials, puis éventuellement avec ceux du navigateur.
7. `N()` fournit une interface simplifiée qui transforme les erreurs en résultat `null`.
8. `B()` prépare ou récupère les fragments d'initialisation nécessaires à une piste.
9. Les routines MP4 traitent ensuite les fragments et construisent le conteneur final.

Cette séquence décrit les responsabilités observées dans le code. L'ordre exact des appels et le contrat complet des paramètres doivent encore être confirmés par l'examen des appelants.

**Conclusion technique :** Optimyze est conçu pour exploiter les informations de lecture déjà observées dans le contexte Wyze Web View. Il ne s'agit pas d'un client autonome disposant d'une méthode documentée pour retrouver à lui seul les ressources de n'importe quel événement.

##### 4.3.4.10 Ce qui reste à démontrer pour Optimyze

- Le détail complet des appelants de `B()` et le contrat de ses paramètres.
- Les conditions exactes d'adoption et de remplacement de `manifestUrl`.
- La gestion complète des cookies et des credentials.
- Les conditions de renouvellement des URL temporaires.
- La possibilité de reproduire le mécanisme hors navigateur.
- La compatibilité avec la Sonnette Grille.
- La compatibilité future avec les Outdoor Cam.
- La possibilité de récupérer les clips sans session Web active.
- La robustesse du moteur sur des flux DASH réels et leurs éventuelles particularités.
- La couverture de l'expurgation des URL et paramètres sensibles dans tous les chemins de journalisation.

Aucune installation ou connexion de compte Wyze via Optimyze n'est autorisée.

##### 4.3.4.11 Pièges liés aux fonctions homonymes dans le JavaScript minifié

L'analyse de `content.js` a révélé plusieurs noms de fonctions déclarés plusieurs fois.

Ce phénomène est particulièrement piégeux dans un fichier minifié : les identifiants courts sont réutilisés pour réduire la taille du code.

**Une recherche textuelle sur un nom ne suffit donc pas à identifier une fonction.**

Il faut distinguer :
- les déclarations de fonctions nommées ;
- les appels à une fonction ;
- les fonctions fléchées et expressions de fonctions ;
- les identifiants locaux réutilisés dans des fonctions différentes ;
- les portées lexicales dans lesquelles ces identifiants sont définis.

Les offsets ci-dessous sont des positions en octets, calculées dans le fichier `content.js` identifié par le SHA-256 :

`ed6210d52a85cbe161581e54c09f574068462360f10efaefa43bf42aa4eb91e1`

Taille : 69 902 octets.

Le fichier est minifié sur une seule ligne. Les offsets en octets sont donc plus utiles que des numéros de ligne.

**A. Les deux déclarations `function g()`**

| Offset | Signature | Fonction |
|---:|---|---|
| 2327 | `function g(e,t)` | Application d'un modèle de nom de fichier |
| 8441 | `function g(e,t,n)` | Construction de la boîte MP4 `moov` |

Première déclaration, offset 2327 :

`function g(e,t)`

Cette fonction :
- remplace les variables d'un modèle de nom de fichier ;
- nettoie les valeurs insérées ;
- normalise les séparateurs et les espaces ;
- est exposée dans l'objet retourné sous le nom `applyPattern` ;
- est utilisée par `buildFilename`.

L'appel identifié dans le contexte de `buildFilename` apparaît à l'offset 3102.

Deuxième déclaration, offset 8441 :

`function g(e,t,n)`

Cette fonction appartient au moteur MP4.

Elle :
- construit la boîte `moov` ;
- calcule les durées des pistes ;
- construit notamment les métadonnées `mvhd` ;
- construit les structures `trak`, dont `tkhd` et `mdia`.

Les appels identifiés dans le constructeur MP4 apparaissent aux offsets 12713 et 12822.

Il s'agit de deux fonctions de responsabilités totalement différentes.

Retenir la première occurrence de `function g` aurait conduit à extraire une fonction de nommage de fichiers à la place du constructeur MP4.

**B. Les deux déclarations `function u()`**

| Offset | Signature | Fonction |
|---:|---|---|
| 1474 | `function u(e,t,n)` | Enveloppe d'opération asynchrone de stockage |
| 5036 | `function u(e)` | Analyseur du fragment d'initialisation MP4 |

Première déclaration, offset 1474 :

`function u(e,t,n)`

Cette fonction :
- enveloppe une opération asynchrone sur une API de stockage ;
- appelle une méthode telle que `get` ou `set` ;
- gère le callback et, le cas échéant, la Promise retournée ;
- est utilisée par la gestion de l'historique des événements téléchargés ;
- est également utilisée pour les paramètres sonores.

Appels identifiés dans les contextes examinés :
- offset 1652 : lecture de l'historique ;
- offset 1914 : écriture de l'historique ;
- offset 1957 : opération de stockage dans la méthode `clear` ;
- offset 2896 : lecture des paramètres sonores ;
- offset 3014 : écriture des paramètres sonores.

Deuxième déclaration, offset 5036 :

`function u(e)`

Cette fonction appartient au moteur MP4.

Elle :
- recherche la boîte `moov` ;
- analyse `mvhd` ;
- recherche `trak`, `tkhd` et `mdia` ;
- analyse les informations de piste et les descriptions d'échantillons ;
- extrait notamment l'identifiant de piste, le type de média, les dimensions, les échelles de temps et les paramètres nécessaires à la reconstruction.

Appels identifiés dans les contextes examinés :
- offset 11682 ;
- offset 13498 ;
- offset 13777.

Cette fonction est le parseur d'initialisation utilisé par le moteur MP4.

Elle a joué un rôle central dans l'analyse du problème de conservation des edit lists `edts/elst`.

**C. Inventaire des dix noms répétés**

Le relevé des déclarations nommées a trouvé 79 déclarations au total et dix noms déclarés plusieurs fois.

| Nom | Nombre de déclarations | Offsets en octets |
|---|---:|---|
| `a` | 3 | 691, 3653, 14800 |
| `c` | 2 | 1309, 4863 |
| `g` | 2 | 2327, 8441 |
| `h` | 2 | 8225, 20257 |
| `l` | 2 | 1095, 4634 |
| `m` | 2 | 6723, 20121 |
| `n` | 3 | 3239, 14480, 17780 |
| `o` | 3 | 3305, 14601, 19756 |
| `p` | 3 | 2114, 6979, 20181 |
| `u` | 2 | 1474, 5036 |

Les signatures et les rôles identifiés à partir des extraits sont les suivants.

| Nom | Offset | Signature | Rôle identifié |
|---|---:|---|---|
| `a` | 691 | `a(e)` | Sélectionne le modèle de nom de fichier selon le format configuré |
| `a` | 3653 | `a(e,t,n,o)` | Recherche une boîte MP4 d'un type donné dans une plage |
| `a` | 14800 | `a(e,n)` | Construit une configuration audio AAC de type AudioSpecificConfig |
| `c` | 1309 | `c(e)` | Enveloppe une opération d'écriture dans le stockage |
| `c` | 4863 | `c(e,t,n,...o)` | Construit une boîte MP4 avec version, flags et contenu |
| `g` | 2327 | `g(e,t)` | Applique un modèle de nom de fichier |
| `g` | 8441 | `g(e,t,n)` | Construit la boîte MP4 `moov` |
| `h` | 8225 | `h(e)` | Construit la table `stts` en regroupant les durées d'échantillons identiques |
| `h` | 20257 | `h()` | Recherche la carte Wyze située sous le pointeur dans l'interface |
| `l` | 1095 | `l()` | Lit les paramètres depuis le stockage |
| `l` | 4634 | `l(e,...t)` | Sérialise une boîte MP4 et ses données |
| `m` | 6723 | `m(e,t)` | Analyse un fragment média MP4 et ses échantillons |
| `m` | 20121 | `m()` | Suit la carte Wyze actuellement ciblée dans l'interface |
| `n` | 3239 | `n(e,t)` | Lit une valeur entière 64 bits à partir d'une DataView |
| `n` | 14480 | `n(e)` | Décode une valeur audio G.711 μ-law |
| `n` | 17780 | `n(e)` | Calcule un CRC32 |
| `o` | 3305 | `o(e,t)` | Lit un identifiant de boîte MP4 sur quatre caractères |
| `o` | 14601 | `o(e)` | Décode une valeur audio G.711 A-law |
| `o` | 19756 | `o(...e)` | Journalisation conditionnelle des messages Optimyze |
| `p` | 2114 | `p(e)` | Nettoie et normalise un nom de fichier |
| `p` | 6979 | `p(e,o,i,s)` | Analyse les échantillons d'un fragment MP4 |
| `p` | 20181 | `p(e)` | Détermine si une autre carte Wyze est récemment ciblée |

Cet inventaire est fondé sur les signatures et les extraits de corps examinés. Il ne signifie pas que les dix groupes représentent dix collisions de portée globale.

En particulier, la réutilisation d'un identifiant minifié dans deux fonctions ou deux fermetures ne signifie pas nécessairement que l'une écrase l'autre. Il faut déterminer la portée de chaque déclaration avant de parler de collision effective à l'exécution.

**D. Distinction entre déclarations et appels**

Un premier relevé a cherché les déclarations à partir de `function`, puis les occurrences d'appel à partir du nom lui-même.

Cette méthode avait un défaut : les offsets ne commençaient pas au même caractère.

Par exemple :
- déclaration de `g` : offset 2327 ;
- occurrence de `g(` dans cette déclaration : offset 2336.

La différence est de neuf octets, correspondant au préfixe `function `.

La même différence existe pour les déclarations de `u`.

Il ne faut donc pas comparer directement les offsets des deux recherches pour éliminer les déclarations.
De plus, les occurrences syntaxiques d'un identifiant ne sont pas nécessairement des appels à la fonction étudiée.

Le cas de `u` l'illustre particulièrement bien :
- les appels du stockage utilisent la fonction `u(e,t,n)` de la première portée ;
- les appels du moteur MP4 utilisent la fonction `u(e)` de la seconde portée ;
- d'autres occurrences de `u()` sont des fonctions locales ou des identifiants de fonctions fléchées, notamment dans les modules audio et d'interface.

Les occurrences à proximité des offsets 17258, 17299 et 17311 appartiennent notamment à un identifiant local utilisé pour écrire des données WAV. Elles ne doivent pas être attribuées au parseur MP4.

Les occurrences autour des offsets 49072 et 49434 à 49453 sont également dans un contexte local de gestion de progression. Celles observées autour des offsets 61838 et 62857 appartiennent à l'interface.

Il est donc incorrect de conclure qu'une fonction appelée `u` est systématiquement le parseur MP4.

**E. Méthode obligatoire pour toute extraction ultérieure**

Pour chaque fonction minifiée étudiée :

1. Calculer et conserver le SHA-256 du fichier source.
2. Rechercher toutes les déclarations portant le nom concerné.
3. Relever leurs positions exactes en octets.
4. Comparer leurs signatures et leurs corps.
5. Examiner les fonctions qui les appellent.
6. Vérifier les données consommées et les valeurs retournées.
7. Identifier les portées lexicales et les fonctions locales.
8. Distinguer les appels effectifs des déclarations et des simples occurrences textuelles.
9. Confirmer le rôle à partir du contexte statiquement identifiable.
10. Extraire uniquement la déclaration dont le rôle a été démontré.
11. Conserver une référence à la position et au SHA-256 du fichier source.

Ne jamais se contenter de la première occurrence retournée par `grep`, une recherche textuelle ou un script d'extraction.

**Conséquence pour la reproductibilité**

L'extraction du moteur MP4 doit être considérée comme une opération d'analyse structurée, et non comme une simple copie de fonctions identifiées par leur nom.

Les offsets et les signatures de ce document concernent exclusivement le `content.js` version 0.5.1 identifié par le SHA-256 indiqué ci-dessus.

Toute nouvelle version de l'extension devra faire l'objet d'une nouvelle vérification. Les noms et positions observés dans la version 0.5.1 ne doivent pas être supposés stables.


#### 4.3.5 Reconstitution détaillée de la chaîne de lecture DASH — 25 novembre 2026

Une analyse complémentaire de `content.js` a permis de préciser comment Optimyze obtient les URL de lecture et comment il exploite le manifeste DASH.

Cette analyse est fondée sur le fichier local identifié en section 4.3. Les recherches ont porté sur toutes les occurrences de `manifestUrl`, `mediaTemplate` et `initTemplate`, sur le gestionnaire des messages `__wyzeDownloader` et sur les fonctions de traitement du manifeste.

Aucun script de l'extension n'a été exécuté. Aucune requête Wyze n'a été effectuée dans le cadre de cette analyse.

##### 4.3.5.1 Classification des requêtes interceptées

Le gestionnaire de messages de `content.js` reçoit les URL transmises par `inject.js` avec le marqueur :

`__wyzeDownloader: "url"`

Il analyse le chemin de chaque URL et distingue trois catégories :

| Catégorie | Motif détecté | Information conservée |
|---|---|---|
| Manifeste | `getDASHManifest` ou `getMPDManifest` | `manifestUrl` |
| Fragment média | `getMP4MediaFragment` | `mediaTemplate` |
| Fragment d'initialisation | `getMP4InitFragment` | `initTemplate` |

Le code utilise les expressions régulières suivantes pour reconnaître les catégories :

```js
/get(DASH|MPD)Manifest/i
/getMP4MediaFragment/i
/getMP4InitFragment/i
```

Pour les fragments, le gestionnaire récupère également le paramètre `TrackNumber`, lorsqu'il est présent, et l'ajoute à l'ensemble des pistes connues.

Les trois informations ne sont donc pas déduites d'un même objet ni générées uniquement à partir du manifeste : elles sont capturées à partir des requêtes réellement observées pendant la lecture.

##### 4.3.5.2 Association des requêtes au bon événement

Le code ne conserve pas indistinctement toutes les URL observées.

Il tente de rattacher chaque requête à un contexte de lecture pertinent :

- lecteur global ou lecteur actif ;
- fenêtre modale de lecture ;
- carte vidéo actuellement chargée ;
- carte vidéo survolée par le pointeur.

Le code prévoit également un cas ambigu lorsqu'une carte est en cours de chargement et que le pointeur vient d'entrer sur une autre carte.

Cette association est importante : les URL d'un événement ne doivent pas être mélangées avec celles d'un autre événement.

Le gestionnaire conserve un état par contexte, comprenant notamment :

```js
{
  manifestUrl: null,
  mediaTemplate: null,
  initTemplate: null,
  tracks: new Set()
}
```

Lorsqu'une nouvelle URL de manifeste est adoptée depuis le lecteur, le code réinitialise les deux modèles de fragments, l'ensemble des pistes et l'indicateur d'échec du manifeste. Cela évite de réutiliser les modèles observés pour une lecture précédente.

##### 4.3.5.3 Récupération du manifeste depuis le lecteur

Une seconde voie permet à `content.js` de demander au contexte de la page l'URL courante du lecteur.

Le mécanisme est le suivant :

1. `content.js` envoie un message `ask-src`.
2. `inject.js` recherche le lecteur vidéo correspondant.
3. Il tente de lire `player.currentSrc()`.
4. L'URL est renvoyée avec le marqueur `__wyzeDownloader: "src"`.
5. `content.js` adopte cette URL comme `manifestUrl` si elle diffère de celle déjà connue.

Lors de cette adoption, `mediaTemplate` et `initTemplate` sont remis à `null`, les pistes sont réinitialisées et l'état d'échec du manifeste est effacé.

Ce mécanisme confirme qu'Optimyze peut obtenir l'URL du manifeste directement depuis le lecteur Wyze, en complément de l'interception des requêtes réseau.

Il ne démontre pas que cette URL peut être obtenue indépendamment du lecteur ou de la session Web View.

##### 4.3.5.4 Analyse du manifeste par `P()`

La fonction `P(e)` est le parseur principal du manifeste DASH.

Elle commence par vérifier la présence de `e.manifestUrl`, puis effectue une requête :

```js
fetch(n, { credentials: t })
```

Elle vérifie la réponse HTTP et lit le manifeste comme texte. En cas d'échec de récupération ou de réponse HTTP non valide, elle positionne `manifestFailed` et retourne une liste vide.

Le texte est ensuite analysé avec `DOMParser` en XML.

Le parseur extrait notamment :

- `mediaPresentationDuration` depuis l'élément `MPD` ;
- `availabilityStartTime`, lorsqu'il est présent ;
- les éléments `AdaptationSet` ;
- les éléments `SegmentTemplate` ;
- l'attribut `media` du modèle de segments ;
- le `TrackNumber`, lorsqu'il est présent dans l'URL du modèle ;
- `SegmentTimeline` et le nombre de segments calculé à partir des éléments `S` et de leur répétition `r` ;
- à défaut de `SegmentTimeline`, une estimation du nombre de segments à partir de `duration`, `timescale` et de la durée de présentation ;
- `initialization` ;
- `startNumber` ;
- `mimeType` ;
- `audioSamplingRate`, lorsqu'il est disponible.

Les URL relatives du manifeste sont résolues par rapport à l'URL du manifeste.

Pour chaque piste exploitable, la fonction retourne un objet contenant notamment :

- `number` ;
- `media` ;
- `init` ;
- `count` ;
- `startNumber` ;
- `mime` ;
- `sampleRate`.

**Point important :** le parseur ne renseigne pas directement `e.mediaTemplate` ou `e.initTemplate`. Ces deux propriétés proviennent du gestionnaire des requêtes interceptées. Le manifeste fournit une description des pistes et des modèles de segments, tandis que les modèles de fragments observés dans le trafic restent conservés séparément dans l'état du lecteur.

##### 4.3.5.5 Construction et téléchargement des fragments

La fonction `D(e, type, trackNumber, sequenceNumber)` construit une URL de fragment à partir d'une URL déjà observée.

Elle sélectionne :

- `initTemplate` ou `mediaTemplate` selon le type demandé ;
- le modèle de l'autre type en solution de repli, si nécessaire.

Elle remplace le dernier élément du chemin par :

- `getMP4InitFragment.mp4` pour l'initialisation ;
- `getMP4MediaFragment.mp4` pour les fragments média.

Elle renseigne ensuite les paramètres `TrackNumber` et, le cas échéant, `SequenceNumber`.

La fonction `R(e, n)` remplace le marqueur `$Number$` dans les modèles DASH par le numéro de séquence demandé. Elle prend également en charge le formatage numérique de type `$Number%0Nd$` et l'échappement `$$`.

La fonction `I(e, ...)` récupère les segments successifs de la piste. Elle utilise le nombre de segments et le numéro de départ fournis par le manifeste, avec une limite de sécurité de 20 000 segments.

La fonction `B(...)` obtient le segment d'initialisation de la piste selon trois possibilités :

1. utiliser directement l'URL `init` extraite du manifeste ;
2. réutiliser le premier fragment média si celui-ci contient déjà une boîte `moov` ;
3. construire une URL d'initialisation à partir d'un modèle de fragment déjà observé.

Le dernier cas dépend donc de la capture préalable d'une URL de fragment.

##### 4.3.5.6 Dépendance à la session du navigateur

Les fonctions de récupération utilisent `fetch()` avec le mode `credentials` défini dans le script.

Le code prévoit également des mécanismes de reprise et de gestion des erreurs HTTP, notamment pour les réponses 401 et 403. Certaines récupérations utilisent `cache: "no-store"`.

Le téléchargement dépend donc du contexte d'authentification et des possibilités de requête offertes par la page Wyze.

L'analyse statique ne permet pas d'affirmer que les credentials sont exclusivement des cookies, ni d'établir à elle seule le détail complet du mécanisme d'authentification. Elle démontre en revanche qu'Optimyze ne traite pas les URL comme des ressources publiques indépendantes de toute session.

Lorsque le script ne dispose pas d'une session exploitable, il peut échouer avec le message :

`Could not load this event - hover it until it plays, then click again`

Lorsque le manifeste a échoué, le code peut également signaler que le lien de l'événement a expiré.

##### 4.3.5.7 Conséquences pour une récupération autonome sur SERVOR

L'analyse permet de distinguer trois catégories d'informations :

| Information | Origine | Dépendance constatée |
|---|---|---|
| URL du manifeste | Requête interceptée ou `player.currentSrc()` | Lecteur Wyze / session Web View |
| Modèles des fragments d'initialisation et média | Requêtes interceptées pendant la lecture | Trafic de lecture du navigateur |
| Description des pistes et des segments | Analyse du MPD par `P()` | URL du manifeste et accès authentifié |

Optimyze n'est donc pas un simple client API autonome auquel il suffirait de fournir un identifiant d'événement.

Son fonctionnement documenté repose sur une lecture Wyze préalablement engagée dans le navigateur, l'observation des URL de ressources et l'utilisation du contexte de requête de la page.

Une adaptation sur SERVOR devrait reproduire ou remplacer explicitement ces fonctions :

- obtenir une URL de manifeste exploitable ;
- obtenir les modèles de fragments nécessaires ;
- disposer d'un mécanisme d'authentification compatible ;
- récupérer les fragments ;
- reconstruire et vérifier le MP4.

Le moteur MP4 extrait et testé en section 4.3.4 ne résout que la dernière partie de cette chaîne. Sa validation sur médias synthétiques ne prouve pas que les ressources Wyze peuvent être obtenues.

**Conclusion technique :** Optimyze constitue une preuve de faisabilité du téléchargement et de l'assemblage de fragments DASH dans le contexte de Wyze Web View. Il ne constitue pas une preuve de récupération autonome depuis SERVOR, sans navigateur.



---

## 5. Authentification Wyze

Une clé API personnelle a été créée depuis le portail officiel :

https://developer-api-console.wyze.com/#/apikey/view

Documentation :

https://support.wyze.com/hc/en-us/articles/16129834216731-Creating-an-API-Key

Les valeurs Key ID et API Key sont conservées localement et ne doivent jamais être publiées.

Script de test :

`/tmp/wyze-audit.hiRZRx/auth-check.js`

L'authentification utilise notamment :
- `https://auth-prod.api.wyze.com/api/user/login`
- une requête POST ;
- un mot de passe transformé par triple MD5 ;
- des en-têtes comprenant notamment `x-api-key`, `apikey` et `keyid`.

Résultat du 22 novembre 2026 :
- HTTP 200 ;
- `access_token` présent ;
- `refresh_token` présent ;
- authentification validée.

Les jetons sont stockés dans `secrets/session-tokens.json`.

La méthode `getRefreshToken()` de wyze-node effectue un POST vers :

`https://api.wyzecam.com/app/user/refresh_token`

Aucun renouvellement n'a été exécuté pendant les essais documentés.

La validation de l'authentification ne démontre pas que tous les endpoints vidéo sont utilisables.

---

## 6. Identification de la caméra

Endpoint interrogé :

`https://api.wyzecam.com/app/v2/home_page/get_object_list`

Résultat : HTTP 200.

Caméra identifiée :

| Champ | Valeur |
|---|---|
| Nom | Sonnette Grille |
| Modèle | GW_BE1 |
| Identifiant Wyze | GW_BE1_7C78B2A71D53 |
| Firmware | Valeur observée dans l'inventaire initial |
| Hardware | Valeur observée dans l'inventaire initial |
| Type | Camera |

L'identifiant retourné par Wyze est conservé exactement comme fourni.

**Identification de la caméra pilote : validée.**

Les valeurs de firmware et de hardware devront être rattachées à une sortie source expurgée avant d'être considérées comme des preuves documentaires autonomes.

---

## 7. Récupération des événements cloud

Endpoint :

`https://api.wyzecam.com/app/v2/device/get_event_list`

Méthode : POST.

Méthode correspondante dans wyze-node : `getEventList(options)`.

Paramètres identifiés :
- `count`
- `event_type`
- `device_mac_list`
- `event_value_list`
- `event_tag_list`
- `order_by`
- `end_time`
- `begin_time`

Résultats observés le 22 novembre 2026 :
- HTTP 200.
- Code Wyze 1 — SUCCESS.
- 9 événements dans une première fenêtre de 24 heures.
- 10 événements lors d'une interrogation ultérieure.
- Événements associés à la Sonnette Grille.
- `event_value` observé : 13.
- `read_state` observé : 0 ; signification non interprétée sans documentation.
- Présence des champs `file_list` et `event_resources`.

La lecture des événements est validée expérimentalement pour la caméra pilote.

### 7.1 Ressources des événements

Les événements examinés présentent notamment :

1. Une ressource S3, `resource_version: 0`, type 1, statut 2, marquée `required`.
2. Une ressource KVS, `resource_version: 3`, marquée `required` et `is_playable: true`, avec `begin_time` et `end_time`.

Les fenêtres KVS observées ont des durées variables.

La ressource `file_list` examinée contient une URL S3 présignée dont le chemin se termine par `.jpg`.

Elle est considérée comme une image ou une miniature, et non comme le clip vidéo.

Aucun téléchargement de cette ressource n'a été effectué.

Les URL présignées, identifiants de fichiers, mots de passe de chiffrement et paramètres sensibles ne doivent jamais être publiés.

---

## 8. Tentatives d'obtention d'une URL de replay

### 8.1 Tentatives via l'API Replay v1

Méthode identifiée dans wyze-node :

`getEventVideoURL(options)`

Endpoint :

`https://beta-ams-api.wyzecam.com/api/v1/kinesis/replay_url/get`

La méthode envoie notamment :
- `device_mac`
- `begin_time`
- `end_time`
- `expires`
- `max_manifest_fragment`
- `device_model`
- paramètres `sc` et `sv` propres à l'API v1 ;
- champs communs construits par `getRequestBodyData()`.

La méthode retourne `result.data`, mais ne télécharge pas elle-même la vidéo.

Script local :

`/tmp/wyze-audit.hiRZRx/replay-url-check.js`

Le script utilise Node.js natif et lit le jeton depuis le fichier secret.

Il masque les informations sensibles dans les sorties et ne télécharge aucun média.

Trois appels autorisés ont été effectués sur une fenêtre d'événement réelle de la Sonnette Grille.

Résultat observé :
- HTTP 500 ;
- réponse JSON contenant `timestamp`, `path`, `status`, `error` et `requestId` ;
- absence de champ `data` ;
- absence de code d'erreur Wyze exploitable.

Interprétation :
- Il s'agit d'une erreur HTTP 500 générique du service.
- Ce résultat ne démontre ni un jeton invalide, ni l'indisponibilité du clip, ni une incompatibilité définitive du modèle.
- La comparaison hors réseau de la requête Axios avec le script Node natif reste à effectuer.
- Trois tentatives ont échoué avec HTTP 500.
- Aucun nouvel appel à cet endpoint ne doit être effectué sans autorisation explicite.
- Aucun clip n'a été téléchargé.

### 8.2 Analyse statique de l'endpoint KVS Replay v4 — 25 novembre 2026
L'APK Wyze 3.26.0.1046 contient un parcours de récupération d'URL Replay v4 utilisant l'endpoint :

`https://kvs-service.wyzecam.com/app/v4/replay_url`

L'analyse statique a identifié deux implémentations distinctes de cet endpoint :

- un parcours fondé sur Ktor, déclenché depuis `EventGroupViewModel` et `EventGroupRepositoryRemoteImplementation` ;
- un parcours fondé sur `WyzeEventNet.u()`, utilisant le mécanisme de signature Signature2.

Le premier parcours transmet notamment les paramètres `device_id`, `product_model`, `start_time`, `end_time`, `is_live` et `resource_version`.

Les deux implémentations et leurs différences sont détaillées en section 22. À ce stade, aucune réponse positive du serveur ni aucune URL réelle exploitable n'ont été obtenues.

La sous-section suivante détaille la remontée de la valeur de version jusqu'au paramètre `resource_version`.

### 8.3 Remontée du paramètre `resource_version` jusqu'à la ressource KVS
L'analyse du DEX de l'APK Wyze 3.26.0.1046 (versionCode 62746) permet désormais de remonter le paramètre `resource_version` jusqu'à l'objet ressource sélectionné par le ViewModel.

**1. Appel depuis `EventGroupViewModel$fetchVideoUrl$2`**

Le ViewModel parcourt une liste de ressources et sélectionne celle dont `Lepu.f()` renvoie la chaîne `"kvs"`.

Il récupère ensuite :
- `deviceId` et `productModel` depuis l'objet appareil ;
- `startTime` et `endTime` depuis les champs temporels de la ressource ;
- une valeur long depuis `Lepu.g()`.

Cette dernière valeur est convertie en entier (`long-to-int`) puis transmise à l'interface `kwc.f(...)`, avec `isLive=false`.

La signature appelée est :

`(String, String, long, long, boolean, int) -> Lu6e;`

Elle correspond au wrapper `getKvsReplayUrl`.

**2. Origine de la valeur transmise**

L'implémentation de `Lepu.g(): long` lit directement le champ `Lepu.b:J` :

`iget-wide ..., Lepu;.b:J`

La méthode de sérialisation `Lepu.j()` confirme que ce champ correspond à l'élément de sérialisation d'index 1 et qu'il est encodé comme un long (`encodeLongElement`).

La chaîne de transmission est donc établie :

`Lepu.b (long) → Lepu.g() → long-to-int → getKvsReplayUrl(..., resourceVersion) → query parameter resource_version`

**3. Limite de l'identification**

Le nom JSON associé à l'élément de sérialisation d'index 1 n'est pas encore identifié. Il serait donc prématuré d'affirmer que le champ JSON source porte lui-même le nom `resource_version`.

En revanche, le lien entre la valeur de `Lepu.b`, sa transmission au wrapper et son utilisation comme paramètre HTTP `resource_version` est démontré par le désassemblage.

**4. Conséquence pour la compatibilité KVS v3**

Cette analyse confirme que le chemin de lecture de l'application utilise une ressource identifiée comme `"kvs"` et transmet sa valeur de version à l'endpoint `/app/v4/replay_url`, avec `is_live=false`.

Elle ne démontre pas encore que la valeur de version de la ressource KVS v3 observée dans la capture `get_event_list` est acceptée par cet endpoint, ni que la réponse obtenue permet effectivement de télécharger et reconstruire le clip.

**État :** remontée du callsite et de la valeur de version établie ; nom JSON source et compatibilité effective KVS v3 non établis.

---

## 9. Architecture cible : Wyze Archive

Le projet ne doit pas se limiter à un script de téléchargement.

L'objectif est un véritable système local d'archivage et de consultation, conçu pour trois caméras à terme.

### 9.1 Composants fonctionnels

**1. Collecteur Wyze**

- Authentification.
- Lecture des événements et métadonnées.
- Filtrage par caméra autorisée.
- Détection des nouveaux événements.
- Gestion des erreurs et renouvellement des jetons.

**2. Extracteur vidéo**

- Obtention des ressources de lecture.
- Récupération des clips enregistrés.
- Vérification de l'intégrité des médias.
- Conversion ou assemblage MP4 si nécessaire.

Le moteur MP4 a passé un premier essai synthétique, mais le mécanisme de récupération des fragments réels reste à déterminer.

**3. Index local**

- Identifiant de l'événement.
- Caméra concernée.
- Date et heure.
- Durée.
- Statut de récupération.
- Référence vers le fichier vidéo.
- Informations utiles à la recherche.

**4. Archive**

- Stockage des fichiers MP4.
- Miniatures.
- Organisation par caméra et date.
- Déduplication.
- Politique de conservation configurable.

**5. API locale**

- Accès aux métadonnées.
- Accès aux vidéos archivées.
- Contrôle des autorisations.
- Interface indépendante des identifiants Wyze.

**6. Interface Web**

L'interface constitue une exigence fonctionnelle du projet, pas une option secondaire.

Elle devra permettre :
- la consultation des trois caméras ;
- la navigation par calendrier ;
- la recherche par date et période ;
- les filtres par caméra ;
- les vignettes des événements ;
- la lecture vidéo directement dans le navigateur ;
- l'activation du son ;
- le téléchargement individuel des clips ;
- l'affichage des métadonnées ;
- le suivi des événements non récupérés ou en erreur.

L'utilisateur ne devra pas avoir à parcourir manuellement les dossiers du NAS pour retrouver une vidéo.

### 9.2 Architecture logique

```text
             WYZE CLOUD
                  |
                  v
            Collecteur Wyze
                  |
                  v
            Extracteur vidéo
                  |
          +-------+-------+
          |               |
          v               v
      Index local     Archive MP4
          |               |
          +-------+-------+
                  |
                  v
              API locale
                  |
                  v
             Interface Web
                  |
                  v
          Lecture des archives
```

### 9.3 Isolation et accès

- Service Docker dédié.
- Volumes indépendants.
- Aucun accès inutile aux autres services.
- Secrets absents de l'image Docker.
- Interface accessible sur le réseau local.
- Accès distant uniquement via les mécanismes sécurisés déjà utilisés sur SERVOR.
- Aucun accès public direct.
- Consultation possible même si le Mac mini est indisponible.

### 9.4 Organisation indicative des archives

```text
Wyze-Archive/
├── Sonnette-Grille/
│   └── AAAA/
│       └── MM/
│           └── JJ/
│               ├── evenement-001.mp4
│               └── evenement-002.mp4
├── Outdoor-Cam-1/
├── Outdoor-Cam-2/
├── Database/
└── Thumbnails/
```

Le répertoire `Corpus-IA` est exclu : les archives vidéo ne font pas partie du corpus RAG.

### 9.5 Stratégies techniques à comparer

**A — API Wyze et Kinesis Replay**

Comprendre l'erreur HTTP 500 et vérifier si ce mécanisme peut être exploité de manière fiable. Aucun nouvel appel à l'endpoint Replay sans autorisation explicite.

**B — Extraction DASH/MP4**

Approfondir l'analyse d'Optimyze et déterminer si les manifestes et fragments observés dans Wyze Web View peuvent être récupérés sans dépendance permanente à Chrome.

Le moteur MP4 a désormais passé un test synthétique audio/vidéo. Les flux réels restent à tester.

**C — Bibliothèque wyze-node**

Réutiliser uniquement les méthodes utiles après audit, sans reprendre son stockage des secrets en clair.

**D — Architecture hybride**

Collecte des événements par API et extraction vidéo par un mécanisme distinct si nécessaire.

Aucune stratégie complète n'est encore validée.

Le choix final devra privilégier :
- la sécurité ;
- la fiabilité ;
- l'autonomie ;
- la simplicité de maintenance ;
- la compatibilité avec les trois caméras ;
- l'indépendance vis-à-vis de l'application mobile.

---

## 10. Interface de consultation : exigences

L'interface Web devra être conçue comme une application autonome de consultation des archives.

### 10.1 Tableau de bord

Afficher :
- les trois caméras ;
- leur état de fonctionnement ;
- le nombre d'événements archivés ;
- les derniers événements ;
- les éventuelles erreurs de synchronisation.

Une caméra en attente de réparation ne devra pas être présentée comme opérationnelle.

### 10.2 Recherche et navigation

Filtres attendus :
- caméra ;
- date ;
- période ;
- événement ;
- statut d'archivage.

Une vue calendrier et une chronologie des événements sont souhaitées.

### 10.3 Lecteur vidéo

Le lecteur devra permettre :
- lecture MP4 ;
- lecture du son ;
- pause et reprise ;
- navigation dans la vidéo ;
- affichage de la date et de la caméra ;
- téléchargement du fichier original.

La lecture devra fonctionner sur ordinateur et smartphone.

### 10.4 Sécurité de l'interface

- Authentification requise.
- Aucun accès direct aux identifiants Wyze.
- Pas de liens publics vers les vidéos.
- API locale avec permissions minimales.
- Protection contre l'accès à des fichiers hors du répertoire d'archives.
- Aucun accès direct à la base de données depuis le navigateur.

### 10.5 Intégration à l'environnement existant

Une entrée dans Homer pourra être ajoutée après validation du système.

Il faudra conserver les principes existants :
- accès LAN direct ;
- accès distant via Tailscale ;
- absence d'exposition publique ;
- authentification appropriée.

Aucune modification de Homer n'est prévue pendant l'audit.

---

## 11. Étapes de validation avant déploiement

| Étape | Travail | Résultat attendu | État |
|---:|---|---|---|
| 1 | Terminer l'analyse statique d'Optimyze | Compréhension du mécanisme | Première phase réalisée |
| 2 | Examiner les autres scripts de l'extension | Cartographie des scripts principaux | `inject.js` et `content.js` examinés ; autres scripts à confirmer |
| 3 | Comparer Axios et Node natif hors réseau | Identifier les différences de requête | À faire |
| 4 | Étudier l'extraction indépendante du navigateur | Choisir une méthode | À faire |
| 5 | Valider le moteur MP4 sur médias synthétiques | Reconstruction audio/vidéo fidèle | **Validé pour le cas synthétique testé** |
| 6 | Documenter les fonctions homonymes de `content.js` | Extraction reproductible | **Inventaire des déclarations nommées et rôles principaux documentés ; portées complètes non formellement cartographiées** |
| 7 | Examiner les appelants de `B()` | Contrat des paramètres confirmé | À faire |
| 8 | Vérifier les autres chemins de journalisation | Couverture de l'expurgation des secrets | À faire |
| 9 | Tester le moteur sur fragments Wyze réels | Compatibilité avec les médias de la caméra | À faire |
| 10 | Définir le modèle de sécurité | Architecture documentée | À faire |
| 11 | Concevoir le prototype isolé | Prototype non productif | À faire |
| 12 | Obtenir une ressource de lecture réelle et inspecter la réponse expurgée | URL et métadonnées comprises | À faire |
| 13 | Demander confirmation avant le téléchargement réel | Autorisation explicite | À faire |
| 14 | Télécharger un premier clip autorisé | Premier fichier récupéré | Non effectué |
| 15 | Vérifier MP4, son et intégrité | Lecture validée | À faire |
| 16 | Auditer le prototype | Risques identifiés et corrigés | À faire |
| 17 | Soumettre le déploiement à validation | Autorisation préalable | À faire |
| 18 | Installer le service sur SERVOR | Déploiement contrôlé | Non commencé |
| 19 | Construire l'interface de consultation | Archives accessibles | À faire |
| 20 | Réparer et diagnostiquer les Outdoor Cam | Éligibilité à l'intégration | En attente |
| 21 | Intégrer chaque Outdoor Cam séparément | Extension progressive | Non commencé |

Aucune étape ne doit être considérée comme validée sans résultat expérimental.

La validation synthétique du moteur MP4 ne remplace pas le test d'un véritable fichier Wyze.

---

## 12. Architecture cible et exigences de sécurité

L'objectif est de disposer d'une chaîne locale permettant de récupérer, analyser et reconstruire les vidéos Wyze, sans dépendre durablement de l'interface Web du fabricant.

Cette architecture reste un objectif à valider. Les essais réalisés ne démontrent pas encore qu'une récupération autonome des clips est possible.

### 12.1 Principes à respecter

- Conserver les fichiers et les traitements sur l'environnement local.
- Ne pas exposer les identifiants, mots de passe, jetons d'accès ou URL signées.
- Ne pas réutiliser directement un mécanisme de stockage des jetons en clair sans l'avoir préalablement sécurisé.
- Séparer les essais, les fichiers temporaires et les archives définitives.
- Ne pas modifier la configuration de production du NAS sans validation explicite.
- Ne pas télécharger de clips ni multiplier les appels à l'API Wyze sans autorisation explicite.

### 12.2 Chaîne de traitement envisagée

La chaîne cible comporte plusieurs étapes indépendantes :

1. Authentification auprès du service Wyze.
2. Identification de la caméra et récupération de ses événements.
3. Identification des ressources associées à un événement.
4. Obtention éventuelle d'une URL de lecture ou d'une ressource vidéo.
5. Récupération des fragments vidéo et audio.
6. Analyse des structures MP4 et des fragments.
7. Reconstruction d'un fichier MP4 exploitable.
8. Vérification de l'intégrité et archivage local.

Chaque étape doit être validée séparément. La réussite d'une étape ne prouve pas que les suivantes fonctionneront.

### 12.3 Conditions avant intégration au NAS

Avant toute intégration à SERVOR, il faudra notamment démontrer :

- que la récupération des ressources fonctionne de manière reproductible ;
- que les fragments peuvent être récupérés sans dépendre d'une session Web active, si cette autonomie est recherchée ;
- que les flux vidéo et audio sont reconstruits correctement ;
- que les fichiers obtenus sont lisibles et complets ;
- que les erreurs réseau, les expirations de jetons et les interruptions sont gérées ;
- que les secrets sont conservés dans un emplacement protégé ;
- que les traitements n'altèrent pas les données sources.

Aucune intégration de production n'est autorisée par les seuls résultats des essais en laboratoire.

---

## 13. Méthode de validation

Les validations doivent rester reproductibles et documentées.

### 13.1 Analyse statique

Pour chaque version du code étudiée :

- relever la version et l'origine du fichier ;
- calculer son SHA-256 ;
- identifier les fonctions et leurs appels ;
- vérifier les chemins de données ;
- distinguer les comportements démontrés des hypothèses.

Dans le JavaScript minifié d'Optimyze, un nom de fonction court ne constitue jamais une identification suffisante. Il faut rechercher toutes les déclarations portant ce nom, comparer leur position et leur signature, puis confirmer leur rôle avec les appels et le contexte lexical.

### 13.2 Essais MP4

Les essais du moteur MP4 doivent utiliser des fichiers synthétiques indépendants des caméras Wyze.

Ils doivent vérifier séparément :

- la lecture des boîtes MP4 ;
- l'analyse des structures `moof`, `traf`, `tfhd`, `tfdt` et `trun` ;
- les offsets et les plages de données ;
- la reconstruction des fragments ;
- la conservation des paquets audio et vidéo ;
- la lisibilité du fichier reconstruit.

Les résultats sur un fichier synthétique ne prouvent pas la compatibilité avec les fichiers Wyze.

### 13.3 Traçabilité

Pour chaque essai, conserver :

- la commande exécutée ;
- le résultat obtenu ;
- la version des outils ;
- les empreintes des fichiers concernés ;
- les éventuelles sauvegardes ;
- les limites et les points non vérifiés.

---

## 14. Journal des travaux — jusqu'au 22 novembre 2026

Les essais Wyze ont permis de confirmer le fonctionnement de l'authentification et de la récupération des événements pour la caméra pilote.

La récupération des ressources associées aux événements a également été observée. Les ressources identifiées comprennent des images JPEG hébergées sur S3 et une ressource de type Kinesis Replay.

La demande de récupération d'URL Kinesis Replay a été testée trois fois sur un événement autorisé. Les trois appels ont retourné une erreur HTTP 500 générique.

Aucun clip vidéo n'a été téléchargé.

L'analyse statique d'Optimyze a permis d'identifier les mécanismes d'interception des requêtes du navigateur, de récupération des manifestes DASH et de reconstruction des fragments MP4. Elle ne démontre pas encore que ces mécanismes peuvent être utilisés indépendamment de l'interface Web Wyze.

Le moteur MP4 indépendant a été développé et testé sur un fichier synthétique H.264/AAC. Les tests d'intégration vérifient notamment la conservation des signatures des paquets audio et des images vidéo décodées.

À ce stade, la récupération autonome des vidéos Wyze reste à démontrer.

## 15. Journal des travaux — 23 novembre 2026

### 15.1 Moteur MP4 indépendant : phase 4

La validation d'intégration sur un fichier MP4 fragmenté synthétique contenant de la vidéo H.264 et de l'audio AAC a été corrigée.

La comparaison stricte des empreintes des dernières trames audio décodées n'était pas pertinente : FFmpeg applique un `discard_padding` de 256 échantillons au dernier paquet du fichier reconstruit.

Les paquets AAC compressés sont en revanche comparés directement à l'aide de leurs signatures :

- PTS ;
- durée ;
- taille ;
- SHA-256 des données du paquet.

Les 95 paquets AAC sont ainsi vérifiés. La comparaison des images vidéo décodées reste également effectuée.

Le test d'intégration passe :

- 1 test réussi ;
- 0 échec.

Cette validation démontre la conservation des paquets sur le fichier synthétique utilisé. Elle ne démontre pas encore la compatibilité avec les fragments Wyze.

### 15.2 Moteur MP4 indépendant : phase 5

La phase 5 ajoute sept tests de robustesse au parseur de fragments.

Les cas vérifiés sont :

1. Acceptation de `first_sample_flags` sans `sample_flags`.
2. Acceptation de `sample_flags` sans `first_sample_flags`.
3. Rejet de l'utilisation simultanée de `first_sample_flags` et `sample_flags`.
4. Résolution de `base_data_offset` explicite sur 64 bits avec un `sourceOffset` non nul.
5. Enchaînement de plusieurs boîtes `trun`, la seconde poursuivant les données après la première.
6. Utilisation de la fin des données du `traf` précédent comme base implicite du `traf` suivant.
7. Priorité de `base_data_offset` explicite sur `default-base-is-moof` dans le cas testé.

Une seule ligne a été ajoutée dans `src/fragments/moof-parser.js` pour rejeter la combinaison interdite des deux indicateurs :

```js
if((f.flags & 0x000004) && (f.flags & 0x000400)) fail('first_sample_flags and sample_flags are mutually exclusive');
```

Une sauvegarde du fichier avant modification a été conservée sous :

`src/fragments/moof-parser.js.bak-phase5-trun-flags`

La documentation `README.md` a été actualisée pour présenter les phases 1 à 5 et les nouveaux tests.

### 15.3 Résultat global des tests

La suite complète a été exécutée avec :

```bash
npm test
```

Résultat :

- 25 tests exécutés ;
- 25 réussis ;
- 0 échec ;
- 0 test ignoré ;
- 0 test en attente.

Répartition :

- phases 1 à 3 : 17 tests ;
- phase 4 : 1 test d'intégration ;
- phase 5 : 7 tests de robustesse.

L'environnement utilise Node.js 24.22.3 et FFmpeg/FFprobe 9.0.2.

Le projet est configuré en modules ES (`"type": "module"`) et ne comporte pas de dépendance npm à l'exécution.

### 15.4 Limites de cette validation

Les 25 tests réussis valident uniquement les comportements couverts par les tests actuels.

Ils ne démontrent pas :

- la compatibilité avec toutes les variantes de MP4 fragmenté ;
- la prise en charge de tous les indicateurs et versions de boîtes ;
- la reconstruction de fragments provenant réellement de Wyze ;
- la récupération autonome des clips depuis les services Wyze.

Le moteur reste un outil expérimental en laboratoire.

Aucune modification n'a été effectuée sur SERVOR ou dans l'environnement de production.

### 15.5 Moteur MP4 indépendant sur Mac mini : architecture et pipeline

Le développement du moteur MP4 indépendant est réalisé dans un environnement de laboratoire distinct de SERVOR.

**Environnement :**

- Machine : Mac mini.
- Répertoire du projet : `~/dev/mp4-engine-lab/phase4/mp4-engine`.
- Node.js : 24.22.3.
- FFmpeg : 9.0.2.
- FFprobe : 9.0.2.
- Modules JavaScript ES (`"type": "module"`).
- Aucune dépendance npm à l'exécution.

**Organisation des sources :**

```text
mp4-engine/
├── src/
│   ├── binary/
│   │   └── reader.js
│   ├── boxes/
│   │   ├── parser.js
│   │   └── validator.js
│   ├── fragments/
│   │   └── moof-parser.js
│   ├── tracks/
│   │   └── init-parser.js
│   ├── muxer/
│   │   └── mp4-builder.js
│   └── index.js
├── test/
│   ├── fixtures/
│   │   └── generated-h264-aac-fragmented.mp4
│   ├── phase1.test.js
│   ├── phase2.test.js
│   ├── phase3.test.js
│   ├── phase4.integration.test.js
│   └── phase5.test.js
└── package.json
```

**Interface publique du moteur :**

Le fichier `src/index.js` expose huit fonctions :

- `BinaryReader` : lecture binaire.
- `parseBoxes` : analyse des boîtes MP4.
- `parseChildBoxes` : analyse des boîtes enfants.
- `boxPayload` : accès au contenu des boîtes.
- `validateBoxTree` : validation de l'arborescence.
- `parseInitSegment` : analyse du segment d'initialisation.
- `parseMoof` : analyse des fragments média.
- `buildMp4` : reconstruction du conteneur MP4.

**Pipeline du test d'intégration de phase 4 :**

Le fichier `test/phase4.integration.test.js` démontre la chaîne suivante :

1. Lecture du fichier MP4 fragmenté avec `parseBoxes`.
2. Identification du premier `moof`.
3. Extraction du segment d'initialisation.
4. Analyse des pistes et des valeurs par défaut avec `parseInitSegment`.
5. Analyse de chaque fragment avec `parseMoof`.
6. Extraction des données binaires de chaque échantillon à partir de `dataOffset` et `size`.
7. Regroupement des échantillons par identifiant de piste.
8. Reconstruction du fichier final avec `buildMp4`.
9. Vérification des flux avec FFprobe.
10. Décodage complet avec FFmpeg.
11. Comparaison des empreintes des images vidéo décodées.
12. Comparaison des signatures des paquets AAC : PTS, durée, taille et SHA-256.

Ce pipeline constitue une base d'intégration réutilisable pour étudier la compatibilité avec d'autres fragments DASH.

**Fixture synthétique du Mac mini :**

Le fichier `test/fixtures/generated-h264-aac-fragmented.mp4` est un média synthétique indépendant de Wyze.

Caractéristiques observées avec FFprobe :

- Vidéo H.264 Constrained Baseline, 320 × 240.
- Audio AAC-LC, 48 kHz, mono.
- 20 paquets vidéo.
- 95 paquets audio.
- Durée du conteneur : environ 2,021 secondes.

Un décodage intégral des deux pistes avec FFmpeg a été exécuté :

```bash
ffmpeg -v error -i "$P" -map 0:v:0 -map 0:a:0 -f null -
```

Résultat : code retour 0, aucune erreur de décodage.

**État :** moteur indépendant validé pour les scénarios synthétiques couverts par les 25 tests. La compatibilité avec les fragments provenant réellement de Wyze reste à démontrer.

Ce moteur est distinct du moteur Optimyze extrait et corrigé dans le laboratoire SERVOR. Les deux travaux ne doivent pas être confondus.


---

## 16. Point de reprise — 23 novembre 2026

La phase 6 du moteur MP4 indépendant est temporairement suspendue.

Les 25 tests des phases 1 à 5 sont validés. Les pistes de durcissement recensées précédemment restent des sujets de revue, et non des anomalies démontrées.

### 16.1 Objectif immédiat

Étudier la compatibilité entre :

- le moteur MP4 indépendant développé sur le Mac mini ;
- les fragments DASH conservés dans `/tmp/wyze-audit.hiRZRx/mp4-lab` sur SERVOR.

Aucune modification des sources existantes du moteur ne doit être effectuée pour cette première étude.

### 16.2 Étapes prévues

1. Consolider les informations sur les fichiers DASH présents dans le laboratoire SERVOR.
2. Vérifier leur provenance et leur statut : médias synthétiques ou ressources réellement issues de Wyze.
3. Examiner leur manifeste MPD, leurs segments d'initialisation et leurs fragments média.
4. Comparer les structures des fragments avec les capacités actuelles de `parseInitSegment` et `parseMoof`.
5. Définir un adaptateur isolé permettant de transmettre les échantillons au format attendu par `buildMp4`.
6. Réaliser les essais sur une copie de travail, sans modifier les sources ni les tests existants.
7. Vérifier le MP4 obtenu avec FFprobe et FFmpeg sur le Mac mini.

### 16.3 Conditions de validation

La compatibilité ne sera considérée comme démontrée que si :

- les deux pistes audio et vidéo sont correctement identifiées ;
- les échantillons sont extraits sans erreur d'offset ;
- les durées et les horodatages sont cohérents ;
- la synchronisation audio/vidéo est préservée ;
- le fichier reconstruit est reconnu et intégralement décodable.

### 16.4 Limites et autorisations

- Aucun nouvel appel réseau Wyze sans autorisation explicite.
- Aucun nouvel appel à l'endpoint Kinesis Replay sans autorisation explicite.
- Aucun téléchargement de clip sans confirmation explicite au moment du téléchargement.
- Aucun déploiement ni modification de production sur SERVOR.
- Aucun changement du moteur MP4 avant identification d'un besoin technique démontré et validation d'un test reproductible.

La reprise de la phase 6 interviendra après cette étude d'intégration, si elle reste nécessaire.

---

## 17. État général du projet


| Élément | État |
|---|---|
| Authentification Wyze | Validée lors des essais précédents ; jeton d'accès expiré le 24 novembre ; aucun renouvellement autorisé à ce stade |
| Identification de la caméra pilote | Validée |
| Récupération des événements | Validée |
| Identification des ressources d'événements | Validée ; ressource KVS v3 identifiée pour l'événement cible |
| Récupération de l'ancien Replay v1 | Échec HTTP 500 lors des trois essais |
| Compatibilité de `/app/v4/replay_url` avec GW_BE1 / KVS v3 | Non démontrée |
| Obtention autonome d'une URL de manifeste KVS v3 | Non démontrée ; verrou technique prioritaire |
| Téléchargement d'un clip Wyze | Non réalisé |
| Analyse statique d'Optimyze | Réalisée ; chaîne de lecture DASH détaillée |
| Récupération des ressources DASH sans navigateur | Non démontrée |
| Moteur MP4 indépendant, phases 1 à 5 | 25 tests réussis ; intégration DASH à étudier |
| Compatibilité avec les fragments DASH de SERVOR | À vérifier |
| Compatibilité avec des fragments Wyze réels | Non démontrée |
| Intégration à SERVOR | Non réalisée |
| Adaptation sécurisée de wyze-node sur Mac mini | Prototype adapté dans le laboratoire ; aucune intégration à SERVOR |
| TokenStore — tests unitaires | Candidat `candidate-2026-11-23` : 28 tests réussis ; stockage sécurisé et écritures atomiques vérifiés |
| Intégration fonctionnelle Wyze / TokenStore | À tester avec jetons fictifs |

**Conclusion :** l'analyse statique a progressé jusqu'à l'identification d'un parcours `requestDownloadUrlV2` utilisant potentiellement Replay v4, ainsi que d'un mécanisme de préchargement vidéo fondé sur Media3. Le raccord entre ces deux parcours n'est pas démontré. La récupération effective et la reconstruction d'une vidéo Wyze restent les objectifs techniques à atteindre. Le TokenStore dispose d'un candidat de laboratoire testé, mais n'est pas intégré à SERVOR. Aucune modification de production n'a été effectuée.

## 18. Adaptation sécurisée de wyze-node — laboratoire Mac mini — 23 novembre 2026

### 18.1 Objectif

Étudier la réutilisation de la bibliothèque communautaire `wyze-node` version 2.12.2 pour les futurs traitements Wyze, en remplaçant son stockage local des jetons par un mécanisme indépendant, explicitement injecté et conçu pour protéger les secrets.

La bibliothèque originale utilise `node-localstorage` et initialise automatiquement un répertoire relatif `./scratch`. Ce comportement n'est pas adapté à un service autonome sécurisé.

Le travail est réalisé exclusivement dans un laboratoire sur le Mac mini. Il ne constitue ni une intégration à SERVOR ni une autorisation de connexion supplémentaire à Wyze.

### 18.2 Environnement et séparation des sources

Machine de développement : Mac mini.

Répertoire de travail courant :

`~/dev/mp4-engine-lab/servor-dash-lab`

Environnement :
- Node.js 24.22.3.
- npm 11.19.1.
- Bibliothèque étudiée : `wyze-node` 2.12.2.
- Module CommonJS (`module.exports = Wyze`).

Organisation du laboratoire :

```text
wyze-token-store-lab/
├── token-store.js
├── test-token-store.js
├── wyze-node-source/
│   ├── package.json
│   └── src/
└── wyze-node-adapted/
    ├── package.json
    └── src/
```

Règle impérative :
- `wyze-node-source` conserve les sources originales extraites.
- `wyze-node-adapted` est la seule copie modifiée.
- `token-store.js` est le prototype indépendant de stockage.
- Ne jamais modifier la source originale pour réaliser les adaptations.

Le dossier `wyze-token-store-lab` a été créé avec des permissions privées `700`.

### 18.3 Sauvegarde des éléments de l'audit sur SERVOR

Une archive de travail a été créée dans le dossier partagé Synology `Wyze-Archive`.

Chemin sur SERVOR :

`/volume1/Wyze-Archive/Audit-Wyze-2026-11-22-23`

Les éléments non secrets de l'audit temporaire ont été copiés depuis :

`/tmp/wyze-audit.hiRZRx`

La sauvegarde comprend notamment :
- les scripts de diagnostic ;
- le laboratoire MP4 ;
- les sources `wyze-node` ;
- les fichiers d'analyse statique Optimyze ;
- les archives de sources.

Les secrets ont été volontairement exclus.

Vérification effectuée par comparaison récursive entre le dossier temporaire et la sauvegarde : seule la présence du dossier `secrets` dans la source temporaire explique la différence.

Taille constatée de la sauvegarde : environ 8,6 Mo.

Archive de la bibliothèque `wyze-node` 2.12.2 :

`wyze-node-2.12.2-source.tar.gz`

SHA-256 :

`78a5db3057653a7fbd76a0c2e414f1cb4631868f400c31153e953e9d9c4ed4dd`

Cette sauvegarde est une copie documentaire de laboratoire. Elle ne constitue pas une installation ou un déploiement de la bibliothèque sur SERVOR.

### 18.4 Analyse du stockage original de wyze-node

La bibliothèque originale utilise :

```js
const LocalStorage = require('node-localstorage').LocalStorage
const localStorage = new LocalStorage('./scratch')
```

Le chemin `./scratch` est relatif au répertoire courant du processus Node.js.

Les méthodes concernées dans `src/index.js` sont :

- `getTokens()` : lit `access_token` et `refresh_token` séparément ;
- `setTokens()` : écrit les deux jetons séparément ;
- `login()` : obtient les jetons et les stocke ;
- `getRefreshToken()` : renouvelle les jetons et les stocke.

La bibliothèque relit également les jetons avant plusieurs opérations API.

L'analyse a identifié 19 appels à `getTokens()` dans le fichier `src/index.js`.

La bibliothèque ne doit donc pas être reprise telle quelle pour un futur service autonome.

### 18.5 Prototype indépendant TokenStore

Un prototype a été créé dans :

`wyze-token-store-lab/token-store.js`

Principes déjà implémentés :
- stockage conjoint des deux jetons dans un fichier JSON ;
- répertoire privé ;
- ouverture du fichier avec `O_NOFOLLOW` ;
- vérification que le fichier lu est régulier ;
- validation de la structure JSON ;
- écriture dans un fichier temporaire exclusif ;
- permissions restrictives ;
- synchronisation du fichier avant remplacement ;
- remplacement atomique du fichier de jetons ;
- verrou d'écriture exclusif ;
- vérification de l'identité du verrou lors de sa libération.

Le fichier contient les champs suivants :

- `version` ;
- `accessToken` ;
- `refreshToken` ;
- `updatedAt`.

Lorsque le fichier n'existe pas, `read()` retourne `null`.

Les erreurs autres que `ENOENT` sont propagées.

Tests déjà exécutés avec `node --test` :

- 8 tests réussis ;
- 0 échec.

Les tests couvrent notamment :
- stockage et relecture des deux jetons ;
- permissions privées ;
- rejet des jetons invalides ;
- écritures concurrentes dans le processus de test ;
- refus de remplacer un fichier existant par un lien symbolique ;
- blocage prudent en présence d'un verrou abandonné ;
- conservation des données valides malgré un fichier temporaire orphelin ;
- rejet d'un JSON invalide.

Limites importantes :
- la concurrence entre plusieurs processus n'a pas encore été démontrée ;
- la lecture ne vérifie pas encore explicitement les permissions du fichier existant ;
- la robustesse complète du verrou et de sa libération doit encore être examinée ;
- ce prototype n'est pas un stockage de production validé.

**Mise à jour ultérieure — 23 novembre 2026**

Le prototype a ensuite évolué vers le candidat `candidate-2026-11-23`, dans le laboratoire `wyze-token-store-lab`. Cette version comporte un stockage protégé par permissions restrictives, des écritures atomiques et un verrou d'écriture. La suite de tests du candidat a réussi à **28/28**. L'empreinte du livrable a été vérifiée.

Ce résultat ultérieur ne modifie pas le constat historique des huit tests décrits ci-dessus. Il ne démontre pas encore une intégration fonctionnelle avec Wyze ni un déploiement sur SERVOR.

### 18.6 Adaptation de wyze-node dans la copie de travail

Une copie de travail a été créée :

`wyze-token-store-lab/wyze-node-adapted`

Les modifications effectuées concernent exclusivement :

`wyze-token-store-lab/wyze-node-adapted/src/index.js`

Le constructeur exige désormais un objet `options.tokenStore` fournissant deux méthodes :

```js
read()
write(accessToken, refreshToken)
```

Le stockage est injecté explicitement dans chaque instance de `Wyze`.

La méthode `getTokens()` utilise désormais :

```js
const tokens = await this.tokenStore.read()
```

Si le stockage retourne `null`, les deux propriétés en mémoire sont initialisées à des chaînes vides.

Si le stockage retourne des jetons, les deux propriétés sont renseignées depuis le même objet.

La méthode `setTokens()` utilise désormais :

```js
await this.tokenStore.write(accessToken, refreshToken)
```

Les propriétés de l'instance ne sont mises à jour qu'après confirmation de l'écriture.

Les deux appels à `setTokens()` dans `login()` et `getRefreshToken()` ont également été modifiés pour attendre leur exécution avec `await`.

L'interface publique de la bibliothèque est conservée :

```js
module.exports = Wyze
```

### 18.7 Contrôles déjà effectués sur l'adaptation

Contrôle syntaxique :

```bash
node --check wyze-token-store-lab/wyze-node-adapted/src/index.js
```

Résultat : aucune erreur de syntaxe.

Contrôle des appels :

```bash
grep -nE 'getTokens\(' wyze-token-store-lab/wyze-node-adapted/src/index.js
```

Résultat :
- 19 appels à `getTokens()` ;
- les 19 appels utilisent `await`.

Contrôle de l'ancien stockage :

```bash
grep -RInE 'node-localstorage|LocalStorage|localStorage' \
  wyze-token-store-lab/wyze-node-adapted \
  --exclude-dir=node_modules
```

Résultat :

La seule occurrence restante est la déclaration de dépendance dans :

`wyze-token-store-lab/wyze-node-adapted/package.json`

La dépendance `node-localstorage` n'a donc pas encore été retirée de `package.json`, mais aucun usage correspondant ne subsiste dans le code de la copie adaptée.

Le diff avec la source originale confirme que les changements sont limités :
- suppression de l'initialisation de `node-localstorage` ;
- injection obligatoire de `tokenStore` ;
- lecture et écriture asynchrones ;
- attente des deux opérations d'écriture.

### 18.8 État exact au point de reprise

**Réalisé :**
- sauvegarde des sources originales ;
- création de la copie adaptée ;
- prototype TokenStore ;
- 8 tests du prototype réussis ;
- adaptation de `src/index.js` ;
- contrôle syntaxique réussi ;
- vérification des 19 appels asynchrones ;
- vérification de l'absence d'utilisation de l'ancien stockage dans le code adapté.

**Non réalisé :**
- suppression de `node-localstorage` dans `package.json` ;
- installation ou résolution des dépendances dans la copie adaptée ;
- test d'intégration entre `Wyze` et `TokenStore` ;
- tests de concurrence entre processus ;
- validation complète des permissions et du verrou ;
- test de connexion Wyze avec cette adaptation ;
- déploiement sur SERVOR.

Aucun appel réseau Wyze n'a été effectué pendant cette adaptation.

Aucun jeton réel ne doit être utilisé pour les tests locaux à venir : employer exclusivement des jetons fictifs.

### 18.9 Prochaines étapes

Ordre de travail recommandé :

1. Retirer `node-localstorage` de `package.json` dans la seule copie adaptée, après vérification des usages.
2. Vérifier le JSON de `package.json` et l'absence de toute référence résiduelle.
3. Améliorer les contrôles de sécurité du prototype TokenStore, notamment les permissions du fichier existant.
4. Examiner et tester le verrou avec plusieurs processus Node.js.
5. Écrire des tests d'intégration locaux avec un faux `tokenStore` et des jetons fictifs.
6. Vérifier que le constructeur refuse l'absence de stockage.
7. Vérifier qu'une erreur d'écriture empêche la mise à jour des jetons en mémoire.
8. Vérifier que la lecture et l'écriture des deux jetons restent cohérentes.
9. Réexaminer les chemins de connexion et de renouvellement sans exécuter de requête réseau.
10. Produire un bilan de sécurité avant toute décision d'utilisation sur SERVOR.

### 18.10 Règles à respecter pour la reprise

- Travailler exclusivement sur le Mac mini pour cette phase.
- Ne pas modifier `wyze-node-source`.
- Ne pas modifier les sources du moteur MP4 indépendant.
- Ne pas installer de dépendance sans nécessité démontrée.
- Ne pas effectuer de nouvel appel réseau Wyze sans autorisation explicite.
- Ne pas renouveler les jetons réels sans autorisation explicite.
- Ne pas afficher ni publier les secrets.
- Ne pas utiliser les jetons réels dans les tests.
- Ne pas installer de conteneur ni modifier la production SERVOR.
- Ne pas considérer le prototype TokenStore comme validé pour la production.

**Conclusion :** l'adaptation de `wyze-node` à un stockage injecté est commencée et passe les contrôles statiques. Le remplacement du stockage historique est effectué dans la copie de travail, mais la validation fonctionnelle et la validation de sécurité restent à réaliser. La bibliothèque adaptée demeure un prototype de laboratoire, sans connexion Wyze ni déploiement sur SERVOR.



---

## 19. Point de situation — événement GW_BE1 et verrou de récupération vidéo — 25 novembre 2026

### 19.1 Événement réel identifié

L'analyse locale de la réponse `get_event_list` a permis d'identifier précisément l'événement utilisé comme cible de référence pour la suite des essais.

Fichier de capture :

`/tmp/wyze-audit.hiRZRx/captures/event-list-20261123T150802690Z.json`

Caméra :

- Nom fonctionnel : Sonnette Grille.
- Modèle : `GW_BE1`.

Événement cible :

- `event_ts` : `1795421717004` millisecondes Unix.
- Date UTC : `2026-11-23T08:15:17.004Z`.
- `event_params.beginTime` : `1795421717004`.
- `event_params.endTime` : `1795421737004`.
- Durée calculée : 20 secondes.

**Attention :** `event_ts`, `beginTime` et `endTime` sont des timestamps Unix numériques exprimés en millisecondes. Ils ne sont pas des chaînes de date ISO 8601.

### 19.2 Ressources associées à l'événement

Le champ `event_resources` contient deux ressources distinctes :

| Type de ressource | Version | `required` | `status` |
|---|---:|---:|---|
| `s3` | 0 | `true` | 2 |
| `kvs` | 3 | `true` | `null` |

Autres observations :

- file_params est un objet vide dans la ressource S3 v0 et dans l'entrée correspondante de file_list. Ce champ est absent de l'objet KVS v3.
- Une ressource KVS version 3 est donc explicitement associée à l'événement.
- Un examen complémentaire de la ressource KVS a indiqué `is_playable: true`.
- La ressource KVS v3 ne doit pas être assimilée à l'ancienne ressource Replay v1 ni à une ressource KVS version 0.

La présence de la ressource KVS v3 constitue un élément important : l'événement possède bien une ressource vidéo KVS déclarée par l'API d'événements.

Elle ne fournit toutefois pas, à elle seule, une URL DASH directement exploitable ni les modèles de fragments nécessaires à la récupération.

Aucune interprétation supplémentaire de `status: null` ne doit être faite sans documentation du protocole.


#### 19.2.1 Comparaison de quatre événements de la capture

Une inspection complémentaire de la capture locale a porté sur les quatre événements présents dans `data.event_list`.

Les quatre événements présentent exactement la même structure :

| Champ | Ressource S3 v0 | Ressource KVS v3 |
|---|---|---|
| `required` | `true` | `true` |
| `resource_type` | `s3` | `kvs` |
| `resource_version` | `0` | `3` |
| `file_id` | Présent | Absent |
| `url` | Présent | Absent |
| `file_params` | Objet vide | Absent |
| `status` | `2` | Absent |
| `is_playable` | Absent | `true` |
| `begin_time` / `end_time` | Absents | Présents |

Le champ `file_list` contient également un élément associé à la ressource S3, avec notamment `file_id` et `url`. Les valeurs de ces champs ne sont pas reproduites dans la documentation.

Les quatre événements ont tous `ScanFrameNumber = 0`.

Les durées observées pour les ressources KVS v3 sont respectivement de 20, 15, 15 et 12 secondes.

**Interprétation :**

- Les métadonnées S3 et KVS correspondent à deux ressources distinctes.
- Le `file_id` et l'URL présents dans la ressource S3 ne doivent pas être attribués à la ressource KVS v3.
- La ressource KVS v3 expose une fenêtre temporelle et un indicateur `is_playable`, mais aucun identifiant de fichier ni URL de lecture directe dans la réponse examinée.
- `ScanFrameNumber = 0` est observé, mais son rôle dans la récupération vidéo n'est pas établi.

Cette comparaison confirme que le profil observé sur l'événement cible n'est pas un cas isolé dans cette capture.

Elle ne démontre pas que la ressource S3 contient le clip vidéo complet, ni qu'elle permet de récupérer la vidéo KVS.


### 19.3 Distinction entre les API étudiées

Les analyses précédentes ont identifié plusieurs services et routes qui ne doivent pas être confondus :

1. **API principale Wyze** — `https://api.wyzecam.com`  
   L'authentification et la récupération de la liste des événements ont fonctionné lors des essais précédents.

2. **Ancien service Replay v1** — `https://beta-ams-api.wyzecam.com`  
   Les trois tentatives précédentes ont renvoyé HTTP 500. Aucune nouvelle tentative n'est autorisée sans accord explicite.

3. **Service KVS** — `https://kvs-service.wyzecam.com`  
   La route `/app/v4/replay_url` a été identifiée dans des sources communautaires, notamment `dishcam`. Son utilisation observée dans ces sources concerne une ressource KVS avec `resource_version: 0` et un autre modèle de caméra.

La capture de la Sonnette Grille indique une ressource KVS version 3.

Il n'est donc pas démontré que la route `/app/v4/replay_url`, avec les paramètres observés dans `dishcam`, soit compatible avec la GW_BE1 et sa ressource KVS v3.

La présence de la route dans un projet communautaire ne constitue pas une preuve de compatibilité avec notre événement.


#### 19.3.1 Contrat de l'ancien Replay v1 dans wyze-node 2.12.2

L'analyse de `src/index.js` de `wyze-node` 2.12.2 (commit `d556f1b`) a permis d'identifier le fonctionnement exact de `getEventVideoURL(options)`.

La méthode effectue un POST vers :

`https://beta-ams-api.wyzecam.com/api/v1/kinesis/replay_url/get`

Les données construites comprennent :

- `device_mac` ;
- `begin_time` ;
- `end_time` ;
- `expires` (valeur par défaut : 4000) ;
- `max_manifest_fragment` (valeur par défaut : 1000) ;
- `device_model` ;
- `sc` et `sv`, propres à cette API Replay v1.

Le corps commun construit par `getRequestBodyData()` ajoute notamment :

- `access_token` ;
- `phone_id` ;
- `app_ver` ;
- `sc` et `sv` ;
- `ts`.

Les paramètres spécifiques fournis à la méthode remplacent les valeurs générales correspondantes.

**Comportement important :** si la réponse est reconnue comme une erreur de jeton, `getEventVideoURL()` appelle automatiquement `getRefreshToken()` puis relance la méthode. L'utilisation de cette méthode avec une session réelle peut donc déclencher un renouvellement de jeton.

Cette route ne transmet pas les champs `resource_type`, `resource_version` ou `event_id`. Elle ne sélectionne donc pas explicitement la ressource KVS v3 identifiée dans notre capture.

Les trois essais antérieurs de Replay v1 ont renvoyé HTTP 500.

**Décision :**

- ne pas réessayer cette route sans autorisation explicite ;
- ne pas exécuter `getEventVideoURL()` avec les jetons réels ;
- ne pas assimiler ce mécanisme Replay v1 à la récupération KVS v3.

Cette analyse décrit le contrat du code communautaire étudié. Elle ne constitue pas une documentation officielle du protocole Wyze.

#### Précisions sur l'implémentation de `getEventVideoURL()` dans `wyze-node` 2.12.2

L'inspection de `src/index.js`, au commit `d556f1b141af527d79c2916eba199e6209c52cf2`, confirme les détails suivants :

- La fonction `getEventVideoURL(options)` effectue un `POST` vers `https://beta-ams-api.wyzecam.com/api/v1/kinesis/replay_url/get`.
- Le corps contient notamment `device_mac`, `device_model`, `begin_time`, `end_time`, `expires` (4000 par défaut) et `max_manifest_fragment` (1000).
- La construction du corps reprend le mécanisme commun `getRequestBodyData()`, puis remplace les champs `sc` et `sv` par les valeurs propres à Replay v1.
- Le jeton d'accès est transmis dans le corps de la requête, et non dans un en-tête `Authorization` dans cette implémentation.
- En cas de réponse reconnue comme une erreur de jeton, la bibliothèque renouvelle le jeton puis recommence l'appel.
- La fonction renvoie directement `result.data`. Elle ne vérifie pas que cette réponse contient un manifeste DASH, ne télécharge aucun fragment vidéo et ne construit aucun fichier MP4.

**Portée de cette observation :** cette implémentation documente une voie Replay v1 distincte des appels Replay v4 décrits dans `dishcam` et par Casey Ellis. Elle ne fournit donc pas le schéma de requête nécessaire pour appeler le Replay v4 de GW_BE1, et ne démontre pas la compatibilité de Replay v1 avec les ressources KVS v3 observées dans notre capture.

Source : [`noelportugal/wyze-node/src/index.js`, commit `d556f1b`](https://github.com/noelportugal/wyze-node/blob/d556f1b141af527d79c2916eba199e6209c52cf2).

#### 19.3.2 Pistes communautaires récentes sur `/app/v4/replay_url`

Deux implémentations communautaires apportent des informations complémentaires, mais ne permettent pas encore d'établir un contrat unique pour cette route.

**Source 1 — `eliwjones/dishcam`**

Au commit `75b41d5f3df285024da5be775442799beb43db0a`, le fichier `util/wyze.py` implémente :

- GET vers `https://kvs-service.wyzecam.com/app/v4/replay_url` ;
- paramètres `device_id`, `product_model`, `start_time`, `end_time` ;
- `resource_type: kvs` ;
- `resource_version: 0` ;
- `is_live: false` ;
- jeton transmis dans l'en-tête `Authorization`.

Le projet utilise une caméra `WYZE_CAKP2JFUS`, et non la GW_BE1. Sa fonction retourne simplement le champ `data` de la réponse JSON, sans vérifier formellement son type ni son contenu.

Cette implémentation ne démontre donc ni la compatibilité avec la GW_BE1, ni la signification de `resource_version: 0` face à la ressource KVS version 3 observée dans notre capture.

Source :
https://github.com/eliwjones/dishcam/blob/75b41d5f3df285024da5be775442799beb43db0a/util/wyze.py

**Source 2 — compte rendu de Casey Ellis, 3 mai 2026**

L'article « Continued Monitoring of the Situation » décrit une chaîne de récupération de clips Wyze utilisant :

- POST vers `/app/v4/device/get-event-list` pour rechercher les événements ;
- POST vers `/app/v4/replay_url` pour obtenir un manifeste DASH signé ;
- utilisation immédiate de FFmpeg pour assembler les segments avant expiration des jetons de session AWS Kinesis Video Streams.

L'auteur indique que ces jetons de session expirent après environ 5 à 15 minutes et que Cam Plus est nécessaire dans son environnement.

Il précise que les routes ont été identifiées par observation des échanges réseau de Wyze Web View et qu'elles ne sont pas documentées officiellement.

L'article ne fournit toutefois ni le corps exact de la requête `replay_url`, ni son schéma de réponse, ni le modèle précis de caméra utilisé pour cette démonstration.

Source :
https://cje.io/2026/05/04/continued-monitoring-of-the-situation/

**Source 3 — `mrlt8/docker-wyze-bridge`**

Le fichier `app/wyzecam/api.py` documente une autre API v4, utilisée pour les opérations sur les appareils :

- hôte `app-core.cloud.wyze.com` ;
- POST vers `/app/v4/device/get_event_list` ;
- corps JSON trié ;
- signature transmise dans les en-têtes.

Cette API de liste des événements ne doit pas être confondue avec le service KVS et sa route `/app/v4/replay_url`. Son mécanisme de signature ne peut pas être transposé à cette dernière sans preuve.

Source :
https://github.com/mrlt8/docker-wyze-bridge/blob/main/app/wyzecam/api.py

**Comparaison et limites**

Les sources présentent plusieurs divergences :

- GET dans `dishcam`, POST dans le compte rendu de Casey Ellis ;
- `resource_version: 0` dans `dishcam`, alors que notre événement déclare une ressource KVS version 3 ;
- authentification par en-tête `Authorization` dans `dishcam`, alors que d'autres API v4 Wyze utilisent des requêtes signées ;
- chemins de liste d'événements différents selon les implémentations.

Ces différences ne démontrent pas nécessairement une incompatibilité : elles peuvent correspondre à des variantes de service ou de version. Elles interdisent cependant de considérer l'une de ces implémentations comme un contrat universel.

**Conclusion provisoire :**

La récupération d'un manifeste DASH par `/app/v4/replay_url` est rapportée comme fonctionnelle dans au moins un environnement communautaire.

La compatibilité avec la GW_BE1, la ressource KVS version 3 de notre événement et les paramètres exacts nécessaires restent à établir.

Aucun nouvel appel réseau Wyze n'a été effectué dans le cadre de cette analyse documentaire.

#### 19.3.2.1 — Analyse détaillée de `dishcam` : portée réelle de Replay v4

L'examen du code source et de l'historique du dépôt `eliwjones/dishcam` permet de préciser ce que cette implémentation démontre réellement.

**Appel Replay v4**

Dans `util/wyze.py`, la fonction `dash_mpd()` construit une requête :

- méthode : `GET` ;
- endpoint : `https://kvs-service.wyzecam.com/app/v4/replay_url` ;
- en-tête : `Authorization` contenant directement le jeton d'accès ;
- paramètres : `device_id`, `product_model`, `start_time`, `end_time`, `resource_type=kvs`, `resource_version=0` et `is_live=false`.

La fonction décode la réponse JSON et retourne directement `resp_json["data"]`. Elle ne vérifie pas le type ni la structure de cette valeur.

Le nom `dash_mpd()` et l'annotation `-> str` ne constituent donc pas une preuve que la réponse contient effectivement un manifeste MPD.

**Authentification et récupération des événements**

Le même fichier utilise :
- `POST /api/user/login` sur `auth-prod.api.wyze.com`, avec les en-têtes `KeyId` et `ApiKey`, pour obtenir les jetons ;
- `POST /app/v2/device/get_event_list` sur `api.wyzecam.com` pour récupérer les événements.

Il s'agit d'un parcours API développeur particulier. Il ne démontre pas que ces mêmes jetons sont acceptés dans tous les contextes Replay KVS.

**Traitement dans le programme principal**

Dans `dishcam.py`, le programme :
- télécharge une image JPG issue de `file_list` pour l'analyse par Gemini ;
- appelle `dash_mpd()` lorsqu'une transition d'événement est détectée ;
- affiche la valeur retournée sous le libellé `MPD` ;
- conserve les horodatages de la transition dans son état local.

Il ne télécharge toutefois pas le manifeste retourné, ne traite pas les segments vidéo et ne reconstitue pas de fichier MP4.

**Évolution historique**

Le commit `615ccf8bc3c8831df046be986f0267b8c772482a`, daté du 13 juin 2025, remplace dans `util/wyze.py` :
- `video_file_ids()` et `save_mp4()` ;
- par `kvs_times()` et `dash_mpd()`.

Le changement introduit donc l'appel Replay v4 et l'extraction des horodatages KVS, mais ne fournit pas une chaîne complète de récupération et de reconstruction vidéo.

Sources :
- [Code `util/wyze.py`, commit 75b41d5](https://github.com/eliwjones/dishcam/blob/75b41d5f3df285024da5be775442799beb43db0a/util/wyze.py)
- [Code `dishcam.py`, commit 75b41d5](https://github.com/eliwjones/dishcam/blob/75b41d5f3df285024da5be775442799beb43db0a/dishcam.py)
- [Diff du commit 615ccf8](https://github.com/eliwjones/dishcam/commit/615ccf8bc3c8831df046be986f0267b8c772482a)

**Conclusion pour notre audit**

`dishcam` confirme l'existence d'un appel public à Replay v4, avec une authentification par jeton et des paramètres KVS. Mais son exemple utilise `resource_version=0`, alors que notre capture GW_BE1 expose une ressource KVS v3.

Il ne démontre ni la compatibilité de Replay v4 avec cette ressource v3, ni le format réel de la réponse, ni la récupération du clip vidéo.

Le point bloquant reste donc inchangé : obtenir une preuve documentaire ou expérimentale du traitement d'une ressource KVS v3 pour la GW_BE1.

#### 19.3.2.2 — Comparaison avec le parcours Replay v4 décrit par Casey Ellis

L'article de Casey Ellis, publié le 3 mai 2026, décrit une seconde implémentation de récupération des clips Wyze, sensiblement différente de celle de `dishcam`.

Source : [Continued Monitoring of the Situation — Casey Ellis, 3 mai 2026](https://cje.io/2026/05/04/continued-monitoring-of-the-situation/).

**Parcours rapporté par l'auteur**

1. Authentification par `POST` vers `auth.wyze.com/oauth/token`, avec adresse e-mail, mot de passe MD5 et code TOTP éventuel lorsque la double authentification est activée.
2. Recherche des événements par `POST /app/v4/device/get-event-list`.
3. Pour chaque événement, appel par `POST /app/v4/replay_url` afin d'obtenir un manifeste DASH signé.
4. Transmission immédiate du manifeste à FFmpeg pour récupérer les segments et assembler un fichier MP4 avant expiration de la session.
5. Copie du fichier obtenu vers le NAS avec `scp`.

L'auteur indique que les sessions AWS Kinesis Video Streams utilisées pour la lecture expirent au bout de 5 à 15 minutes. Il rapporte également que Cam Plus était nécessaire dans son environnement : les comptes gratuits recevaient un tableau vide en réponse à `replay_url`.

Ces indications sont des observations publiées par l'auteur, et non des garanties générales concernant tous les modèles ou comptes Wyze.

**Différences avec `dishcam`**

| Élément | `dishcam` | Casey Ellis |
|---|---|---|
| Authentification | `POST /api/user/login` | `POST /oauth/token` |
| Identifiants | `KeyId`, `ApiKey` et mot de passe | E-mail, mot de passe MD5, TOTP éventuel |
| Recherche d'événements | `POST /app/v2/device/get_event_list` | `POST /app/v4/device/get-event-list` |
| Replay | `GET /app/v4/replay_url` | `POST /app/v4/replay_url` |
| Ressource | `resource_type=kvs`, `resource_version=0` | Paramètres exacts non publiés |
| Résultat décrit | Retour direct de `data` | Manifeste DASH signé |
| Traitement vidéo | Pas de téléchargement du clip dans le code étudié | FFmpeg récupère les segments et produit un MP4 |

**Limites documentaires**

L'article de Casey Ellis ne fournit pas :
- le corps JSON exact de la requête Replay ;
- les en-têtes HTTP complets ;
- l'hôte complet utilisé pour les deux routes v4 ;
- un exemple brut de réponse Replay ;
- le contenu du manifeste DASH ;
- les paramètres exacts transmis à FFmpeg.

Il n'est donc pas possible de déterminer si les deux implémentations utilisent le même backend, si le `POST` est obligatoire ou si le `GET` de `dishcam` correspond à une autre variante du service.

La valeur `resource_version` utilisée par Casey n'est pas indiquée. Sa compatibilité avec la ressource KVS v3 observée sur notre GW_BE1 reste inconnue.

**Conséquence pour notre audit**

La différence `GET` / `POST` sur `/app/v4/replay_url` devient une question technique prioritaire. Il faut également distinguer :
- le jeton d'authentification Wyze utilisé pour demander la lecture ;
- les éventuels jetons de session Kinesis Video Streams utilisés ensuite pour accéder au manifeste et aux segments.

L'article suggère que ces deux niveaux d'accès existent dans le parcours décrit, mais ne fournit pas assez de détails pour en reconstruire les échanges.

**Conclusion :** Casey Ellis rapporte une chaîne complète allant de l'authentification à la production d'un MP4. Contrairement à `dishcam`, son implémentation ne s'arrête pas à la valeur retournée par Replay v4. Toutefois, aucun élément ne démontre encore que cette méthode fonctionne avec notre GW_BE1 et sa ressource KVS v3.

#### 19.3.2.3 — Vérification de l'état actuel et de l'historique de dishcam

Une nouvelle inspection de la branche `main` du dépôt `eliwjones/dishcam` confirme que l'implémentation Replay v4 examinée précédemment est toujours celle utilisée.

Dans `util/wyze.py` :
- `dash_mpd()` construit une requête `GET` vers `https://kvs-service.wyzecam.com/app/v4/replay_url`.
- Les paramètres transmis comprennent `device_id`, `product_model`, `start_time`, `end_time`, `resource_type=kvs`, `resource_version=0` et `is_live=false`.
- Le jeton d'accès est transmis dans l'en-tête `Authorization`.
- La fonction décode la réponse JSON et renvoie directement `resp_json["data"]`.

Dans `dishcam.py`, le résultat est affiché sous l'étiquette `MPD`, puis les horaires de la séquence sont enregistrés dans l'état du programme. Aucun traitement ultérieur du résultat n'est effectué : pas de lecture du manifeste, pas de téléchargement de fragments DASH et pas de reconstruction MP4.

L'historique du fichier `util/wyze.py` montre :
- le 13 juin 2025, commit `615ccf8` : introduction de la fonction `dash_mpd()` et transition vers Replay v4 ;
- le 14 juin 2025, commit `80cf364` : suppression de la dépendance `requests`, sans changement documenté du mécanisme Replay.

**Limite de compatibilité avec notre capture :** la ressource KVS observée pour GW_BE1 est de version 3, tandis que `dishcam` transmet explicitement `resource_version=0`. Aucun résultat de test ni exemple de réponse dans ce dépôt ne démontre que cette requête permet de récupérer une ressource KVS v3.

**Conclusion :** `dishcam` constitue une preuve documentaire de l'utilisation d'une route Replay v4 et de la construction d'une requête KVS, mais pas une preuve de récupération effective d'un clip vidéo. Son paramètre `resource_version=0` ne doit pas être transposé à notre événement GW_BE1 sans preuve de compatibilité.

Sources :
- https://github.com/eliwjones/dishcam/blob/main/util/wyze.py
- https://github.com/eliwjones/dishcam/blob/main/dishcam.py
- https://github.com/eliwjones/dishcam/commit/615ccf8bc3c8831df046be986f0267b8c772482a
- https://github.com/eliwjones/dishcam/commit/80cf364e16c11034476618f7b1ac21ac87ea8ab4

  #### 19.3.2.4 — Architecture KVS documentée par AWS et distinction avec la récupération des événements

Un document d'architecture AWS consacré à Wyze décrit le fonctionnement général de la vidéo événementielle Kinesis Video Streams :

1. La caméra obtient ses certificats KVS auprès du Device Gateway.
2. Elle se connecte à KVS et y envoie son flux.
3. L'application demande à l'App Gateway une URL DASH à partir du jeton utilisateur.
4. L'App Gateway génère l'URL de lecture KVS.
5. L'application télécharge l'audio et la vidéo depuis KVS.

Cette architecture confirme que la génération de l'URL de lecture et le téléchargement du média sont deux opérations distinctes. Elle ne documente cependant ni les routes HTTP v4, ni le format exact des requêtes, ni le paramètre `resource_version`.

Une vérification complémentaire de `mrlt8/docker-wyze-bridge` montre que son mécanisme d'événements v4 utilise `post_device(..., "get_event_list", ..., api_version=4)`. Les événements sont ensuite exploités à partir de `event_list` et de `file_list`, notamment pour récupérer les miniatures et signaler les mouvements.

Cette implémentation ne constitue pas une preuve d'utilisation de `/app/v4/replay_url` : le code examiné ne met pas en œuvre la récupération des clips événementiels par cette route.

**Conséquence pour notre investigation :** il faut conserver trois opérations distinctes :
- récupération de la liste des événements ;
- récupération des miniatures associées ;
- génération de l'URL Replay puis téléchargement des médias KVS.

La réussite de la première ou de la deuxième opération ne démontre pas la faisabilité de la troisième.

**Sources :**
- https://d1.awsstatic.com/whitepapers/lot-smart-home-solution.pdf
- https://github.com/mrlt8/docker-wyze-bridge/blob/main/app/wyzebridge/wyze_api.py
- https://github.com/mrlt8/docker-wyze-bridge/blob/main/app/wyzebridge/wyze_events.py

### 19.4 Ce que l'analyse d'Optimyze permet désormais d'affirmer

L'analyse statique complémentaire de `content.js` (section 4.3.5) a précisé le fonctionnement de l'extension :

- l'URL du manifeste est capturée dans le trafic de lecture ou récupérée depuis `player.currentSrc()` ;
- les URL des fragments média et d'initialisation sont capturées dans les requêtes effectuées par le lecteur ;
- les modèles de fragments sont conservés séparément du résultat du parseur MPD ;
- le manifeste décrit les pistes et les séquences ;
- les URL de fragments sont construites à partir de modèles déjà observés ;
- les téléchargements utilisent le contexte de credentials du navigateur.

**Conséquence :** Optimyze ne démontre pas qu'un identifiant d'événement et un jeton API suffisent à récupérer un clip depuis SERVOR.

Le navigateur apporte des informations de lecture qui ne figurent pas nécessairement dans la réponse `get_event_list`.

Le moteur MP4 validé sur médias synthétiques ne résout pas cette dépendance : il sait traiter des fragments disponibles, mais ne sait pas obtenir les ressources Wyze.

### 19.5 État des jetons et limites des essais

Les jetons obtenus lors de la session d'authentification du 22 novembre sont conservés localement dans le dossier protégé :

`/tmp/wyze-audit.hiRZRx/secrets/session-tokens.json`

Le jeton d'accès utilisé lors de ces essais a expiré le 24 novembre 2026 à 07:22 UTC.

Le fichier de session ne doit jamais être affiché, copié dans le dépôt ou inclus dans une sortie de diagnostic.

**Aucun renouvellement de jeton n'est autorisé à ce stade.**

Aucun nouvel appel réseau Wyze n'a été effectué pendant les analyses statiques du 25 novembre.

Aucun clip réel n'a été téléchargé.

### 19.6 Verrou technique actuel

Le verrou n'est plus l'identification de l'événement ni la compréhension du fonctionnement général d'Optimyze.

Les éléments suivants sont établis :

- l'événement GW_BE1 du 23 novembre est identifié ;
- sa durée est de 20 secondes ;
- une ressource KVS v3 est associée à l'événement ;
- Optimyze sait exploiter un manifeste DASH et des fragments obtenus pendant la lecture Web ;
- les modèles de fragments utilisés par Optimyze sont capturés dans le trafic du lecteur ;
- le moteur MP4 a été validé sur des médias synthétiques.

En revanche, les points suivants restent non démontrés :

- obtenir une URL de manifeste KVS v3 pour cet événement sans lecteur Web ;
- établir les paramètres exacts nécessaires à une éventuelle route autonome ;
- démontrer la compatibilité de `/app/v4/replay_url` avec la GW_BE1 et `resource_version: 3` ;
- obtenir les fragments d'initialisation et média depuis SERVOR ;
- reconstruire un véritable clip Wyze.

**Le verrou prioritaire est donc l'obtention d'une URL de manifeste KVS v3 exploitable pour l'événement réel, sans dépendre du lecteur Wyze Web View.**

Il ne faut pas reprendre les essais périphériques sur le moteur MP4 ou réexaminer une nouvelle fois les fonctions déjà comprises d'Optimyze tant que ce verrou n'a pas avancé.

### 19.7 Point de reprise et règles applicables

La prochaine étape de recherche devra être consacrée exclusivement à la possibilité d'obtenir la ressource de lecture KVS v3 de l'événement cible sans navigateur.

Règles impératives :

- aucune requête réseau Wyze sans autorisation explicite ;
- aucun renouvellement de jeton sans autorisation explicite ;
- aucun nouvel essai sur l'ancien Replay v1 sans autorisation explicite ;
- aucun appel à `auth-check.js` ;
- aucun téléchargement de clip sans confirmation explicite au moment du téléchargement ;
- aucune installation de l'extension Optimyze ;
- aucune modification des caméras ;
- aucune modification de production sur SERVOR.

La récupération d'une URL ou d'une réponse de lecture devra être examinée progressivement, en masquant systématiquement les jetons, URL signées, identifiants et paramètres sensibles.

Avant tout téléchargement effectif, les informations obtenues devront être présentées et une confirmation explicite demandée.

**Conclusion au 25 novembre 2026 :** l'événement réel et sa ressource KVS v3 sont identifiés. Le fonctionnement interne d'Optimyze est désormais suffisamment compris pour écarter l'hypothèse d'un téléchargeur autonome fondé uniquement sur l'identifiant d'événement. La récupération d'un manifeste KVS v3 sans navigateur reste le verrou technique principal. Aucun clip Wyze réel n'a encore été récupéré et aucune modification de production n'a été effectuée.



### 19.8 Clôture de l'étape — inspection de la capture et analyse de Replay v1

L'inspection complémentaire de la capture locale `event-list-20261123T150802690Z.json` est terminée.

La structure racine de la réponse a été identifiée :

- `code`
- `data`
- `msg`
- `traceId`
- `ts`

Les quatre événements présents dans `data.event_list` ont été examinés. Ils présentent tous le même profil de ressources :

- une ressource S3 version 0, avec `required: true`, `type: 1`, `status: 2`, `is_ai: 0`, un `file_id` et une URL ;
- une ressource KVS version 3, avec `required: true`, `is_playable: true`, `begin_time` et `end_time`, sans `file_id`, URL ni `file_params` ;
- `ScanFrameNumber` vaut 0 dans les quatre événements.

Les durées des ressources KVS v3 sont respectivement de 20, 15, 15 et 12 secondes.

Cette comparaison confirme l'homogénéité du profil observé dans les quatre événements. Elle ne démontre pas que la ressource S3 contient le clip vidéo complet ni qu'elle permet de récupérer la ressource KVS.

L'analyse de `getEventVideoURL(options)` dans `wyze-node` 2.12.2 a également permis de préciser le contrat de l'ancien Replay v1 :

- POST vers `/api/v1/kinesis/replay_url/get` sur `beta-ams-api.wyzecam.com` ;
- paramètres de caméra, de plage temporelle et paramètres Replay v1 ;
- ajout des informations de session par `getRequestBodyData()` ;
- renouvellement automatique du jeton et nouvel essai en cas d'erreur de jeton.

Cette méthode ne transmet pas explicitement `resource_type`, `resource_version` ou `event_id`. Elle ne démontre donc pas la récupération de notre ressource KVS v3.

Les trois essais antérieurs de Replay v1 ont renvoyé HTTP 500. Aucune nouvelle tentative n'a été effectuée.

**Bilan de l'étape :**

- structure de la capture et des quatre événements documentée ;
- distinction S3 v0 / KVS v3 confirmée ;
- contrat de l'ancien Replay v1 précisé ;
- aucun nouvel appel réseau Wyze ;
- aucun renouvellement de jeton ;
- aucun téléchargement de clip.

**Étape terminée.**

La prochaine étape sera l'étude documentaire du contrat de `/app/v4/replay_url`, avec pour objectif de déterminer si une récupération autonome de la ressource KVS v3 de la GW_BE1 est techniquement envisageable.

Cette recherche ne commencera qu'à la reprise explicite du travail et restera soumise aux règles d'autorisation de la section 19.7.

**Vérification locale complémentaire — 25 novembre 2026**

Le fichier de capture `event-list-20261123T150802690Z.json` a été retrouvé sur SERVOR, dans le répertoire temporaire `/tmp/wyze-audit.hiRZRx/captures/`, puis relu avec un traitement local en lecture seule.

La relecture confirme :
- les clés racines `code`, `ts`, `msg`, `data` et `traceId` ;
- quatre événements dans `data.event_list` ;
- les quatre événements associés au modèle `GW_BE1` ;
- la présence, pour chacun, de ressources S3 v0 et KVS v3 distinctes ;
- pour l'événement étudié en §19.1, une ressource KVS v3 marquée `is_playable: true`, avec une fenêtre de 20 secondes.

Cette vérification confirme que la capture locale contient bien les éléments décrits dans les sections précédentes. Elle ne démontre pas que la ressource KVS est encore accessible auprès de Wyze, ni que son clip a été récupéré.

**Précaution :** le fichier se trouve dans `/tmp`, qui est un espace temporaire. Il ne doit pas être considéré comme une archive pérenne.

## 19.9 — Synthèse des investigations complémentaires avec Gemini

### 19.9.1 — Portée et niveau de preuve

Trois investigations complémentaires ont été menées avec Gemini afin de confronter les éléments du dépôt `dishcam`, les projets communautaires Wyze et les informations publiées sur la récupération des événements vidéo.

Cette section conserve les pistes et conclusions utiles de ces investigations. Elle ne constitue pas une validation indépendante des dépôts ou des services Wyze : les éléments rapportés par Gemini doivent être distingués des comportements directement vérifiés dans le code ou observés dans les captures locales.

Les éléments concernant `dishcam` et l'endpoint Replay v4 sont déjà détaillés en §19.3.2. Ils ne sont donc pas reproduits ici.

### 19.9.2 — Première investigation : récupération Replay v4 et vidéo DASH

Les éléments examinés conduisent aux conclusions suivantes :

- Le dépôt `eliwjones/dishcam` fournit un exemple d'appel à `/app/v4/replay_url` et de récupération du champ `data` de la réponse.
- L'historique de ce dépôt montre une évolution depuis une méthode GraphQL de récupération de lecture et de sauvegarde MP4 vers l'utilisation de Replay v4. Cette évolution ne démontre pas, à elle seule, que l'endpoint Replay v4 renvoie directement un fichier vidéo complet.
- Un article de Casey Ellis décrit un autre parcours : récupération d'événements, appel Replay, obtention d'un manifeste DASH signé et utilisation de FFmpeg. Les informations rapportées concernent son environnement et ne prouvent pas que le même parcours fonctionne avec la sonnette GW_BE1.
- La durée de validité des URL signées, parfois rapportée comme étant de l'ordre de 5 à 15 minutes, reste une indication issue de cette documentation, et non une mesure effectuée sur notre appareil.
- L'exigence Cam Plus mentionnée dans cet exemple ne doit pas être généralisée à tous les modèles, comptes ou endpoints Wyze.

**Conclusion :** il existe des pistes documentaires crédibles pour un parcours Replay v4/DASH, mais aucune démonstration disponible ne confirme encore la récupération d'un clip de la GW_BE1 avec la ressource KVS v3 observée dans nos événements.

### 19.9.3 — Deuxième investigation : API développeur, renouvellement et modèles

L'examen des projets communautaires a fait ressortir plusieurs éléments distincts :

- `docker-wyze-bridge` documente des mécanismes liés à l'API Wyze, notamment l'utilisation d'une API Key

## 20. Audit indépendant du moteur MP4 — Phase 5 — 25 novembre 2026

### 20.1 Objet et périmètre

Un audit indépendant a été réalisé sur le candidat du moteur MP4, avec pour objectif d'examiner les corrections A4, A5, A9 et A10, puis de rechercher d'éventuelles régressions ou anomalies supplémentaires.

L'audit porte exclusivement sur le code du moteur et sur des données synthétiques :
- fixture fournie avec le candidat ;
- fragments générés avec FFmpeg ;
- mutations binaires déterministes et aléatoires ;
- comparaisons différentielles entre le candidat et la version originale.

**Aucun fragment Wyze/KVS réel n'a été utilisé.** La compatibilité du moteur avec les fragments de la Sonnette Grille GW_BE1 n'est donc toujours pas démontrée.

L'audit n'a entraîné :
- aucune modification des fichiers fournis ;
- aucune suppression de test ;
- aucune modification de l'environnement de production ;
- aucune recommandation de déploiement.

### 20.2 Environnement et intégrité des livrables

Environnement utilisé pour l'audit indépendant :
- Node.js : 22.23.5 ;
- FFmpeg / FFprobe : 6.1.1.

Versions annoncées pour le candidat :
- Node.js : 22.16.0 ;
- FFmpeg : 7.1.5.

Les versions d'environnement ne sont donc pas strictement identiques à celles annoncées pour le candidat. Cette différence doit être conservée comme réserve de reproductibilité.

Le rapport indique que le contrôle d'intégrité des fichiers fournis avec `sha256sum -c SHA256SUMS.txt` n'a relevé aucune ligne en échec.

Livrables de l'audit :
- `RAPPORT-AUDIT-INDEPENDANT.md`
- `mp4-engine-phase5-independent-audit.zip`

SHA-256 de l'archive ZIP reçue :

`8597a4021077008f7a2c2a7a51e2022d40203699c023bdb9236012a644d9f0a0`

Le rapport détaillé et l'archive constituent les pièces justificatives de cette synthèse. Ils doivent être conservés avec les éléments de laboratoire correspondants.

### 20.3 Résultat des quatre corrections examinées

| Correction | Résultat de l'audit indépendant | Réserves |
|---|---|---|
| A4 — Bornes ISO BMFF | Corrigée dans les cas testés | Tailles minimales de certaines boîtes encore trop permissives |
| A5 — Plages d'échantillons | Corrigée avec les options par défaut | Anomalies F1 à F4 |
| A9 — Budget mémoire des `trun` | Correction efficace contre l'amplification mémoire testée | Plafond par défaut de 16 384 échantillons |
| A10 — Débordement de pile du constructeur | Corrigée jusqu'à 2 000 000 d'échantillons dans les essais | Consommation mémoire élevée et oracle de test initial insuffisant |

**A4 — Bornes ISO BMFF**

L'audit différentiel ne relève plus de lecture hors boîte sur les cibles examinées : `mvhd`, `tkhd`, `mdhd`, `hdlr`, `stsd`, entrées d'échantillons et `trex`.

L'original présentait des lectures hors boîte sur `mvhd`, `tkhd` et `mdhd`.

Réserve résiduelle : certaines boîtes sont acceptées avec une longueur minimale inférieure à celle exigée par leur structure complète. Cette permissivité peut conduire à accepter des métadonnées partielles, sans lecture hors boîte.

**A5 — Plages d'échantillons**

Avec les options par défaut, les plages d'échantillons sont contrôlées par rapport aux zones de données `mdat`.

Sur 4 000 mutations de `moof` :
- candidat : aucune plage hors `mdat` acceptée ;
- original : 187 plages hors `mdat` acceptées.

La désactivation de `validateDataRanges` supprime cependant également les contrôles élémentaires de bornes du buffer. Ce comportement est détaillé en F4.

**A9 — Budget mémoire des métadonnées**

Une entrée d'environ 116 octets déclarant 1 000 000 d'échantillons est rejetée rapidement par le candidat avec un tas limité à 48 Mo.

L'original échoue par épuisement mémoire dans le même scénario.

Le plafond par défaut du candidat est de 16 384 échantillons par `moof`. Un fragment de 20 000 échantillons accepté par l'original est donc rejeté par défaut par le candidat.

**A10 — Débordement de pile**

Le candidat a accepté jusqu'à 2 000 000 d'échantillons dans les scénarios testés, avec une consommation mémoire mesurée d'environ 926 Mo RSS.

L'original déborde dès 125 000 échantillons dans le scénario correspondant.

Le contrôle FFprobe a retrouvé le nombre attendu de paquets et les durées attendues dans les cas examinés. Le test de sécurité initial du candidat reste toutefois insuffisant, car il ne vérifie pas directement la cohérence des tables et le nombre de paquets reconstruits.

### 20.4 Anomalies nouvelles relevées

L'audit indépendant a identifié quatre anomalies de gravité moyenne, principalement liées au parseur de fragments.

| Référence | Gravité | Description |
|---|---|---|
| F1 | Moyenne | `parseMoof` réanalyse toutes les boîtes du buffer à chaque appel |
| F2 | Moyenne | La limite `maxBoxes` du scan global peut affecter un appel local à `parseMoof` |
| F3 | Moyenne | Une queue tronquée après un `moof` valide provoque désormais le rejet de l'ensemble |
| F4 | Moyenne, optionnelle | `validateDataRanges:false` désactive aussi les contrôles de bornes du buffer |

**F1 — Coût par appel**

`parseMoof` réanalyse les boîtes top-level du buffer à chaque appel.

Dans le scénario de 5 000 fragments :
- candidat : environ 5,23 secondes ;
- original : environ 0,04 seconde.

Cette différence constitue un risque de performance lorsque le nombre de fragments augmente.

**F2 — Couplage à `maxBoxes`**

Un buffer contenant 60 000 fragments, soit 120 000 boîtes, peut être analysé lors d'un scan global avec une limite relevée, puis être rejeté par un appel à `parseMoof` utilisant la limite par défaut de 100 000.

Un fragment valide peut donc être affecté par le nombre d'autres boîtes présentes dans le buffer.

**F3 — Queue tronquée**

Un `moof` et son `mdat` complets, suivis d'un en-tête de boîte tronqué, sont acceptés par l'original mais rejetés par le candidat.

Le rejet est explicite et ne correspond pas à une corruption silencieuse. Il constitue néanmoins un changement de comportement non annoncé dans le CHANGELOG.

Son impact sur des captures réellement interrompues ou tronquées reste une hypothèse : aucun fragment Wyze n'a été testé.

**F4 — Désactivation des contrôles de plages**

Avec `validateDataRanges:false`, les cas suivants sont acceptés :
- offset situé dans le `moof` ;
- offset au-delà du buffer ;
- offset négatif.

Les données extraites peuvent alors être vides ou tronquées sans erreur.

Ce comportement est associé à une option de désactivation explicite et n'est pas une régression par rapport à l'original. L'audit recommande néanmoins de conserver au minimum les contrôles de bornes du buffer, même lorsque la validation stricte des plages dans `mdat` est désactivée.

### 20.5 Autres observations et réserves

L'audit relève également :

- **F5 — Faible à moyenne :** plafond par défaut de 16 384 échantillons par `moof`, pouvant rejeter certains fragments légitimes plus volumineux.
- **F6 — Faible :** message d'erreur indiquant le budget restant plutôt que la limite totale.
- **F7 — Faible :** absence de budget spécifique pour les très nombreux `traf` et `trun` vides ; aucun risque concret n'a été mesuré.
- **F8 — Faible :** consommation mémoire importante du constructeur, environ 926 Mo RSS à 2 millions d'échantillons.
- **F9 — Faible :** oracle du test de sécurité A10 initial trop faible pour vérifier complètement la reconstruction.
- **R-A4-1 — Faible :** longueurs minimales acceptées trop permissives pour plusieurs boîtes ISO BMFF.
- **R-A4-2 — Faible, préexistant :** acceptation d'une boîte de taille zéro au milieu d'un conteneur, alors que cette forme devrait être réservée à la dernière boîte.

Les corrections A1, A2, A3, A6, A7, A8 et A11 sont restées inchangées dans les comparaisons effectuées. Elles ne doivent pas être considérées comme corrigées par cet audit.

### 20.6 Résultats de non-régression

Selon le rapport d'audit indépendant :

| Contrôle | Résultat |
|---|---:|
| Tests du candidat | 31/31 réussis |
| Tests de l'original | 18/18 réussis |
| Entrées aléatoires du constructeur | 379 sorties identiques sur 400 |
| Rejets du constructeur | 21 avec les mêmes messages |
| Mutations du parseur d'initialisation | 4 000, aucune divergence |
| Fragments synthétiques FFmpeg | 11 cas comparés |
| Reconstruction des fragments FFmpeg | Octet-identique à l'original |
| Comparaison des trames décodées | `framemd5` identiques |

Les cas FFmpeg comprennent notamment des configurations audio/vidéo, B-frames, HEVC, Opus, PCM et HLS fMP4.

Ces résultats sont ceux rapportés par l'audit indépendant. Ils ne constituent pas une reproduction sur des médias Wyze.

### 20.7 Limites et décisions encore en attente

Les essais n'ont pas couvert :
- des fragments KVS réellement fournis par Wyze ;
- la compatibilité avec l'événement GW_BE1 du 23 novembre ;
- les entrées d'échantillons multiples ;
- les fragments non ordonnés ou dupliqués ;
- les cas SDI ;
- les flux chiffrés ou auxiliaires ;
- la synchronisation audio/vidéo sur de longues durées.

Trois décisions de conception issues de l'audit précédent restent également sans réponse :

1. Politique à adopter pour les trous dans les plages de données.
2. Gestion des offsets de piste : prise en charge de `elst` ou normalisation.
3. Politique de prise en charge des entrées d'échantillons multiples.

Ces décisions ne sont pas considérées comme résolues par le présent audit.

### 20.8 Conclusion et statut

**Résultat : audit indépendant Phase 5 terminé sur données synthétiques.**

Les corrections A4, A5, A9 et A10 résistent aux scénarios examinés. Les résultats de non-régression sont favorables dans le périmètre couvert.

Les anomalies F1 à F4 doivent néanmoins rester inscrites au suivi technique du candidat. Les autres réserves F5 à F9 et R-A4-1/R-A4-2 doivent également être conservées.

Cet audit ne démontre pas :
- la compatibilité du moteur avec les fragments KVS v3 de la GW_BE1 ;
- la récupération autonome d'un manifeste DASH Wyze ;
- la reconstruction correcte d'un clip réel de la sonnette ;
- l'aptitude du candidat à être déployé en production.

**Décision :** conserver le candidat et le rapport dans le laboratoire. Ne pas considérer les résultats comme une validation de production et ne procéder à aucun déploiement sur SERVOR sur la seule base de cet audit.

## 21. Analyse statique de Replay v4 — propagation de `resource_version` et contre-analyse indépendante — 26 novembre 2026

### 21.1 Objet et périmètre

Cette étape vise à déterminer si la valeur `resource_version` associée à une ressource KVS v3 de l'événement GW_BE1 du 23 novembre 2026 est propagée par l'APK Wyze jusqu'à la construction de la requête `/app/v4/replay_url`.

L'analyse porte sur les DEX de l'APK Wyze 3.26.0.1046 et sur les extraits statiques constitués localement. Elle a fait l'objet d'une contre-analyse indépendante par Claude.

Aucun appel réseau Wyze n'a été effectué pendant cette étape. Aucun jeton n'a été renouvelé et aucun clip n'a été téléchargé.

### 21.2 Intégrité du dossier transmis à la contre-analyse

Le dossier `evidence-replay-v4` a été archivé et transmis à Claude.

Contrôles effectués avant transmission :
- 8 empreintes SHA-256 de pièces contrôlées : toutes conformes ;
- archive ZIP : 9 fichiers, test d'intégrité `unzip -t` réussi ;
- permissions restrictives sur les fichiers et l'archive.

SHA-256 de l'archive `Wyze-Replay-v4-contre-analyse.zip` :

`0cff634cd63605005b34e9ce85e7b8314cbf32dee5609fae4ab21fba461c3d7d`

Le dossier comprenait notamment les cinq extraits DEX, le JSON d'événement filtré, le README et le prompt de contre-analyse.

### 21.3 Résultats statiques concordants

Les éléments suivants sont corroborés par les extraits examinés et la contre-analyse :

1. Le descripteur `Lepu$a` associe la propriété JSON `resource_version` à l'index de sérialisation 1. Cet index découle de l'ordre d'enregistrement des éléments du descripteur. Le second argument de `Lo3n.l(String,Z)` est un booléen d'optionnalité et non l'index.
2. Le désérialiseur lit un `long` à l'index 1, puis transmet cette valeur au constructeur de `Lepu`.
3. Le constructeur stocke cette valeur dans le champ `Lepu.b:J`.
4. Le getter `Lepu.g()J` renvoie ce champ. Le serializer réencode également ce champ à l'index 1.
5. Dans `EventGroupViewModel$fetchVideoUrl$2`, le getter est appelé, puis la valeur subit une conversion `long-to-int` avant d'être transmise comme dernier argument de `Lkwc.f(...)`.
6. La coroutine `EventGroupRepositoryRemoteImplementation$getKvsReplayUrl$1` stocke un entier dans `$resourceVersion:I`, puis le relit dans `invokeSuspend`.
7. Cette coroutine associe la clé littérale `resource_version` à une valeur entière boxée, puis appelle `Lyvt.d(HttpRequestBuilder, String, Object)` avec cette clé et cette valeur.
8. Le code construit ensuite un `HttpStatement` à partir du builder et du client HTTP.

Pour la valeur observée `3`, la conversion du type `long` vers `int` ne provoque pas de perte numérique.

Ces éléments établissent une chaîne mécanique de propagation de la valeur dans le code étudié, jusqu'à son passage à une méthode auxiliaire appelée lors de la construction du builder HTTP.

### 21.4 Réserves apportées par la contre-analyse

La contre-analyse conclut à une confirmation partielle. Les points suivants ne sont pas encore démontrés :

- **Sélection KVS :** l'extrait fourni ne montre pas la sélection explicite de `resource_type == "kvs"` dans le ViewModel. La transmission d'une valeur de ressource est visible, mais son rattachement à la sélection KVS doit encore être établi.
- **Raccord entre méthodes :** le corps de `Lkwc.f(...)` n'a pas été examiné. La concordance de signature ne suffit pas à démontrer que cette méthode déclenche précisément la coroutine `getKvsReplayUrl`.
- **Sémantique de `Lyvt.d(...)` :** son corps n'est pas fourni. Il n'est donc pas encore possible d'affirmer que cet appel ajoute un paramètre de requête HTTP, même si la clé et la valeur lui sont transmises.
- **Exécution HTTP :** la construction d'un `HttpStatement` ne prouve ni son exécution, ni l'envoi de la requête, ni la réception d'une réponse.
- **Lien avec la capture :** le type `Lepu` est associé à un DTO `VideoSearchRepositoryResponseEventsItemEventResourcesItem`. Le lien complet entre ce DTO, la réponse de l'endpoint d'événements et la capture locale doit encore être établi par l'examen du DTO parent et de la chaîne de désérialisation.
- **Lecture du clip :** aucune preuve ne démontre encore l'extraction d'une URL exploitable depuis la réponse Replay v4, ni sa transmission effective au lecteur vidéo.

Le rôle exact de certaines méthodes obfusquées ne doit pas être déduit de leur seul nom ou de leur signature.

### 21.5 Portée de la preuve concernant l'événement GW_BE1

Le JSON `06-event-GW_BE1-filtered.json` transmis à Claude est une pièce volontairement filtrée. Son contenu permet de vérifier la présence d'une ressource KVS v3, `required: true`, `is_playable: true`, sur une fenêtre de 20 secondes. Il ne permet pas, à lui seul, de conclure à l'absence de `file_id`, d'URL ou de `file_params` dans la capture d'origine.

Cette absence a toutefois été documentée séparément en §19.8 à partir de l'inspection locale de la capture brute : les quatre événements examinés présentaient une ressource KVS v3 sans ces champs, distincte de leur ressource S3 v0.

Il faut conserver cette distinction entre la preuve contenue dans l'archive transmise et les observations consignées antérieurement à partir de la capture brute.

### 21.6 Confidentialité et intégrité

Selon la contre-analyse, les pièces transmises ne contenaient aucun jeton, identifiant sensible ou URL signée. Le timestamp exact de l'événement constitue une information temporelle précise, mais aucun secret d'authentification n'a été relevé.

La contre-analyse n'a entraîné aucun nouvel appel réseau Wyze.

### 21.7 Prochaines vérifications statiques

Les investigations doivent être poursuivies dans l'ordre suivant :

1. Retrouver dans `fetchVideoUrl$2` le parcours de sélection KVS et le relier au passage de `resource_version`.
2. Examiner le corps complet de `Lkwc.f(...)` et identifier la méthode repository effectivement appelée.
3. Examiner la suite de `invokeSuspend` après l'offset `216702`, en vérifiant les limites exactes de la méthode et de l'unité DEX avant toute extraction.
4. Examiner le corps de `Lyvt.d(...)` et les méthodes associées à la construction de la requête (`Lang$a.b()` et `HttpRequestBuilder.m`, sous réserve de confirmation de leurs références exactes).
5. Examiner le DTO parent `VideoSearchRepositoryResponseEventsItem` et la chaîne qui rattache ce modèle à la réponse d'événements.
6. Examiner le DTO de réponse Replay et `fetchVideoUrl$2$url$1` pour déterminer comment une éventuelle URL de lecture est extraite et transmise au lecteur.

Ces recherches restent strictement statiques et locales.

**Note de mise à jour — 2 décembre 2026**

La liste ci-dessous est conservée comme état historique des vérifications envisagées au 26 novembre 2026. Plusieurs de ces investigations ont depuis été poursuivies et leurs résultats sont consignés dans les sections 22 et 23, notamment la sélection KVS, la propagation de `resource_version`, la construction de la requête Ktor, le DTO Replay, le parcours `requestDownloadUrlV2` et le préchargement Media3.

Pour connaître les prochaines actions actuelles, se reporter à la section 23.8.

### 21.8 Conclusion et statut au 26 novembre 2026

**Résultat : propagation mécanique de `resource_version` partiellement établie jusqu'à la construction du builder HTTP.**

La valeur observée dans le modèle de ressource est lue, stockée, récupérée par getter, convertie en entier et transmise à la coroutine Replay v4, qui l'associe à la clé `resource_version` avant de construire un `HttpStatement`.

En revanche, la sélection explicite de la ressource KVS, le raccord entre le ViewModel et la coroutine, la sémantique de la méthode auxiliaire d'ajout au builder et l'exécution effective de la requête restent à établir.

Cette analyse ne démontre ni l'acceptation de `resource_version: 3` par le serveur Wyze, ni l'obtention d'une URL de lecture, ni la récupération d'un clip réel.

**Statut :** analyse statique Replay v4 partiellement confirmée par contre-analyse indépendante ; vérifications DEX complémentaires nécessaires ; aucun appel réseau Wyze et aucun téléchargement de clip effectués.

La priorité du projet Wyze reste l'obtention d'une ressource de lecture KVS v3 exploitable pour l'événement réel, sans dépendance au lecteur Web Wyze. Les investigations complémentaires sur le moteur MP4 ne doivent pas détourner le travail de ce verrou technique tant qu'aucun fragment réel n'est disponible.

### 21.9 — Confirmation de l’ajout de `resource_version` au constructeur de paramètres URL

**Date : 27 novembre 2026**

Une analyse complémentaire de `base/classes29.dex` a permis de résoudre une réserve de la contre-analyse indépendante concernant la méthode `Lyvt.d(HttpRequestBuilder, String, Object)`.

#### 1. Identification des interfaces et de l’implémentation

- `Lmbr` est une interface publique abstraite qui déclare notamment `e(String, String)`.
- `Lcsm` est une interface qui étend `Lmbr` et expose `build(): io.ktor.http.f`.
- `Ldsm` est une classe publique finale qui implémente `Lcsm`.
- `Ldsm` hérite de `io.ktor.util.StringValuesBuilderImpl`.

#### 2. Vérification de la construction

La méthode `Lyvt.d` récupère l’objet `Lcsm` depuis le constructeur d’URL, convertit la valeur en chaîne, puis appelle `Lmbr.e(String, String)` avec la clé et la valeur.

Le corps de `StringValuesBuilderImpl.e(String, String)` a été retrouvé à l’offset DEX `28e094` dans `base/classes29.dex`.

Il effectue les opérations suivantes :

- vérification des deux arguments ;
- normalisation de la valeur par appel à `StringValuesBuilderImpl.n(String)` ;
- récupération de la liste associée à la clé par `StringValuesBuilderImpl.h(String)` ;
- ajout de la valeur à cette liste par `List.add()`.

La méthode `Ldsm.build()` récupère ensuite la map interne par `StringValuesBuilderImpl.j()` et construit l’objet `Lgsm`, de type `io.ktor.http.f`.

#### 3. Conclusion

La chaîne statique est désormais établie jusqu'à l'ajout effectif de `resource_version` dans la structure de paramètres URL de Ktor :

`EventGroupViewModel` → `Lkwc.f` → `Liwc.f` → `EventGroupRepositoryRemoteImplementation.f` → coroutine `getKvsReplayUrl` → `Lyvt.d` → `Lcsm.e` → `StringValuesBuilderImpl.e` → ajout dans la liste associée à la clé.

Cette analyse confirme que `resource_version` est bien ajouté comme paire clé/valeur au constructeur de paramètres URL. Elle lève la réserve concernant le rôle de `Lyvt.d` et l'absence d'identification de l'implémentation de `Lmbr.e`.

#### 4. Limites restantes

Cette preuve statique ne démontre pas encore :

- le détail de la normalisation effectuée par `n()` ;
- la sérialisation finale des paramètres dans l'URL ;
- l'exécution effective du `HttpStatement` ;
- l'envoi de la requête et la réponse du serveur Wyze ;
- l'obtention d'une URL de manifeste ou la récupération du clip.

Aucun appel réseau Wyze, aucun téléchargement de vidéo et aucune modification de production n'ont été effectués pendant cette analyse.

**État :** ajout de `resource_version` à la structure de paramètres URL confirmé par analyse statique. Exécution réseau et récupération vidéo toujours non démontrées.

### §21.10 — Replay v4 : chaîne de construction des paramètres URL (Lyvt.d → io.ktor.http.i) — 27 novembre 2026

#### 1. Objet de l'extraction

Poursuite de l'analyse statique de la chaîne Replay v4 de Wyze, après confirmation de `Lyvt.d()` à partir de sa transcription DEX brute.

Fichier analysé sur le Mac mini :

`dex-work/crossrefs/base-classes29.txt`

La classe `Lio/ktor/http/i;` est localisée à partir de la ligne 1 344 109.

#### 2. Relation entre `Lyvt.d()` et `io.ktor.http.i`

La méthode `Lyvt.d(HttpRequestBuilder, String, Object)` appelle :

- `HttpRequestBuilder.h()` pour obtenir un objet `io.ktor.http.i` ;
- `io.ktor.http.i.k()` pour obtenir un objet `Lcsm` ;
- `Object.toString()` sur la valeur reçue ;
- `Lmbr.e(String, String)` pour ajouter la paire clé/valeur.

L'extrait brut de `Lyvt.d()` a été vérifié : offsets DEX 147550 à 147592, références `method@50c0`, `method@535e`, `method@61f3`, `method@674a` et `field@f138`.

La méthode `i.k()` retourne directement le champ `j`, de type `Lcsm`.

Le constructeur de `io.ktor.http.i` initialise ce champ `j` avec un objet `Ltnt`, construit à partir du `Lcsm` initial. La méthode `i.s(Lcsm)` reproduit cette même logique : affectation du champ `i`, création de `Ltnt`, puis affectation au champ `j`.

Pour `resource_version`, la valeur transmise à `Lyvt.d()` est un `Integer` non nul, issu de `Boxing.e`. La conversion par `Object.toString()` donne donc la chaîne décimale `"3"`.

#### 3. Lien avec la construction de l'objet URL

L'analyse précédente de `io.ktor.http.i.b()` a montré que cette méthode appelle `build()` sur le champ `j` et transmet le résultat au constructeur de `io.ktor.http.Url`.

La méthode `io.ktor.http.i.toString()` appelle quant à elle `io.ktor.http.k.a(i, Appendable)` pour construire sa représentation textuelle.

La dernière extraction de la classe montre également :

- `i.n()` retourne le champ port `c` ;
- `i.o()` retourne le champ schéma `a` ;
- `i.p()` retourne le booléen `d` ;
- `i.q()` encode le champ `e` avec `CodecsKt.i()` ;
- `i.m()` parcourt une liste de chaînes et applique également `CodecsKt.i()` à chaque élément ;
- `i.w(String)` affecte le champ hôte `b` ;
- `i.x(int)` affecte le port `c` ;
- `i.y(io.ktor.http.l)` affecte le schéma `a`.

Ces éléments confirment que `io.ktor.http.i` représente un objet structuré utilisé dans la manipulation et la construction d'une URL.

#### 4. Conclusion probatoire

**Établi :**

La paire `resource_version=3` est ajoutée au `Lcsm` accessible depuis l'objet `io.ktor.http.i`, via `Lyvt.d()`.

Ce même objet `Lcsm`, enveloppé par `Ltnt` dans le champ `j`, est utilisé par `i.b()` lors de la construction d'un objet `Url`.

**Non établi à ce stade :**

La sérialisation finale de ce paramètre dans la chaîne URL, puis sa présence dans la requête HTTP effectivement envoyée.

La méthode `io.ktor.http.k.a()` reste à examiner. Il faut également comprendre la construction produite par `Lcsm.build()`, le rôle de `Ltnt` et la représentation concrète des paramètres dans l'objet `Url`.

Aucun appel réseau Wyze n'a été effectué. Aucune requête Replay v4 n'a été envoyée. Cette analyse repose exclusivement sur le désassemblage statique de l'APK.

#### 5. Prochaine étape

Reprendre par l'analyse de :

1. `io.ktor.http.k.a()` : assemblage textuel de l'URL ;
2. `Ltnt` : comportement du wrapper autour de `Lcsm` ;
3. `Lcsm.build()` et `Lgsm` : construction de la collection de valeurs ;
4. `StringValuesBuilderImpl.j()`, `h()` et `n()` ;
5. les éventuels encodeurs et séparateurs de paramètres de requête.

Ne conclure à la présence de `resource_version=3` dans l'URL finale qu'après vérification de cette chaîne de sérialisation.

## 22. Analyse statique de WpkSignature2Service — construction de la requête Replay v4 et reconstitution de Signature2 — 28 novembre 2026

### 22.1 Objet, périmètre et méthode

Cette étape poursuit l'analyse statique de l'APK Wyze 3.26.0.1046 (versionCode 62746). Elle porte sur le mécanisme `WpkSignature2Service`, la fonction native de génération de `Signature2` et son utilisation par `WyzeEventNet.u()` pour construire une requête vers Replay v4.

Deux chemins présents dans l'APK doivent être distingués :

1. Le chemin repository/coroutine Ktor, précédemment étudié, qui construit une requête vers `https://kvs-service.wyzecam.com/app/v4/replay_url` avec `Authorization`, `device_id`, `product_model`, `start_time`, `end_time`, `is_live` et `resource_version`.
2. Le chemin `WyzeEventNet.u()`, qui utilise `WpkSignature2Service`, `WpkSecurityUtil`, `WpkSecurity` et une fonction native de génération de signature.

L'existence de ces deux chemins ne démontre pas qu'ils sont interchangeables ni que toutes les requêtes Replay v4 empruntent le même mécanisme.

Le présent relevé décrit le second chemin. Il repose sur l'analyse statique des DEX et de `libwyze_olive-lib.so`, ainsi que sur une vérification indépendante hors ligne de certains calculs.

Aucun appel réseau Wyze n'a été effectué pendant cette analyse. Aucune routine native n'a été exécutée. Aucun jeton n'a été renouvelé, aucun clip n'a été téléchargé et aucune caméra ni aucun élément de production n'a été modifié.

Les valeurs secrètes, clés natives, données déchiffrées et matériaux permettant de les reconstituer sont volontairement exclus de ce document public.

### 22.2 Vue d'ensemble de la chaîne étudiée

Le chemin Replay v4 utilisant `WpkSignature2Service` peut être représenté ainsi :

```text
WyzeEventNet.u(...)
    -> WpkSignature2Service.builder(appId)
    -> WpkDomain.kvs_service_wyzecam("/app/v4/replay_url")
    -> GetBuilder
    -> ajout des paramètres de requête
    -> GetBuilder.build()
        -> getSortParams(paramsData)
        -> construction des en-têtes
        -> calcul de requestid
        -> WpkSecurityUtil.getSignature(appId, sortedParams)
            -> WpkSecurity.getSignature(appId, access_token, sortedParams)
                -> getSignatureByString(...)
        -> appendParams(url, paramsData)
    -> GetBuilder.execute()
    -> WyzeEventNet.z(Response)
    -> WyzeEventVideoUrlData
```

Cette chaîne relie l'appelant Replay v4 au mécanisme natif de signature. Elle ne constitue pas une preuve que le serveur accepte la signature ni que la réponse contient une URL vidéo exploitable.

### 22.3 Classe WpkSignature2Service : méthodes et responsabilités

La classe `WpkSignature2Service` expose notamment les éléments suivants :

- `builder(String)` ;
- `appendParams(...)` ;
- `getSortParams(JSONObject)` ;
- `cutStr(...)` ;
- `filterField(...)`.

Les noms de champs retrouvés dans cette famille de classes comprennent notamment `Signature2`, `nonce`, `requestid`, `appid`, `appinfo`, `phoneid`, `access_token`, `Authorization` et `Accept-Language`.

Les offsets DEX relevés dans `base-classes18.txt` sont :

| Élément | Offset DEX |
|---|---:|
| `builder(String)` | `0x28a158` |
| `appendParams(...)` | `0x28a1b4` |
| `cutStr(...)` | `0x28a268` |
| `getSortParams(JSONObject)` | `0x28a2c8` |
| `filterField(...)` | `0x28a3f4` |
| `GetBuilder.build()` | `0x2899f4` |

La méthode `builder(String)` instancie `WpkSignature2Service$Builder`, lui transmet l'identifiant applicatif, puis retourne l'objet Builder.

La préparation effective de la requête et le calcul de la signature sont réalisés dans les classes internes Builder et GetBuilder, et non dans la seule méthode `builder(String)`.

### 22.4 getSortParams(JSONObject) : insertion du nonce et construction du message signé

La méthode `getSortParams(JSONObject)`, située à l'offset DEX `0x28a2c8`, modifie le JSON reçu.

Son comportement observé est le suivant :

1. Appel de `System.currentTimeMillis()`.
2. Conversion de la valeur temporelle en objet `Long`.
3. Insertion ou remplacement de la propriété `nonce` dans le `JSONObject`.
4. Récupération des clés du JSON.
5. Conversion de l'itérable en liste au moyen du helper Kotlin `CollectionsKt___CollectionsKt.e1(Iterable)`.
6. Parcours des clés dans l'ordre obtenu.
7. Construction d'une chaîne sous la forme `clé=valeur&`.
8. Suppression du dernier caractère `&`.

La représentation produite est de la forme :

```text
key1=value1&key2=value2&key3=value3
```

Formellement :

```text
paramsData["nonce"] = currentTimeMillis()

keys = sorted(paramsData.keys())

sortedParams =
    join("&", key + "=" + paramsData[key].toString())
```

Le helper Kotlin utilisé correspond au mécanisme de tri de la collection. L'analyse établit l'utilisation de ce helper pour obtenir la liste ordonnée des clés ; elle ne démontre pas l'existence d'un comparateur personnalisé.

Les valeurs sont converties en chaînes au moment de la concaténation, notamment par le comportement de `StringBuilder.append(Object)`.

**Point essentiel :** `getSortParams()` construit la représentation utilisée comme message du HMAC. Elle ne réalise pas l'encodage des paramètres URL. Il ne faut donc pas confondre `sortedParams` avec la chaîne finale de requête HTTP.

La méthode modifie le `JSONObject` initial. Le nonce ajouté fait donc partie des paramètres parcourus ultérieurement par `appendParams()`.

### 22.5 appendParams(...) : construction de l'URL

La méthode `appendParams(url, json)`, située à l'offset DEX `0x28a1b4`, suit un chemin distinct de `getSortParams()`.

Son fonctionnement observé est le suivant :

1. Analyse de l'URL avec `Uri.parse(url)`.
2. Création d'un constructeur avec `buildUpon()`.
3. Parcours des clés du JSON.
4. Récupération de la valeur associée à chaque clé.
5. Ignorance des valeurs nulles.
6. Conversion des autres valeurs en chaînes avec `toString()`.
7. Ajout de chaque paire avec `Uri.Builder.appendQueryParameter(key, value)`.
8. Construction de l'URL finale avec `build().toString()`.

La méthode ne calcule pas la signature.

Il existe donc deux représentations distinctes des paramètres :

| Représentation | Fonction |
|---|---|
| `sortedParams` | Chaîne brute `clé=valeur&...` utilisée comme message du HMAC |
| URL construite par `appendParams()` | Paramètres ajoutés à l'URL au moyen de `Uri.Builder.appendQueryParameter()` |

`appendQueryParameter()` applique les règles d'encodage des paramètres URL. Il ne faut donc pas supposer que la représentation textuelle finale des paramètres dans l'URL est identique octet pour octet à la chaîne `sortedParams`.

La correspondance exacte entre la canonicalisation utilisée pour signer et celle attendue par le serveur n'a pas été vérifiée par une réponse serveur.

### 22.6 GetBuilder : initialisation, en-têtes et construction de la requête

Le constructeur de GetBuilder initialise notamment :

- l'`appId` transmis par le Builder ;
- un `JSONObject` destiné aux paramètres ;
- un `logTag` de type `WyzeNetwork:` ;
- `isShowLog` à `true` ;
- `hasAccessToken` à `true` par défaut ;
- une collection d'en-têtes ;
- un timeout de 30 000 ms ;
- un `OkHttpClient` ;
- un nonce propre au Builder, initialisé avec `String.valueOf(System.currentTimeMillis())`.

Ce nonce initial est distinct du nonce ajouté ultérieurement au JSON par `getSortParams()`.

La méthode `GetBuilder.build()` effectue les opérations suivantes.

**1. Préparation de la chaîne signée**

Appel de :

```text
sortedParams = getSortParams(paramsData)
```

Cette opération ajoute le nonce temporel au JSON et construit la chaîne ordonnée utilisée comme message du HMAC.

**2. En-têtes hérités**

Les en-têtes fournis par `OkHttpUtils.getHeaderInfo()` sont fusionnés dans la collection d'en-têtes de la requête.

**3. Identifiant applicatif**

Le Builder ajoute `appid`, dont la valeur provient de l'identifiant applicatif conservé par le Builder.

**4. Jeton d'accès**

Lorsque `hasAccessToken` est activé — comportement par défaut — le Builder récupère `Center.access_token` et ajoute l'en-tête `access_token`.

Cet en-tête ne doit pas être confondu avec `Authorization`, ajouté séparément par l'appelant `WyzeEventNet.u()`.

**5. Informations applicatives**

Le champ `appinfo` est construit à partir de :

```text
Center.app_name + "_android_" + ServiceCenter.getAppVersion()
```

**6. Identifiant du téléphone**

Le Builder vérifie la présence de `Center.phone_id`.

Lorsque cette valeur est absente, un UUID est généré et `WpkSPUtil` est utilisé pour lire ou créer la valeur persistante `wpk_phone_id`.

La valeur obtenue est utilisée pour le champ `phoneid`.

**7. requestid**

Le Builder calcule `requestid` au moyen de deux appels MD5 imbriqués appliqués au nonce initial du Builder :

```text
requestid = MD5(MD5(nonce_Builder))
```

Ce calcul est distinct de la génération de `Signature2`.

Le nonce concerné est celui initialisé dans le constructeur de GetBuilder, et non le nonce ajouté ensuite à `paramsData` par `getSortParams()`.

La structure des deux appels MD5 est observée dans le chemin de construction. En revanche, la représentation exacte transmise entre le premier et le second appel — chaîne hexadécimale ou digest binaire — n'est pas suffisamment établie dans les éléments conservés ici. Il ne faut donc pas développer cette formule en affirmant un format intermédiaire qui n'a pas été vérifié.

**8. Signature2**

Le Builder appelle :

```text
WpkSecurityUtil.getSignature(appId, sortedParams)
```

Le wrapper récupère `Center.access_token` et transmet à la couche native l'identifiant applicatif, le jeton d'accès et la chaîne `sortedParams`.

La valeur calculée est ajoutée à la collection d'en-têtes sous le nom `Signature2`.

**9. Langue**

Le champ `Accept-Language` est construit avec :

```text
Locale.getDefault().toLanguageTag()
```

**10. En-tête nonce facultatif**

Lorsque `includeNonceHeader` est activé, un en-tête `nonce` est ajouté.

La valeur est récupérée depuis `paramsData` si le JSON contient la propriété `nonce`. Sinon, le nonce initial du Builder est utilisé.

**11. Construction de l'URL**

Enfin, `appendParams(url, paramsData)` ajoute les paramètres JSON à l'URL et le Builder conserve l'URL construite.

Les en-têtes et les paramètres URL sont deux ensembles distincts. En particulier, les champs ajoutés à la collection d'en-têtes par GetBuilder ne doivent pas être présentés comme des paramètres du JSON `paramsData`.

### 22.7 Fonctions auxiliaires cutStr et filterField

Deux méthodes auxiliaires de la classe ont également été examinées.

**cutStr(...)**

Cette méthode travaille sur une représentation UTF-8.

Son comportement observé est le suivant :

- si la limite est inférieure à 1, elle retourne une chaîne vide ;
- si la limite est supérieure ou égale à la longueur en octets de la chaîne UTF-8, elle retourne la chaîne complète ;
- sinon, elle copie les `n` premiers octets avec `Arrays.copyOf(...)`, reconstruit une chaîne UTF-8, puis retire le dernier caractère.

La troncature est donc basée sur une longueur en octets et non sur le nombre de caractères Unicode. Elle ne garantit pas, dans tous les cas, la conservation correcte des caractères multioctets.

**filterField(...)**

Cette méthode intervient dans le filtrage des champs JSON destinés à la journalisation.

Les champs ciblés sont remplacés, y compris dans le parcours récursif des structures JSON, par la chaîne :

```text
[FILTERED]
```

Cette fonction relève du filtrage des données affichées dans les logs. Elle ne constitue pas une étape du calcul cryptographique de Signature2.

### 22.8 WyzeEventNet.u() : appel réel du service Replay v4

La méthode `WyzeEventNet.u()` a été retrouvée dans `base-classes14.txt`, autour des lignes 489430 à 489515.

Son adresse DEX est située dans la zone `0x1320f4–0x1321c0`.

Sa signature est :

```text
u(String, String, long, long, boolean, int)
    -> WyzeEventVideoUrlData
```

Les arguments correspondent à :

- l'identifiant de l'appareil ;
- le modèle du produit ;
- le début de la fenêtre temporelle ;
- la fin de la fenêtre temporelle ;
- le booléen `isLive` ;
- la version de ressource KVS.

La méthode construit une requête GET vers :

```text
https://kvs-service.wyzecam.com/app/v4/replay_url
```

L'URL est obtenue par :

```text
WpkDomain.Companion.kvs_service_wyzecam("/app/v4/replay_url")
```

Le Builder est instancié avec un identifiant applicatif constant. Sa valeur exacte n'est pas reproduite dans ce document public.

La méthode ajoute séparément l'en-tête `Authorization`, à partir du jeton récupéré par le service d'accès au compte.

Elle ajoute ensuite les paramètres suivants au Builder :

| Paramètre | Type transmis |
|---|---|
| `device_id` | chaîne |
| `product_model` | chaîne |
| `start_time` | long |
| `end_time` | long |
| `is_live` | booléen |
| `resource_version` | entier |

Le Builder est ensuite exécuté au moyen de `GetBuilder.execute()`.

Cette méthode établit le raccord entre le mécanisme `WpkSignature2Service` et l'endpoint Replay v4.

**Distinction des jetons :** l'appelant ajoute un en-tête `Authorization` au moyen du service d'accès. De son côté, `GetBuilder` peut ajouter un en-tête `access_token` à partir de `Center.access_token`, et `WpkSecurityUtil` utilise également cette dernière valeur pour appeler la fonction native. Les éléments étudiés identifient ces deux chemins d'obtention, mais ne suffisent pas à affirmer que les valeurs sont nécessairement identiques dans tous les états d'exécution.

### 22.9 Chaîne Java/Kotlin vers la fonction native

La chaîne d'appel de la signature est :

```text
GetBuilder.build()
    -> WpkSecurityUtil.getSignature(appId, sortedParams)
    -> WpkSecurity.getSignature(appId, access_token, sortedParams)
    -> getSignatureByString(...)
```

`WpkSecurity` charge la bibliothèque native `wyze_olive-lib`.

Les méthodes natives exposées comprennent notamment :

- `getDataByString(String)` ;
- `getOldSignature(String, String)` ;
- `getOldSignature(String, byte[])` ;
- `getSignature(String, String, String)` ;
- `getSignature(String, String, byte[])`.

La fonction étudiée est `getSignatureByString`, située dans `libwyze_olive-lib.so` à l'offset `0x16104`.

À l'entrée de la fonction JNI :

- `x0` contient l'environnement JNI ;
- `x1` contient la classe ;
- `x2` contient `appId` ;
- `x3` contient `access_token` ;
- `x4` contient `sortedParams`.

Le désassemblage permet d'établir les rôles distincts de ces trois arguments applicatifs :

- `appId` sert à identifier une entrée dans une table native ;
- `access_token` participe à la dérivation de la clé HMAC ;
- `sortedParams` constitue le message du HMAC.

### 22.10 Premier MD5 : recherche dans la table native

La fonction native calcule d'abord :

```text
digest_app = MD5(UTF8(appId))
lookup_key = lowercase_hex(digest_app)
```

Le résultat est représenté sous forme de 32 caractères hexadécimaux minuscules.

Cette chaîne est utilisée pour rechercher une entrée dans une table native.

**Le premier MD5 n'est pas la clé HMAC.** Il sert uniquement à sélectionner la valeur applicative associée à l'identifiant de l'application.

La comparaison des clés de recherche a été reliée à `strcmp` à partir des symboles dynamiques et des appels PLT observés dans la bibliothèque.

### 22.11 Deuxième MD5 : dérivation de la clé HMAC

Après la recherche dans la table, la fonction native récupère la valeur associée à la clé de recherche.

Elle construit ensuite une chaîne par concaténation :

```text
key_material = UTF8(access_token || S_app)
```

Le désassemblage montre explicitement que la valeur récupérée dans la table est ajoutée à la chaîne contenant le jeton d'accès.

Le second MD5 est calculé sur cette concaténation :

```text
digest_key = MD5(key_material)
```

Le résultat est converti en 32 caractères hexadécimaux minuscules.

La clé transmise au HMAC est constituée des caractères ASCII de cette représentation :

```text
hmac_key = UTF8(lowercase_hex(digest_key))
```

Il faut donc distinguer trois opérations :

1. le premier MD5, qui sert à retrouver l'entrée native ;
2. le second MD5, qui dérive la clé HMAC à partir de `access_token` et de la valeur de table ;
3. la conversion du second digest en 32 caractères hexadécimaux minuscules, utilisés comme octets ASCII de la clé HMAC.

Le second digest n'est donc pas transmis au HMAC sous la forme de ses 16 octets binaires bruts.

### 22.12 Format des sorties MD5

Le désassemblage de `MD5.getHash()` à l'offset `0x18570` établit le format de sortie hexadécimal.

La fonction :

1. parcourt les 16 octets du digest ;
2. extrait le nibble haut de chaque octet ;
3. extrait le nibble bas ;
4. convertit chacun de ces nibbles au moyen de la table :

```text
0123456789abcdef
```

Elle produit ainsi 32 caractères hexadécimaux minuscules.

Un autre overload, `MD5.getHash(unsigned char*)`, situé à l'offset `0x18678`, retourne les 16 octets bruts du digest.

Ces deux sorties ne sont pas interchangeables.

Pour le calcul de Signature2 étudié ici, le résultat du second MD5 est utilisé sous forme hexadécimale, c'est-à-dire comme 32 octets ASCII minuscules constituant la clé HMAC.

### 22.13 JNI_OnLoad et initialisation de la table native

La fonction `JNI_OnLoad`, située à l'offset `0x15574`, vérifie le nom du package parmi plusieurs candidats.

Lorsqu'un package correspond, elle appelle `initKey()` et retourne la version JNI 1.6 (`0x10006`).

La fonction `initKey()` se trouve à l'offset `0x158c0`.

Elle parcourt une zone de données statique comprise entre `0x2b68` et `0xc670`, avec un pas de `0x190`, soit 127 enregistrements.

Chaque enregistrement contient six mots de 32 bits utilisés pour reconstruire les paramètres de la clé et les données encodées.

Les six mots initiaux sont lus aux positions suivantes dans chaque enregistrement :

| Mot | Position dans l'enregistrement |
|---|---:|
| `w24` | `+0x00` |
| `w25` | `+0x04` |
| `w20` | `+0x08` |
| `w19` | `+0x0c` |
| `w23` | `+0x10` |
| `w9` | `+0x14` |

Les calculs intermédiaires observés sont :

```text
L = w24 XOR w9
S = w25 + w24 + w20 + w19
R = signed_remainder(S, w23)
```

La fonction calcule ensuite les paramètres de longueur :

```text
w10 = max(L + 37, 6)
x11 = w10 - 5
x12 = x11 & ~1
```

La boucle de reconstruction commence à `j = 7` et progresse par pas de deux.

À chaque itération, deux mots sont lus dans la zone de données de l'enregistrement, à partir de `+0x18`, avec un pas de huit octets.

Les deux mots sont transformés par XOR :

```text
A = word1 XOR (R + j - 6)
B = word2 XOR (R + j - 5)
```

Le résultat est réparti entre la zone de clé et la zone de données encodées selon les conditions d'indice observées :

```text
if (j - 1) < 0x26:
    key[j - 7] = A
else:
    encoded[j - 39] = A

if j < 0x26:
    key[j - 6] = B
else:
    encoded[j - 38] = B
```

Cette étape reconstitue les matériaux ensuite transmis aux fonctions de décodage Base64 et de déchiffrement XXTEA.

Les fonctions `WYZE_base64_decode` et `WYZE_xxtea_decrypt` sont implémentées dans la même bibliothèque `libwyze_olive-lib.so`.

### 22.13 bis. Reconstruction algorithmique des buffers `key` et `encoded`

Ce complément explicite le fonctionnement de `initKey()` au niveau des opérations et des indices. Il doit être lu avec le §22.13, qui décrit la zone mémoire parcourue et la structure des enregistrements.

L'objectif de `initKey()` est de reconstruire, à partir des mots stockés dans chaque enregistrement, deux buffers distincts :

- `key` : matériau transmis ensuite au déchiffrement XXTEA ;
- `encoded` : données encodées qui seront décodées en Base64 avant le déchiffrement.

Il ne faut pas confondre ces deux buffers avec la clé HMAC finale de `Signature2`. La clé HMAC est dérivée ultérieurement, dans `getSignatureByString()`, à partir du jeton d'accès et de la valeur applicative issue du déchiffrement.

#### A. Lecture des six mots de contrôle

Pour chaque enregistrement, six mots de 32 bits sont lus aux offsets suivants, relativement au début de l'enregistrement :

| Variable | Offset | Rôle dans les calculs |
|---|---:|---|
| `w24` | `+0x00` | participe au calcul de `L` et de `S` |
| `w25` | `+0x04` | participe au calcul de `S` |
| `w20` | `+0x08` | participe au calcul de `S` |
| `w19` | `+0x0c` | participe au calcul de `S` |
| `w23` | `+0x10` | diviseur du calcul de `R` |
| `w9` | `+0x14` | participe au calcul de `L` |

Les trois paramètres calculés à partir de ces mots sont :

```text
L = w24 XOR w9

S = w25 + w24 + w20 + w19

R = signed_remainder(S, w23)
```

Précisions :

- `XOR` désigne le OU exclusif binaire.
- `S` est la somme des quatre mots indiqués.
- `signed_remainder` désigne le reste de division signé observé dans le code natif. Il ne faut pas le remplacer automatiquement par un modulo mathématique positif : pour des opérandes négatifs, les deux opérations peuvent produire des résultats différents.
- Le calcul suppose un diviseur `w23` non nul. Le traitement d'un éventuel diviseur nul n'est pas documenté ici.

`L` et `R` servent ensuite aux calculs de longueur et à la transformation des mots de données.

#### B. Calcul des paramètres intermédiaires

Le code calcule ensuite :

```text
w10 = max(L + 37, 6)

x11 = w10 - 5

x12 = x11 AND NOT 1
```

La dernière opération efface le bit de poids faible de `x11`. Elle revient donc à arrondir cette valeur à l'entier pair inférieur ou égal.

Ces trois expressions sont relevées dans le désassemblage. Elles doivent être conservées telles quelles dans une éventuelle réimplémentation.

`x12` est un paramètre intermédiaire du traitement natif. Sa présence dans le calcul ne suffit pas, à elle seule, à justifier une interprétation fonctionnelle plus précise que celle établie par le contrôle de flux observé.

#### C. Lecture et transformation des mots de données

Après les six mots de contrôle, les données à transformer commencent à l'offset `+0x18` de l'enregistrement.

La boucle utilise un indice `j` initialisé à 7 et augmenté de 2 à chaque itération :

```text
j = 7

à chaque itération :
    lire word1 et word2
    transformer word1 et word2
    répartir les résultats
    j = j + 2
```

Les deux mots lus sont transformés séparément :

```text
A = word1 XOR (R + j - 6)

B = word2 XOR (R + j - 5)
```

On peut aussi écrire :

\[
A_j=word1_j\oplus(R+j-6)
\]

\[
B_j=word2_j\oplus(R+j-5)
\]

Les valeurs `R + j - 6` et `R + j - 5` sont les deux masques arithmétiques utilisés par les opérations XOR.

Les deux mots ne sont donc pas déchiffrés avec un masque identique : le second utilise un décalage d'une unité par rapport au premier.

#### D. Répartition entre `key` et `encoded`

Après transformation, chaque valeur est dirigée vers l'un des deux buffers. Les conditions observées sont :

```text
if (j - 1) < 0x26:
    key[j - 7] = A
else:
    encoded[j - 39] = A

if j < 0x26:
    key[j - 6] = B
else:
    encoded[j - 38] = B
```

Le seuil `0x26` vaut 38 en décimal.

Les deux conditions sont légèrement différentes :

- pour `A`, le test porte sur `j - 1` ;
- pour `B`, le test porte directement sur `j`.

Il est important de conserver cette différence. La remplacer par une condition commune décalerait la frontière entre les deux buffers.

La distribution peut être explicitée par les premiers indices :

| `j` | Destination de `A` | Destination de `B` |
|---:|---|---|
| 7 | `key[0]` | `key[1]` |
| 9 | `key[2]` | `key[3]` |
| 11 | `key[4]` | `key[5]` |
| ... | ... | ... |
| 35 | `key[28]` | `key[29]` |
| 37 | `key[30]` | `key[31]` |
| 39 | `encoded[0]` | `encoded[1]` |
| 41 | `encoded[2]` | `encoded[3]` |
| 43 | `encoded[4]` | `encoded[5]` |

Cette table rend visible le point de séparation :

- les indices de `key` sont alimentés jusqu'à la paire produite pour `j = 37` ;
- à partir de `j = 39`, les deux valeurs sont dirigées vers `encoded`.

Les indices de destination sont ceux employés par le code natif. Il ne faut pas les confondre avec les offsets des mots lus dans l'enregistrement.

#### E. Pseudocode consolidé

Le comportement établi peut être résumé par le pseudocode suivant :

```text
pour chaque enregistrement :

    lire w24, w25, w20, w19, w23, w9

    L = w24 XOR w9
    S = w25 + w24 + w20 + w19
    R = signed_remainder(S, w23)

    w10 = max(L + 37, 6)
    x11 = w10 - 5
    x12 = x11 AND NOT 1

    j = 7

    tant que le contrôle de boucle natif autorise une itération :

        lire word1 et word2

        A = word1 XOR (R + j - 6)
        B = word2 XOR (R + j - 5)

        si (j - 1) < 0x26 :
            key[j - 7] = A
        sinon :
            encoded[j - 39] = A

        si j < 0x26 :
            key[j - 6] = B
        sinon :
            encoded[j - 38] = B

        j = j + 2
```

La condition d'arrêt exacte de la boucle doit rester celle du désassemblage, et non une borne supposée à partir de la seule longueur `L`. Les formules de calcul des paramètres intermédiaires ne doivent pas être utilisées pour inventer une borne de boucle qui n'aurait pas été vérifiée indépendamment.

#### F. Raccord avec Base64 et XXTEA

À la sortie de cette reconstruction, les deux buffers ont des fonctions différentes :

```text
key
    -> matériau de clé transmis à WYZE_xxtea_decrypt()

encoded
    -> données soumises à WYZE_base64_decode()
    -> données décodées transmises à WYZE_xxtea_decrypt()
```

La séquence fonctionnelle est donc :

```text
enregistrement natif
    -> lecture des six mots de contrôle
    -> calcul de L, S et R
    -> calcul de w10, x11 et x12
    -> lecture des mots de données
    -> XOR donnant A et B
    -> répartition entre key et encoded
    -> décodage Base64 de encoded
    -> déchiffrement XXTEA avec key
    -> valeur applicative déchiffrée
```

Le déchiffrement XXTEA reçoit un pointeur sur les données décodées, leur longueur, un pointeur sur la clé et un pointeur destiné à recevoir la longueur de sortie.

Le code natif charge 16 octets de clé pour ce traitement et recherche un terminateur NUL dans la zone prévue. En l'absence de terminateur dans les quinze premiers octets, il utilise les 16 premiers octets.

Pour l'entrée applicative étudiée, les observations statiques et la vérification indépendante hors ligne sont les suivantes :

| Propriété | Résultat observé |
|---|---:|
| Valeur de `L` | 40 |
| Valeur de `R` | 2 |
| Longueur du buffer Base64 reconstruit | 40 caractères |
| Longueur après décodage Base64 | 28 octets |
| Nombre de mots XXTEA | 7 |
| Nombre de tours XXTEA | 13 |
| Longueur de sortie vérifiée hors ligne | 23 octets |

Pour XXTEA, le nombre de tours est calculé par division entière :

\[
n=\left\lceil\frac{28}{4}\right\rceil=7
\]

\[
rounds=\left\lfloor\frac{52}{n}\right\rfloor+6
=\left\lfloor\frac{52}{7}\right\rfloor+6=13
\]

La longueur utile est contrôlée dans l'intervalle observé :

\[
21\leq output\_length\leq24
\]

La sortie vérifiée de 23 octets respecte cet intervalle.

Cette vérification indépendante confirme la cohérence de la reconstruction pour l'entrée étudiée. Elle ne constitue ni une exécution de la bibliothèque native, ni une validation serveur.

#### G. Ce qui est établi et ce qui ne doit pas être extrapolé

**Établi par l'analyse statique :**

- la lecture des six mots de contrôle ;
- les formules de `L`, `S` et `R` ;
- les formules de `w10`, `x11` et `x12` ;
- le démarrage de la boucle à `j = 7` et son incrément de 2 ;
- les deux transformations XOR ;
- les deux conditions distinctes de distribution ;
- les formules des indices de destination dans `key` et `encoded` ;
- le passage de `encoded` par Base64 puis de la sortie Base64 par XXTEA ;
- le contrôle de longueur à la sortie du déchiffrement.

**À ne pas prétendre sans nouvelle preuve :**

- que `L` est directement la longueur du buffer `key` ou celle du buffer `encoded` ;
- que `x12` représente à lui seul la borne exacte de la boucle ;
- que la seule valeur de `L` permet de déduire tous les indices effectivement parcourus ;
- que les valeurs des buffers sont publiables ;
- que la validation hors ligne équivaut à une validation du serveur Wyze.

Les valeurs secrètes, les buffers reconstruits, les octets de clé, la chaîne Base64 et le contenu déchiffré restent exclus du journal public.

Ce complément décrit ainsi l'algorithme de reconstruction sans publier les données sensibles nécessaires à sa reproduction.

### 22.14 Entrée correspondant à l'identifiant applicatif étudié

La recherche statique a permis d'identifier une entrée correspondant au hash MD5 de l'identifiant applicatif employé par le chemin `WyzeEventNet.u()`.

Les métadonnées non secrètes de cette entrée sont :

| Propriété | Valeur |
|---|---:|
| Index dans la table | `2` |
| Offset de l'enregistrement | `0x2e88` |
| `L` | `40` |
| `R` | `2` |
| Longueur de la chaîne Base64 reconstruite | `40` caractères |
| Longueur après décodage Base64 | `28` octets |

Les valeurs de clé, la chaîne Base64, les données déchiffrées et le contenu secret de cette entrée sont volontairement exclus du document public.

Cette identification permet de relier la recherche par `MD5(appId)` à une entrée effective de la table native sans publier les matériaux permettant de reproduire le secret applicatif.

### 22.15 Décodage Base64 et déchiffrement XXTEA

La chaîne reconstruite à partir de l'enregistrement correspondant est soumise à un décodage Base64, puis à un déchiffrement XXTEA.

La fonction de décodage Base64 se trouve à l'offset `0x18954`.

La fonction `WYZE_xxtea_decrypt` se trouve à l'offset `0x18da8`.

Son interface reçoit :

- un pointeur sur les données ;
- la longueur des données ;
- un pointeur sur la clé ;
- un pointeur destiné à recevoir la longueur de sortie.

Le désassemblage montre le chargement de 16 octets de clé.

La fonction examine les octets de la clé à la recherche d'un terminateur NUL dans la zone prévue. Si aucun terminateur n'est trouvé dans les quinze premiers octets, elle utilise les 16 premiers octets.

La fonction prépare ensuite les données sous forme de mots de 32 bits et applique le déchiffrement XXTEA.

Pour l'entrée étudiée :

```text
longueur après Base64 = 28 octets
n = 28 / 4 = 7 mots de 32 bits
```

Le nombre de tours suit la formule XXTEA :

```text
rounds = 52 / n + 6
```

Pour `n = 7` :

```text
rounds = 52 / 7 + 6 = 13
```

La boucle inverse utilise l'index de clé dérivé de :

```text
(p & 3) XOR e
```

La fonction vérifie ensuite la longueur finale annoncée par le dernier mot déchiffré.

Pour sept mots, la longueur utile doit se trouver dans l'intervalle :

```text
21 <= output_length <= 24
```

La fonction alloue le buffer de sortie, copie les octets utiles, ajoute le terminateur NUL et renseigne la longueur de sortie.

Une vérification indépendante réalisée hors ligne en Python à partir de la reconstruction statique a confirmé une longueur de sortie de 23 octets pour l'entrée correspondant à l'identifiant applicatif étudié.

Cette vérification n'a nécessité ni l'exécution de la bibliothèque native ni un appel réseau.

Le contenu déchiffré et les matériaux permettant de le reproduire sont volontairement exclus du document public.

### 22.16 — Reconstitution de la fonction native hmac<MD5>

La fonction native `hmac<MD5>` est située à l’offset `0x17690` dans `libwyze_olive-lib.so`. Sa taille est de `0x1d0` octets. Elle est appelée par `getSignatureByString` à l’offset `0x164b0`.

#### Arguments

À l’entrée de la fonction :

- `x0` / `x1` : pointeur et longueur du message.
- `x2` / `x3` : pointeur et longueur de la clé.

Dans l’appel observé depuis `getSignatureByString` :

- le message est la chaîne `sortedParams` ;
- la clé est le résultat hexadécimal de `MD5(access_token + secret)`.

#### Fonctionnement

L’analyse du désassemblage établit les opérations suivantes :

1. La fonction prépare un bloc de clé de 64 octets, initialisé à zéro.
2. Si la clé dépasse 64 octets, elle est d’abord hachée avec MD5. Sinon, elle est copiée directement dans le bloc.
3. Le premier bloc de travail est obtenu par XOR entre les 64 octets de clé et `0x36`.
4. Un premier MD5 est calculé sur la concaténation de ce bloc et du message.
5. Le second bloc de travail est obtenu par XOR entre les 64 octets de clé et `0x6a`.
6. Un second MD5 est calculé sur la concaténation de ce bloc et du digest binaire de 16 octets produit par le premier MD5.

Le point important est la valeur `0x6a`, chargée à l’offset `0x17794` par l’instruction `movi v0.16b, #0x6a`. Elle diffère de la valeur `0x5c` utilisée comme second pad dans le HMAC standard.

Il ne s’agit donc pas d’un HMAC-MD5 standard, mais d’une variante propre à l’implémentation Wyze, utilisant `0x36` pour le premier pad et `0x6a` pour le second.

#### Distinction entre digest binaire et représentation hexadécimale

Deux méthodes de `MD5` ont été identifiées :

- `MD5::getHash(unsigned char*)`, à l’offset `0x18678`, écrit les 16 octets du digest binaire dans le tampon fourni. C’est cette représentation binaire qui est utilisée à l’intérieur du calcul HMAC.
- `MD5::getHash()`, à l’offset `0x18570`, convertit les 16 octets du digest en une chaîne hexadécimale minuscule de 32 caractères.

Cette distinction évite de confondre le digest binaire intermédiaire avec sa représentation hexadécimale.
La sortie textuelle de la signature est transmise à Java par la fonction JNI au moyen de `NewStringUTF`.

#### Formule reconstituée

En notant `K` la chaîne hexadécimale produite par `MD5(access_token + secret)` et `M` la chaîne `sortedParams`, le calcul observé correspond à :

`inner = MD5((K XOR 0x36 sur 64 octets) || M)`

`outer = MD5((K XOR 0x6a sur 64 octets) || inner_binaire)`

La signature est représentée sous forme hexadécimale minuscule.

#### Limites de cette preuve

Le mécanisme cryptographique est reconstitué à partir du désassemblage natif. Cela ne démontre pas encore qu’une requête construite indépendamment sera acceptée par le serveur. La disponibilité et l’initialisation effective des secrets utilisés par cette fonction restent à documenter séparément.

### 22.17 — Initialisation et stockage des secrets natifs

L'analyse de `libwyze_olive-lib.so` a permis d'identifier deux fonctions d'initialisation distinctes : `initKey` et `initKC`.

Ces fonctions traitent deux tables statiques différentes et alimentent deux structures natives distinctes. Il ne faut donc pas les confondre ni supposer que les données produites par `initKC` sont directement celles utilisées par `getSignatureByString`.

#### Fonction `initKey`

- Adresse : `0x158c0`.
- Table de données : `.rodata`, à l'adresse `0x2b68`.
- Taille d'un enregistrement : `0x190` octets.
- Nombre d'enregistrements : 508.

Le désassemblage montre que la fonction parcourt cette table et reconstruit des chaînes à partir de métadonnées et de données encodées.

Pour chaque entrée, le traitement comprend notamment :

1. La reconstruction des chaînes par opérations XOR.
2. Un décodage Base64, via `WYZE_base64_decode`.
3. Un déchiffrement XXTEA, via `WYZE_xxtea_decrypt`.
4. L'insertion du résultat dans une structure de type map native.

La map utilisée par `getSignatureByString` est référencée par le pointeur global situé à l'offset `0xd48`.

Dans `getSignatureByString`, la clé de recherche est `MD5(appId)`. La valeur associée est ensuite utilisée comme secret pour construire la clé du calcul de signature.

Cela établit le lien entre la table traitée par `initKey` et le mécanisme de signature, sans révéler les valeurs secrètes elles-mêmes.

Le mécanisme précis déclenchant `initKey` reste à établir.

#### Fonction `initKC`

- Adresse : `0x16ec8`.
- Table de données : `.rodata`, à l'adresse `0xf1d8`.
- Taille d'un enregistrement : `0x258` octets.
- Nombre d'enregistrements : 2.
- Taille totale de la table : `0x4b0` octets.

`initKC` alimente une structure distincte de celle utilisée par `initKey`. Les pointeurs globaux observés (`0xd50` et `0xd58`) sont différents de celui de la map consultée par `getSignatureByString` (`0xd48`).

Il ne faut donc pas confondre les deux tables ni attribuer automatiquement à `initKC` un rôle dans la génération de Signature2.

##### Reconstruction des deux enregistrements

Le désassemblage de `initKC` confirme la lecture de six mots de 32 bits au début de chaque enregistrement :

| Variable | Offset relatif |
|---|---:|
| `w24` | `+0x00` |
| `w19` | `+0x04` |
| `w25` | `+0x08` |
| `w20` | `+0x0c` |
| `w23` | `+0x10` |
| `w9` | `+0x14` |

Les paramètres sont calculés ainsi :

```text
L = w24 XOR w9

S = w24 + w19 + w25 + w20

R = S - SDIV(S, w23) * w23
```

`SDIV` désigne ici la division entière signée observée dans le code AArch64. Le reste est donc calculé par soustraction du produit quotient-diviseur, et non par un modulo positif appliqué sans distinction.

Les paramètres suivants sont ensuite calculés :

```text
w10 = max(L + 37, 6)

x11 = w10 - 5

x12 = x11 AND 0xfffffffe
```

Pour les deux enregistrements présents dans la table, les valeurs sont :

| Paramètre | Enregistrement 1 | Enregistrement 2 |
|---|---:|---:|
| Offset de table | `0xf1d8` | `0xf430` |
| `w24` | `0x83` | `0x3a` |
| `w19` | `0x5c` | `0x2b` |
| `w25` | `0x30` | `0x82` |
| `w20` | `0x41` | `0x2b` |
| `w23` | `0x74` | `0x01` |
| `w9` | `0xcb` | `0x72` |
| `L` | 72 | 72 |
| `S` | 336 | 274 |
| `R` | 104 | 0 |
| `w10` | 109 | 109 |
| `x11` | 104 | 104 |
| `x12` | 104 | 104 |

Les deux enregistrements présentent donc les mêmes valeurs `L`, `w10`, `x11` et `x12`, mais des valeurs `S` et `R` différentes.

##### Boucle de reconstruction

La lecture des données commence à l'offset `+0x18` de chaque enregistrement.

L'indice `j` est initialisé à 7 et augmenté de 2 à chaque itération. Deux mots de 32 bits sont lus à chaque passage.

Les transformations observées sont :

```text
A = word1 XOR (R + j - 6)

B = word2 XOR (R + j - 5)
```

La distribution est effectuée avec deux conditions distinctes :

```text
if j - 1 < 0x26:
    key[j - 7] = A
else:
    encoded[j - 39] = A

if j < 0x26:
    key[j - 6] = B
else:
    encoded[j - 38] = B
```

Le contrôle de boucle natif s'arrête lorsque, après incrément de `j`, la différence `j - x12` vaut 7.

Pour les deux enregistrements étudiés :

- `x11 = x12 = 104` ;
- la boucle principale effectue 52 itérations ;
- les indices `j` utilisés vont de 7 à 109, par pas de 2 ;
- 104 octets sont écrits au total ;
- 32 octets alimentent `key` ;
- 72 octets alimentent `encoded`.

La branche complémentaire présente dans le désassemblage, exécutée lorsque `x11 != x12`, n'est pas empruntée par ces deux enregistrements. Elle ne doit donc pas être présentée comme ayant été validée par les résultats obtenus ici.

##### Vérification Base64 et XXTEA

Les buffers reconstruits ont été traités hors ligne à l'aide d'un script Python indépendant, sans exécution de la bibliothèque native et sans appel réseau.

La fonction native `WYZE_base64_decode`, située à `0x18954`, utilise une table de correspondance Base64 standard. Elle vérifie notamment que la longueur de la chaîne est un multiple de quatre et gère le remplissage `=`.

Les deux chaînes reconstruites ont une longueur de 72 caractères et sont acceptées par le décodeur Base64. Chacune produit un ciphertext de 52 octets.

La fonction native `WYZE_xxtea_decrypt` est située à `0x18da8`. Son désassemblage complet a permis de reconstituer les opérations de déchiffrement.

La clé est copiée sur 16 octets pour le traitement XXTEA. Pour les clés reconstruites de 32 caractères, les 16 premiers octets ASCII sont donc utilisés ; il ne s'agit pas d'une conversion de ces caractères hexadécimaux en 8 octets binaires.

Pour un ciphertext de 52 octets :

```text
n = ceil(52 / 4) = 13 mots

rounds = 6 + floor(52 / n)

rounds = 6 + floor(52 / 13)

rounds = 10
```

La fonction applique la boucle de déchiffrement en ordre décroissant, conserve et actualise le registre intermédiaire `y` entre les itérations, puis traite le mot `v[0]`. Les opérations arithmétiques sur les mots sont effectuées sur 32 bits.

La fonction vérifie ensuite la longueur utile annoncée par le dernier mot déchiffré. Pour un buffer de 52 octets, l'intervalle accepté est :

```text
45 <= output_length <= 48
```

Résultats de la vérification hors ligne :

| Contrôle | Enregistrement 1 | Enregistrement 2 |
|---|---:|---:|
| Longueur de `key` | 32 octets | 32 octets |
| Longueur de `encoded` | 72 caractères | 72 caractères |
| Décodage Base64 | valide | valide |
| Longueur du ciphertext | 52 octets | 52 octets |
| Nombre de mots XXTEA | 13 | 13 |
| Nombre de tours | 10 | 10 |
| Longueur déchiffrée | 48 octets | 48 octets |
| Octets imprimables | 48/48 | 48/48 |

Les sorties déchiffrées respectent donc les contrôles de longueur de la fonction native et sont entièrement constituées d'octets imprimables.

Les empreintes SHA-256 permettent de conserver une référence de vérification sans publier les données secrètes :

| Empreinte SHA-256 | Enregistrement 1 | Enregistrement 2 |
|---|---|---|
| `key` | `c1981419695143c56c8f0f8ec139c0d7b35e2b3a524324bd7e82083339d279d7` | `0876ee243a7b3dfbf54d1c63d78a3bbe9ed256a8c0a892c3ea1685f8468e2eaa` |
| `encoded` | `d800ac753d744b18958251fe3cd3b435d31ef4163cd22e269f93bc71158f9647` | `219068fe8023d29614b5dd8a6eb27527f90c51754f5125960c3738116a22f374` |
| Ciphertext Base64 décodé | `0e8223d46f5300f60f8e810e3e213904dac0f6c9e7b46f91a66fbb8354755c24` | `cad7a128d2a47a214c35e4db4eaafd94a99c1ec539c88e339a3394eff3afbb1d` |
| Sortie XXTEA | `9d76a851ee9f2b0195559cba0f6d742c5a1698ee982c8f9c94cb15e003b21d8d` | `191a540e79199031b3d7c3766b855f6a54b6e42639f2f98daa880f7e047a1719` |

Les valeurs des clés, les chaînes Base64, les ciphertexts et les sorties déchiffrées ne sont pas publiés.

##### Déclenchement de `initKC` et utilisation de la map

L'analyse des références et du désassemblage a permis de préciser le chemin d'initialisation.

Le constructeur ELF situé à `0x17860` initialise les structures et les éléments nécessaires à leur gestion, mais ne réalise pas le déchiffrement de la table `initKC`.

`JNI_OnLoad` ne déclenche pas non plus directement cette reconstruction.

La fonction `getDataByString()` vérifie si la map `kc_map` est initialisée. Si elle ne l'est pas, elle appelle `initKC()` avant de poursuivre.

Le déclenchement de `initKC` est donc paresseux : il intervient lors du premier passage dans `getDataByString()` nécessitant cette map, et non simplement au chargement de la bibliothèque.

Après initialisation, `getDataByString()` :

1. calcule le MD5 de la chaîne reçue ;
2. récupère sa représentation hexadécimale minuscule de 32 caractères ;
3. utilise cette valeur pour rechercher une entrée dans `kc_map` ;
4. récupère la valeur associée ;
5. applique un décodage Base64 à cette valeur ;
6. applique un second déchiffrement XXTEA, avec la chaîne MD5 comme clé ;
7. retourne le résultat à Java.

Il existe donc deux niveaux distincts :

```text
Table initKC
    -> reconstruction de key et encoded
    -> Base64
    -> XXTEA
    -> insertion dans kc_map

getDataByString(input)
    -> MD5(input)
    -> recherche dans kc_map
    -> Base64
    -> XXTEA
    -> résultat retourné à Java
```

La validation hors ligne des deux enregistrements confirme le premier niveau de reconstruction et de déchiffrement. Elle ne constitue pas, à elle seule, une validation fonctionnelle de tous les cas d'utilisation de `getDataByString()`.

#### État de l'initialisation

Les deux fonctions et leurs tables sont maintenant caractérisées séparément.

| Élément | `initKey` | `initKC` |
|---|---|---|
| Fonction | `0x158c0` | `0x16ec8` |
| Table | `0x2b68` | `0xf1d8` |
| Nombre d'enregistrements | 508 | 2 |
| Taille d'un enregistrement | `0x190` | `0x258` |
| Map associée | `0xd48` | `0xd50` / `0xd58` |
| Déclenchement établi | Non | Appel paresseux par `getDataByString()` si `kc_map` n'est pas initialisée |

**Conclusion :** la reconstruction des deux enregistrements de `initKC`, leur décodage Base64 et leur déchiffrement XXTEA sont validés hors ligne. Le déclenchement paresseux de `initKC` depuis `getDataByString()` est également établi statiquement.

En revanche, le déclenchement de `initKey` reste à déterminer. Aucun lien fonctionnel entre la map de `initKC` et la génération de Signature2 ne doit être affirmé sans preuve supplémentaire.

Ces résultats ne démontrent ni l'acceptation d'une requête par le serveur Wyze, ni l'obtention d'une URL Replay v4, ni la récupération d'une vidéo.

### 22.18 WyzeEventNet.z(Response) : traitement de la réponse

La méthode `WyzeEventNet.u()` transmet la réponse HTTP à `WyzeEventNet.z(Response)`.

La zone de code examinée pour le traitement de la réponse se situe autour des offsets `0x131ccc–0x131ed6`.

La méthode construit ou renseigne un objet résultat de type `WyzeEventNet$a`, dont les accesseurs observés comprennent notamment :

- `a()` : chaîne associée à l'URL ;
- `b()` : statut HTTP ;
- `c()` : code applicatif extrait de la réponse.

Le traitement distingue les réponses nulles, les réponses HTTP 200 et les réponses non-200.

**Réponse nulle**

Une réponse nulle conduit à un résultat vide.

**Réponse HTTP 200**

Dans cette branche, le corps est lu et interprété comme du JSON. Le code applicatif est extrait.

Lorsque ce code vaut `1`, le champ `data` est lu avec `optString("data")` puis placé dans l'objet résultat.

C'est donc dans la branche HTTP 200, sous condition du code applicatif `1`, que le chemin examiné extrait `data`.

Le traitement comprend également une gestion de codes d'erreur, notamment la combinaison où le code applicatif vaut `400` et le code interne associé vaut `1000`, qui conduit à une erreur spécifique.

L'extraction de `data` dans cette branche ne prouve toutefois pas que la valeur obtenue est une URL vidéo exploitable. Aucune réponse serveur positive n'a été obtenue pendant la présente analyse statique.

**Réponse HTTP non-200**

Cette branche enregistre le statut HTTP et lit le corps pour en extraire le code JSON.

Elle ne suit pas le chemin d'extraction de `data` décrit dans la branche HTTP 200. Il serait donc incorrect d'affirmer qu'un code applicatif égal à `1` conduit ici à la récupération du champ `data`.

**Conséquence**

Le traitement de la réponse par `WyzeEventNet.z()` doit être distingué du traitement de la réponse par la coroutine Ktor `getKvsReplayUrl`.

Dans le chemin Ktor, la réponse est désérialisée par le modèle `Lx9i`, dont les champs JSON comprennent `code`, `message` et `data`. La coroutine vérifie `code == 1` et la présence d'un `data` non vide avant d'émettre une chaîne comme résultat.

Cette preuve propre au chemin Ktor ne doit pas être transposée automatiquement au parseur `WyzeEventNet.z()`.

**Conclusion :** le code de l'application prévoit bien une extraction de `data` dans la branche HTTP 200 lorsque le code applicatif vaut `1`. Cela ne démontre ni qu'une telle réponse a été reçue, ni que `data` contient une URL exploitable, ni qu'un clip peut être récupéré.

### 22.19 Distinction entre les chemins Ktor et WyzeEventNet, et découverte de requestDownloadUrlV2

Les analyses précédentes ont établi deux implémentations distinctes de l'endpoint Replay v4.

**A. Chemin Ktor**

```text
EventGroupViewModel
    -> Lkwc.f(...)
    -> Liwc.f(...)
    -> EventGroupRepositoryRemoteImplementation.f(...)
    -> getKvsReplayUrl(...)
    -> Lyvt.d(...)
    -> constructeur de paramètres URL Ktor
    -> HttpStatement
```

Ce chemin transmet notamment :

- `device_id` ;
- `product_model` ;
- `start_time` ;
- `end_time` ;
- `is_live` ;
- `resource_version`.

La coroutine construit une requête vers :

```text
https://kvs-service.wyzecam.com/app/v4/replay_url
```

Elle ajoute `Authorization` et les paramètres URL au moyen des mécanismes Ktor précédemment étudiés.

La réponse est désérialisée dans le modèle Ktor prévu à cet effet. La coroutine vérifie le code applicatif et la présence d'une valeur `data` non vide avant de produire un résultat positif.

**B. Chemin WyzeEventNet**

```text
WyzeEventNet.u(...)
    -> WpkSignature2Service.builder(...)
    -> GetBuilder
    -> getSortParams(...)
    -> WpkSecurityUtil.getSignature(...)
    -> WpkSecurity.getSignature(...)
    -> getSignatureByString(...)
    -> GetBuilder.execute()
    -> WyzeEventNet.z(Response)
```

Ce chemin construit lui aussi une requête GET vers `/app/v4/replay_url`. Il utilise le mécanisme Signature2 étudié précédemment et transmet la réponse à `WyzeEventNet.z(Response)`.

**C. Découverte du parcours requestDownloadUrlV2**

L'analyse de `WyzeEventManager$requestDownloadUrlV2$2` a permis de reconstituer le parcours suivant :

1. La coroutine appelle `C(deviceId, eventId)` pour récupérer les données actuelles de l'événement.
2. Elle abandonne si l'événement récupéré est nul.
3. Elle vérifie que l'événement n'est pas un événement live.
4. Elle évalue `h(event)`, qui détermine si l'événement possède une ressource reconnue pour le parcours KVS/WVS.
5. Lorsque `h(event)` est vrai, elle appelle le wrapper `Q(...)`.
6. `Q(...)` est un wrapper Kotlin de paramètres par défaut : avec le masque observé égal à `2`, le booléen omis reçoit la valeur `true`.
7. `Q(...)` appelle alors `O(event, true, continuation)`.
8. Dans cette branche, `O(...)` appelle `WyzeEventNet.u(...)` et examine l'URL renvoyée, notamment pour vérifier qu'elle utilise HTTPS.

Ce parcours établit donc un appel statique de `requestDownloadUrlV2$2` vers `Q()`, puis `O()`, et enfin `WyzeEventNet.u()` lorsque le test `h(event)` est positif.

Il ne démontre pas que ce parcours a été exécuté pour l'événement réel `GW_BE1`, ni que le serveur a renvoyé une URL.

**D. Branche alternative de requestDownloadUrlV2**

Lorsque `h(event)` est faux, la coroutine `requestDownloadUrlV2$2` examine directement `event.getFileList()` et sélectionne une entrée de type `0` dont l'URL est HTTPS.

Cette branche ne doit pas être confondue avec la branche alternative présente dans `O(...)` : dans cette dernière, le parcours de repli après `C(deviceId,eventId)` examine une entrée de type `2`.

Les deux sélections de `fileList` appartiennent à des chemins différents et utilisent des valeurs de type différentes.

**E. Limites de la conclusion**

Les deux implémentations Replay v4 — Ktor et WyzeEventNet — restent distinctes dans le code examiné.

La découverte de `requestDownloadUrlV2` établit un raccord entre cette coroutine et `WyzeEventNet.u()` dans la branche où `h(event)` est vrai. Elle ne démontre pas que le chemin Ktor appelle `WyzeEventNet.u()`, ni que les deux implémentations partagent leur mécanisme de signature.

La relation entre ce parcours de récupération d'URL et le parcours de préchargement Media3 est traitée séparément en §23.

Aucun appel réseau Wyze n'a été effectué pour cette analyse.

### 22.20 Relation avec la ressource KVS et resource_version

Deux observations statiques distinctes concernent la sélection des ressources KVS.

**Chemin ViewModel / Ktor**

Le ViewModel sélectionne une ressource dont le type est `kvs`, récupère ses bornes temporelles et transmet sa version à la méthode repository Ktor.

La valeur est lue depuis le modèle de ressource, convertie de long en entier, puis ajoutée au paramètre `resource_version` de la requête Replay v4.

**Chemin WyzeEventManager / WyzeEventNet**

La méthode `WyzeEventManager.h(event)` reconnaît les ressources de type `wvs` et `kvs`.

Pour une ressource `kvs`, le filtre examiné ne limite pas l'acceptation applicative aux seules versions 5 ou 6. La ressource KVS v3 observée pour `GW_BE1` satisfait donc ce filtre de type au niveau de l'application.

Lorsque ce filtre est positif dans `requestDownloadUrlV2$2`, le parcours passe par `Q()`, puis `O()`, qui appelle `WyzeEventNet.u()` avec la version de ressource transmise comme entier `resource_version`.

**Portée exacte**

Ces éléments établissent que :

- le chemin Ktor sait transmettre la version de la ressource sélectionnée ;
- le filtre applicatif `h(event)` ne rejette pas une ressource KVS uniquement parce que sa version vaut 3 ;
- le parcours `requestDownloadUrlV2` peut donc atteindre statiquement l'appel Replay v4 de `WyzeEventNet.u()` avec une ressource KVS v3, si les autres conditions du parcours sont satisfaites.

Ils ne démontrent pas :

- que `requestDownloadUrlV2` a effectivement été invoqué pour l'événement `GW_BE1` étudié ;
- que le serveur Replay v4 accepte la version 3 ;
- que la requête aboutit ;
- qu'une URL exploitable est renvoyée ;
- que le chemin Ktor et le chemin WyzeEventNet produisent des requêtes ou des signatures identiques.

**Conclusion :** KVS v3 passe le filtre applicatif `h(event)` dans le parcours étudié. La compatibilité serveur de cette version reste non démontrée.

### 22.21 Matrice des preuves et des limites

| Point examiné | État |
|---|---|
| `getSortParams()` ajoute un nonce temporel au JSON | Établi |
| Le JSON initial est modifié par cette insertion | Établi |
| Les clés sont ordonnées avant concaténation | Établi |
| La chaîne est construite sous forme `clé=valeur&...` | Établi |
| `sortedParams` est le message transmis au HMAC | Établi |
| `appendParams()` utilise `Uri.Builder.appendQueryParameter()` | Établi |
| Les valeurs nulles sont ignorées par `appendParams()` | Établi |
| Le nonce initial du Builder est distinct du nonce ajouté au JSON | Établi |
| `requestid` utilise deux appels MD5 imbriqués sur le nonce du Builder | Établi |
| La représentation intermédiaire du premier MD5 de `requestid` | À confirmer |
| `appinfo` utilise le nom d'application, le suffixe Android et la version | Établi |
| `phoneid` utilise le mécanisme `WpkSPUtil` | Établi |
| `Signature2` est ajouté aux en-têtes par GetBuilder | Établi |
| `Authorization` est ajouté séparément par `WyzeEventNet.u()` | Établi |
| `access_token` est ajouté par GetBuilder lorsque l'option est activée | Établi |
| `WpkSecurityUtil` transmet `appId`, `access_token` et `sortedParams` à la couche native | Établi |
| Le premier MD5 sert de clé de recherche dans la table native | Établi |
| La valeur de table est concaténée après `access_token` | Établi |
| Le second MD5 est utilisé pour dériver la clé HMAC | Établi |
| `MD5.getHash()` retourne 32 caractères hexadécimaux minuscules | Établi |
| Un autre overload retourne les 16 octets bruts | Établi |
| Le HMAC reçoit `sortedParams` comme message | Établi |
| Le HMAC reçoit le second MD5 hexadécimal comme clé | Établi |
| Le bloc interne utilise `ipad = 0x36` | Établi |
| Le bloc externe utilise `opad = 0x6a` (variante non standard) | Établi |
| Le bloc externe utilise la constante standard `0x5c` | Non : le désassemblage montre `0x6a` |
| `initKey()` traite une table statique de 508 enregistrements de `0x190` octets | Établi |
| `initKC()` traite une table distincte de deux enregistrements de `0x258` octets | Établi |
| Les maps natives de `initKey()` et `initKC()` sont distinctes | Établi statiquement |
| La reconstruction des deux enregistrements de `initKC()` donne `L = 72` | Vérifié |
| La boucle principale de `initKC()` effectue 52 itérations pour chacun de ces deux enregistrements | Vérifié |
| Les deux buffers `encoded` reconstruits sont des chaînes Base64 valides de 72 caractères | Vérifié hors ligne |
| Le décodage Base64 de ces deux chaînes produit 52 octets par enregistrement | Vérifié hors ligne |
| Le déchiffrement XXTEA des deux ciphertexts produit 48 octets par enregistrement | Vérifié hors ligne |
| Les deux sorties XXTEA respectent le contrôle de longueur natif | Vérifié hors ligne |
| Les 48 octets de chaque sortie XXTEA sont imprimables | Vérifié hors ligne |
| Le déchiffrement de la table `initKC` est déclenché par `getDataByString()` lorsque `kc_map` n'est pas initialisée | Établi statiquement |
| Le constructeur ELF réalise le déchiffrement de la table `initKC` | Non : il initialise les structures, mais pas la table |
| `JNI_OnLoad` déclenche directement `initKC()` | Non établi |
| Le déclenchement de `initKey()` est identifié | Non établi |
| `getDataByString()` effectue une seconde couche Base64 puis XXTEA sur la valeur récupérée dans `kc_map` | Établi statiquement |
| La sortie de `getDataByString()` est une URL Replay v4 exploitable | Non démontré |
| Les valeurs secrètes sont publiées dans ce journal | Non : volontairement exclues |
| `WyzeEventNet.u()` construit une requête GET vers Replay v4 | Établi statiquement |
| `WyzeEventNet.u()` ajoute les six paramètres documentés | Établi statiquement |
| `WyzeEventNet.u()` exécute le Builder et transmet la réponse à `z(Response)` | Établi statiquement |
| Le chemin HTTP 200 de `z(Response)` démontre une URL vidéo exploitable | Non démontré |
| Le serveur Wyze accepte la signature calculée | Non démontré |
| Le mécanisme est utilisé par toutes les requêtes Replay v4 | Non démontré |
| Le chemin Ktor utilise nécessairement le même mécanisme natif | Non démontré |
| La ressource KVS v3 de `GW_BE1` est acceptée par le service Replay | Non démontré |
| `requestDownloadUrlV2$2` recharge l'événement par `C(deviceId,eventId)` | Établi statiquement |
| `requestDownloadUrlV2$2` vérifie que l'événement n'est pas live | Établi statiquement |
| Le wrapper `Q()` applique la valeur par défaut `true` au booléen avec le masque observé égal à 2 | Établi statiquement |
| Lorsque `h(event)` est vrai, `requestDownloadUrlV2$2` passe par `Q()`, `O()` puis `WyzeEventNet.u()` | Établi statiquement |
| `h(event)` reconnaît les ressources de type `kvs` sans filtre limitant aux seules versions 5 ou 6 | Établi statiquement |
| Une ressource KVS v3 satisfait le filtre applicatif `h(event)` | Établi statiquement |
| La branche `h(event) == false` de `requestDownloadUrlV2$2` sélectionne un `fileList` de type 0 | Établi statiquement |
| Le repli distinct de `O()` sélectionne un `fileList` de type 2 | Établi statiquement |
| `requestDownloadUrlV2` a été exécuté pour l'événement réel GW_BE1 | Non démontré |
| Le serveur Replay v4 accepte effectivement `resource_version: 3` | Non démontré |
| Une URL renvoyée par `requestDownloadUrlV2` a été obtenue | Non démontré |
| Le parcours Media3 utilise nécessairement l'URL issue de `requestDownloadUrlV2` | Non démontré |
| Le téléchargement Media3 produit nécessairement un fichier MP4 autonome | Non démontré |
| Une URL de lecture exploitable a été obtenue | Non démontré |
| Un manifeste ou un clip a été récupéré | Non démontré |

### 22.22 Conclusion et statut au 3 décembre 2026

L'analyse statique a permis de reconstituer le mécanisme de génération de Signature2 utilisé par le chemin `WpkSignature2Service`, et de le raccorder à son appelant `WyzeEventNet.u()`.

Le mécanisme comporte les opérations distinctes suivantes :

1. Insertion d'un nonce temporel dans le JSON des paramètres.
2. Ordonnancement des clés et construction de `sortedParams`.
3. Calcul indépendant de `requestid` à partir du nonce initial du Builder.
4. Calcul de `MD5(appId)` et recherche de l'entrée correspondante dans la map native.
5. Concaténation du jeton d'accès et de la valeur applicative récupérée.
6. Second MD5 et conversion de son résultat en 32 caractères hexadécimaux minuscules.
7. Calcul du Wyze HMAC-MD5 de `sortedParams`, avec `ipad = 0x36` et `opad = 0x6a`.
8. Insertion de `Signature2` dans les en-têtes de la requête.

La fonction HMAC native ne doit pas être décrite comme un HMAC-MD5 standard : le bloc externe est XORé avec `0x6a`, et non avec la constante standard `0x5c`.

La table utilisée par `initKey` comporte 508 enregistrements espacés de `0x190` octets. L'entrée correspondant à l'identifiant applicatif étudié a été localisée en §22.14 ; le décodage Base64 et le déchiffrement XXTEA ont été examinés en §22.15.

Une seconde fonction, `initKC()`, utilise une table distincte de deux enregistrements espacés de `0x258` octets et une map native distincte.

La reconstruction des deux enregistrements a été vérifiée hors ligne : chacun produit une chaîne Base64 valide de 72 caractères, un ciphertext de 52 octets, puis une sortie XXTEA de 48 octets, entièrement imprimable. Les deux sorties respectent le contrôle de longueur de la fonction native. Les empreintes de vérification sont consignées au §22.17, sans publication des valeurs secrètes.

Le chemin d'initialisation de `initKC()` est désormais identifié : `getDataByString()` appelle cette fonction lorsque la map `kc_map` n'est pas encore initialisée. Le constructeur ELF initialise les structures nécessaires, mais ne déchiffre pas la table. `JNI_OnLoad` ne déclenche pas directement `initKC()`.

`getDataByString()` effectue ensuite une seconde couche de décodage Base64 et de déchiffrement XXTEA sur la valeur récupérée dans la map.

Le déclenchement de `initKey()` reste en revanche à établir. Il ne faut pas déduire de la découverte du chemin de `initKC()` que les deux fonctions partagent le même mécanisme d'initialisation.

Le raccord avec `WyzeEventNet.u()` établit la construction d'une requête GET vers `/app/v4/replay_url`, avec les six paramètres documentés et l'en-tête `Authorization`. La réponse est ensuite traitée par `WyzeEventNet.z(Response)`, dont les branches HTTP 200 et non-200 ne doivent pas être confondues.

Cette reconstitution ne démontre pas l'acceptation de la signature par le serveur Wyze, l'obtention d'une URL Replay v4 exploitable, ni la récupération d'un clip.

Elle ne démontre pas non plus que le chemin Ktor utilise le même mécanisme natif, ni que la ressource KVS v3 de `GW_BE1` est acceptée par le service Replay.

**Statut au 3 décembre 2026 :** chaîne Java/native de Signature2 reconstituée statiquement ; variante Wyze HMAC-MD5 identifiée avec `opad = 0x6a` ; table `initKey` de 508 entrées et table distincte `initKC` de deux entrées caractérisées ; déclenchement paresseux de initKC() depuis getDataByString() établi statiquement et reconstruction de ses deux entrées validée hors ligne ; déclenchement de initKey() encore à établir ; aucune validation serveur ; aucun appel réseau ; aucune récupération vidéo ; aucun changement de production.

La prochaine vérification statique doit déterminer le mécanisme de déclenchement de `initKey()`, puis reprendre le raccord entre le parcours de récupération d'URL et le préchargement Media3.

Les secrets, clés natives, données déchiffrées et matériaux de dérivation restent exclus du journal public.

## 23. Parcours requestDownloadUrlV2 et préchargement Media3 — 2 décembre 2026

### 23.1 Périmètre de cette analyse

Cette analyse statique complémentaire porte sur deux éléments de l'APK Wyze 3.26.0.1046 :

- le parcours `WyzeEventManager.requestDownloadUrlV2` ;
- le mécanisme de préchargement vidéo de `WyzeMediaPlayer`, fondé sur Media3.

L'objectif est de déterminer si le parcours de récupération d'une URL Replay v4 peut être relié au mécanisme de téléchargement utilisé par le lecteur.

Les éléments examinés proviennent des cross-references DEX et des extraits de méthodes analysés localement sur le Mac mini.

Aucun code de l'application n'a été exécuté. Aucun appel réseau Wyze n'a été effectué. Aucun téléchargement vidéo n'a été tenté.

### 23.2 Parcours de requestDownloadUrlV2

L'analyse de `WyzeEventManager$requestDownloadUrlV2$2` permet de reconstituer le parcours suivant :

1. La coroutine appelle `C(deviceId,eventId)` pour récupérer les données actuelles de l'événement.
2. Elle abandonne si l'événement récupéré est nul.
3. Elle vérifie que l'événement n'est pas live.
4. Elle évalue `h(event)`.
5. Lorsque `h(event)` est vrai, elle appelle le wrapper `Q(...)`.
6. `Q(...)` est un wrapper Kotlin de paramètres par défaut. Avec le masque observé égal à `2`, le booléen omis reçoit la valeur `true`.
7. `Q(...)` appelle alors `O(event,true,continuation)`.
8. Dans cette branche, `O(...)` appelle `WyzeEventNet.u(...)`.
9. Le résultat est examiné sous la forme `WyzeEventVideoUrlData`, avec notamment une vérification de l'URL HTTPS.

Le parcours statique est donc :

```text
requestDownloadUrlV2$2
    -> C(deviceId,eventId)
    -> vérification événement non-live
    -> h(event)
    -> Q(event, booléen par défaut true)
    -> O(event, true, continuation)
    -> WyzeEventNet.u(...)
    -> WyzeEventVideoUrlData
```

Cette chaîne établit un raccord entre `requestDownloadUrlV2$2` et le chemin natif `WyzeEventNet.u()` lorsque le test `h(event)` est positif.

Elle ne démontre pas que cette coroutine a été exécutée pour l'événement réel `GW_BE1`, ni que le serveur a renvoyé une URL.

### 23.3 Filtre applicatif des ressources KVS

La méthode `WyzeEventManager.h(event)` reconnaît les ressources de type `wvs` et `kvs`.

Pour une ressource de type `kvs`, le filtre examiné ne limite pas l'acceptation applicative aux seules versions 5 ou 6.

La ressource KVS v3 observée pour `GW_BE1` satisfait donc ce filtre de type au niveau de l'application.

Lorsque ce filtre est positif, `requestDownloadUrlV2$2` peut atteindre le parcours `Q()` → `O()` → `WyzeEventNet.u()`.

Cette conclusion porte uniquement sur le filtre applicatif. Elle ne prouve pas que le serveur Replay v4 accepte `resource_version: 3`.

### 23.4 Distinction entre les deux branches de fileList

Deux parcours alternatifs doivent être distingués.

**Branche de requestDownloadUrlV2$2 lorsque `h(event)` est faux**

La coroutine examine directement `event.getFileList()` et sélectionne une entrée de type `0` dont l'URL est HTTPS.

**Branche de repli dans O()**

Dans le parcours distinct de `O()`, après récupération ou rafraîchissement de l'événement par `C(deviceId,eventId)`, la branche alternative examine `fileList` et sélectionne une entrée de type `2` dont l'URL est HTTPS.

Ces deux sélections ne sont pas interchangeables :

- type `0` : branche alternative directement présente dans `requestDownloadUrlV2$2` ;
- type `2` : branche alternative de `O()`.

Il ne faut pas fusionner ces deux chemins dans une description unique du mécanisme de repli.

### 23.5 Callback de requestDownloadUrlV2

La coroutine `WyzeEventManager$requestDownloadUrlV2$1` contient notamment les champs associés à :

- `deviceId` ;
- `eventId` ;
- `SimpleCallback`.

Le code examiné comprend également une méthode de callback recevant un `SimpleCallback` et un `WyzeEventVideoUrlData`.

Ces éléments indiquent l'existence d'un raccord callback autour du résultat de récupération d'URL.

En revanche, le parcours complet entre ce callback, son appelant concret et le consommateur final de l'URL n'est pas encore suffisamment établi.

Il reste notamment à déterminer :

- où `requestDownloadUrlV2` est déclenché ;
- quelle méthode implémente le callback effectif ;
- comment `WyzeEventVideoUrlData` est transmis au lecteur ou à un autre consommateur ;
- si ce parcours est utilisé pour le préchargement Media3.

Aucune relation directe avec `WyzeMediaPlayer.preloadEvent` ne doit être affirmée à ce stade.

### 23.6 Parcours de préchargement Media3

L'analyse de `WyzeMediaPlayer` a mis en évidence un mécanisme de téléchargement préalable de médias pour les événements non live.

**A. Création du téléchargeur**

La méthode `createDownloader(Uri,String)` :

- construit un `DownloadRequest` à partir de l'URI et de la clé fournie ;
- utilise `DefaultDownloaderFactory` de Media3 ;
- retourne un objet `Downloader`.

La méthode `createDownloadCacheFactory(String)` construit une chaîne de données reposant sur OkHttp et `CacheDataSource`.

**B. Déclenchement du préchargement**

La méthode `preloadEvent(PlayBackConfig,long,long)` vérifie notamment :

- que le lecteur n'a pas été libéré ;
- que l'événement n'est pas live ;
- que l'événement n'est pas déjà en cours de lecture ou de préchargement ;
- qu'un répertoire de cache est disponible.

Elle lance ensuite la coroutine `preloadEvent$1`.

**C. Récupération de l'URI et téléchargement**

La coroutine `preloadEvent$1` :

1. appelle `KvsViewModel.getPlayableMediaOrNull(eventId,event.getMac())` ;
2. vérifie que le résultat est un objet `IMedia` et qu'une URI est disponible ;
3. appelle `createDownloader(uri,eventId)` ;
4. affecte le téléchargeur à `currentDownloader` ;
5. installe un listener de progression ;
6. appelle `Downloader.download(progressListener)`.

Le parcours établi est donc :

```text
WyzeMediaPlayer.preloadEvent(...)
    -> preloadEvent$1
    -> KvsViewModel.getPlayableMediaOrNull(eventId,mac)
    -> IMedia
    -> IMedia.getUri()
    -> createDownloader(uri,eventId)
    -> Downloader.download(...)
```

**D. Origine de l'URI exposée par IMedia**

L'adaptateur `KvsViewModelKt.IMedia(EventData)` construit un objet `IMedia` dont `getUri()` appelle :

```text
EventPagingSourceKt.getVideoUrl(EventData)
```

Le parcours de préchargement obtient donc son URI à travers :

```text
getPlayableMediaOrNull(...)
    -> IMedia.getUri()
    -> EventPagingSourceKt.getVideoUrl(EventData)
```

Le corps complet de `KvsViewModel.getPlayableMediaOrNull` et la provenance de l'URI doivent encore être examinés pour établir le mécanisme exact de résolution de cette URL.

### 23.7 Ce que le préchargement Media3 démontre — et ne démontre pas

**Établi statiquement :**

- Wyze possède un parcours de préchargement pour les événements non live.
- Ce parcours demande un média jouable à `KvsViewModel`.
- L'objet `IMedia` expose une URI par `getUri()`.
- L'URI est obtenue via `EventPagingSourceKt.getVideoUrl(EventData)`.
- Un `Downloader` Media3 est construit à partir de cette URI.
- La méthode `Downloader.download(...)` est appelée.
- Un cache fondé sur OkHttp et `CacheDataSource` est prévu dans le lecteur.

**Non démontré :**

- que l'URI utilisée par Media3 provient de `requestDownloadUrlV2` ;
- que `EventPagingSourceKt.getVideoUrl(EventData)` utilise `WyzeEventNet.u()` ;
- que le chemin Media3 utilise le chemin Ktor ;
- que l'URI désigne un fichier MP4 directement téléchargeable ;
- que le téléchargement Media3 produit nécessairement un fichier MP4 autonome ;
- que les données téléchargées sont des fragments DASH, un manifeste HLS/DASH ou un autre format ;
- que le préchargement a été déclenché pour l'événement `GW_BE1` étudié.

La présence de Media3 `Downloader` prouve l'existence d'un mécanisme de téléchargement de média dans l'application. Elle ne suffit pas à caractériser le format exact des données ni à démontrer une récupération vidéo autonome depuis SERVOR.

### 23.8 Prochaine vérification statique

La prochaine étape doit porter sur le raccord entre la résolution de l'URI et le préchargement Media3.

Ordre recommandé :

1. Examiner le corps complet de `KvsViewModel.getPlayableMediaOrNull(eventId,mac)` et de sa coroutine `$2`.
2. Examiner `EventPagingSourceKt.getVideoUrl(EventData)` et identifier précisément le champ ou la méthode dont provient l'URI.
3. Remonter les appelants de `requestDownloadUrlV2` et le callback `SimpleCallback`.
4. Déterminer si le résultat `WyzeEventVideoUrlData` alimente directement, indirectement ou pas du tout `EventData` / `getVideoUrl`.
5. Comparer les conditions de sélection de média dans le parcours de lecture et dans le parcours de préchargement.
6. Rechercher si le type de média est déduit de l'URI ou imposé explicitement au téléchargeur.
7. Conserver les preuves de classe, méthode, offset et extrait DEX pour chaque raccord.

Cette vérification doit rester statique et locale.

Aucun appel réseau Wyze, aucune demande de replay et aucun téléchargement de vidéo ne sont autorisés par cette analyse.

### 23.9 Conclusion au 2 décembre 2026

L'analyse statique a établi un parcours `requestDownloadUrlV2$2` qui, lorsque le filtre `h(event)` est positif, passe par `Q()`, `O()` puis `WyzeEventNet.u()` pour obtenir un résultat `WyzeEventVideoUrlData`.

Le filtre `h(event)` accepte une ressource KVS sans restriction aux seules versions 5 ou 6. La ressource KVS v3 de `GW_BE1` satisfait donc le filtre applicatif examiné, sans que l'acceptation par le serveur soit démontrée.

Un parcours distinct de préchargement Media3 a également été reconstitué : il obtient un média jouable via `KvsViewModel`, récupère une URI à travers `IMedia.getUri()` et `EventPagingSourceKt.getVideoUrl(EventData)`, puis appelle `Downloader.download(...)`.

**Le raccord entre `requestDownloadUrlV2` et l'URI consommée par Media3 reste à établir.** Le format exact des données téléchargées et l'existence d'un MP4 autonome ne sont pas démontrés.

**Statut :** progrès d'analyse statique uniquement ; aucun appel réseau Wyze ; aucune URL réelle obtenue ; aucun clip téléchargé ; aucune modification de production.

### 23.10 Parcours Cam Plus : getKvsEventUrl → WyzeEventManager.P() → O() — 2 décembre 2026
#### 1. Définition DEX de P()

La recherche des références à `WyzeEventManager.P()` a permis de retrouver sa définition dans `base-classes14.txt`.

Signature :

```java
P(WyzeEventData, SimpleCallback): void
```

Adresse DEX : `130df8`.

La méthode :
- récupère le contexte de coroutine ;
- construit `WyzeEventManager$requestVideoUrl$1`, en lui transmettant l'événement et le callback ;
- lance cette coroutine avec `yu3.d(...)` ;
- retourne immédiatement.

Il ne s'agit donc pas d'un appel réseau direct dans `P()`.

#### 2. Corps de la coroutine requestVideoUrl$1

La méthode `invokeSuspend()` de `WyzeEventManager$requestVideoUrl$1` fournit le raccord décisif.

À l'adresse DEX `12f176`–`12f182`, elle :
- récupère le singleton `WyzeEventManager.a` ;
- récupère le champ `$event` ;
- appelle explicitement :

```java
WyzeEventManager.O(event, true, continuation)
```

La coroutine récupère ensuite le résultat `WyzeEventVideoUrlData`.

Elle crée un `Handler` associé au `Looper` principal et poste le callback sur ce thread.

La méthode statique `a(WyzeEventVideoUrlData, SimpleCallback)` contrôle le résultat :
- si `error == 0` et que `URLUtil.isHttpsUrl(url)` est vrai, elle appelle `onSuccess(data)` ;
- sinon, elle appelle `onError(error, "")`.

La chaîne d'appel est donc désormais démontrée :

```text
WssCpEventHelper.getKvsEventUrl()
  → WyzeEventManager.P(event, callback)
    → WyzeEventManager$requestVideoUrl$1
      → WyzeEventManager.O(event, true)
        → WyzeEventVideoUrlData
      → callback sur le thread principal
```

#### 3. Conséquence pour GW_BE1 / KVS3 — en attente de réconciliation

Le raccord `P()` → `O(event,true)` est établi statiquement.

En revanche, le comportement de `WyzeEventManager.h(event)` doit encore être réconcilié avec les analyses antérieures documentées en §§22.19, 22.20 et 23.3.

Deux conclusions contradictoires figurent actuellement dans le rapport :

- une première analyse indique que les ressources `kvs` sont acceptées sans restriction aux seules versions 5 ou 6 ;
- une autre interprétation indique que KVS v3 est rejetée par ce filtre.

La branche effectivement suivie par l'événement GW_BE1 (`resource_type=kvs`, `resource_version=3`) ne peut donc pas encore être affirmée.

Il faut vérifier le corps DEX exact de `h(event)` et les instructions conditionnelles de `O()` avant de conclure entre :
- l'appel à `WyzeEventNet.u()` pour Replay v4 ;
- le parcours alternatif de `fileList`, avec sélection d'une entrée de type 2.

Aucune conclusion définitive sur la voie Cam Plus de GW_BE1 KVS3 n'est retenue à ce stade.

#### 4. Distinction avec requestDownloadUrlV2

Les deux parcours doivent rester distincts dans l'analyse :

- `WssCpEventHelper.getKvsEventUrl()` → `P()` → `O()` : le raccord d'appel est démontré ; la branche interne effectivement suivie pour KVS3 reste à confirmer.
- `requestDownloadUrlV2` : sa branche alternative lorsque `h(event)` est faux sélectionne une entrée `fileList` de type 0.

La branche alternative de `O()` sélectionne, quant à elle, une entrée `fileList` de type 2.

Ces deux sélections sont distinctes. Leur application effective à l'événement GW_BE1 dépend de la résolution préalable du filtre `h(event)`.

#### Conclusion corrigée — KVS3 accepté par `WyzeEventManager.h()`

L'examen du bytecode brut de `base-classes14.dex` résout la contradiction précédente.

- `WyzeEventManager.h(WyzeEventData)` : adresse `12f2dc`, classe DEX n°773.
- La méthode vérifie d'abord `resourceType == "wvs"` et renvoie `true` dans ce cas.
- Pour `resourceType == "kvs"`, elle teste également les versions 5 et 6. Toutefois, si la version n'est ni 5 ni 6, l'exécution ne renvoie pas `false` : elle poursuit jusqu'à un second test de `resourceType == "kvs"`, qui renvoie `true`.
- Le test des versions 5/6 n'est donc pas un filtre d'exclusion des autres versions KVS.

Pour l'événement `GW_BE1`, dont `resource_type=kvs` et `resource_version=3`, `h(event)` renvoie donc `true`.

**Chaîne Cam Plus démontrée :**

1. `WyzeEventManager.P(event, callback)` — adresse `130df8` — lance `WyzeEventManager$requestVideoUrl$1`.
2. La coroutine `invokeSuspend()` — adresse `12f134` — appelle explicitement `O(event, true, continuation)` à `12f182`.
3. `O(event, true)` — adresse `130348` — appelle `h(event)` à `13046e`.
4. Pour KVS3, `h(event)` renvoie `true`. `O()` emprunte donc la branche Replay v4 et appelle `WyzeEventNet.u()` à `130502`, en transmettant notamment `resourceVersion` obtenu depuis `eventResources`.
5. La branche alternative de `O()`, qui rafraîchit l'événement puis recherche une URL HTTPS dans `fileList` de type `2`, n'est pas empruntée dans ce cas.

**Conclusion :** le chemin applicatif `GW_BE1 / KVS3 → P() → requestVideoUrl$1 → O() → h() → WyzeEventNet.u()` est confirmé statiquement. Cela démontre que l'application est conçue pour tenter Replay v4 avec la version 3. Cela ne démontre pas encore qu'une réponse positive du serveur est obtenue pour cet événement réel : aucune exécution réseau ni URL de lecture n'a été vérifiée dans cette analyse.

**Références DEX :**
- `h()` : `12f2dc`, instructions décisives `12f30e–12f35c`.
- `P()` : `130df8`.
- Coroutine `requestVideoUrl$1` : `12f134`, appel à `O()` à `12f182`.
- `O()` : `130348`, appel à `h()` à `13046e`, appel Replay v4 à `130502`, branche alternative `fileList type 2` à partir de `1305e4`.

## 24. FICHE DE REPRISE AUTONOME — ÉTAT AU 2 DÉCEMBRE 2026

### 24.1. Objet et priorité du projet

Objectif principal : mettre en place sur le NAS Synology SERVOR un archivage automatique des vidéos d'événements cloud Wyze Cam Plus / Web View de la sonnette **GW_BE1 — Sonnette Grille**, avant leur expiration de la rétention cloud (environ 15 jours).

Le résultat recherché n'est pas simplement de reconstituer une API ou de produire une URL théorique : il faut parvenir à récupérer effectivement une vidéo d'événement de la sonnette, la télécharger, vérifier son intégrité et la conserver sur le NAS.

Périmètre actuel :
- Uniquement la sonnette GW_BE1 / Sonnette Grille.
- Les deux anciennes Outdoor Cams sont hors périmètre tant qu'elles ne sont pas réparées et que leur intégration n'a pas été explicitement autorisée.
- Pas de flux permanent, RTSP, ONVIF, WebRTC, capture continue ou surveillance permanente.
- Le fonctionnement final doit être centralisé sur le NAS autant que possible, sans intervention régulière dans l'application Wyze ou dans un navigateur.

### 24.2. Règles impératives de travail

Ces règles s'appliquent à tout assistant reprenant le projet, y compris ChatGPT, Claude, Gemini ou un autre outil.

1. **Aucun appel réseau vers Wyze sans autorisation explicite préalable.** La reconstitution statique actuelle ne constitue pas une autorisation de tester l'API.
2. Aucun téléchargement de vidéo, aucune demande de replay et aucune expérimentation susceptible de solliciter le compte Wyze sans accord explicite.
3. Aucune modification de production sur SERVOR, DSM, Docker, les montages NAS ou les services existants sans validation explicite.
4. Aucune installation de logiciel ou d'outil sans autorisation.
5. Analyse de l'APK et de la bibliothèque native hors ligne uniquement. Ne jamais exécuter `libwyze_olive-lib.so`.
6. Ne jamais publier de jeton, mot de passe, clé, valeur native reconstituée, matériau de dérivation, contenu Base64 sensible ou donnée permettant de reproduire les secrets de signature.
7. Ne pas confondre les conclusions statiques avec des résultats obtenus par exécution réelle.
8. Ne pas considérer un MP4 synthétique comme la preuve qu'une vidéo Wyze réelle a été récupérée ou reconstruite.
9. Ne pas supposer qu'une ancienne commande, une ancienne réponse ou un ancien état local est encore valable. Vérifier avant de poursuivre.
10. L'utilisateur conserve la maîtrise des modifications du dépôt GitHub et des commits. Ne pas modifier le dépôt sans demande explicite.

### 24.3. Environnement de travail

**Mac mini**
- Nom : `minimac`.
- Machine Apple Silicon, décrite par l'utilisateur comme M5 Pro, 64 Go de mémoire, SSD 512 Go.
- Compte utilisateur : `florian`.
- Répertoire principal de l'audit APK :
  `$HOME/wyze-apk-audit-2026-11-25`
- Cross-references DEX :
  `$HOME/wyze-apk-audit-2026-11-25/dex-work/crossrefs/`
- Dossier de preuves Replay v4 :
  `$HOME/wyze-apk-audit-2026-11-25/evidence-replay-v4`
- Bibliothèque native extraite :
  `/tmp/libwyze_olive-lib.so`
- Attention : `/tmp` est temporaire. Ne pas considérer son contenu comme une archive durable.

**Téléphone de référence**
- Vivo 2006NG.
- APK Wyze 3.26.0.1046, versionCode 62746.
- Installation auditée le 25 novembre 2026.
- Les fichiers APK et DEX locaux doivent être vérifiés avant toute nouvelle analyse.

**NAS**
- Nom : SERVOR.
- Synology DS1525neo+.
- DSM 7.4.1 build 90080.
- Adresse LAN : `192.168.1.103`.
- Dossier d'archive cible :
  `/volume1/Wyze-Archive`
- Aucun changement de production ne doit être entrepris sans accord.

### 24.4. Référentiel documentaire

Rapport central :
`https://github.com/testuflo-ft/docs-serveur-ia/blob/main/wyze/WYZE-AUDIT-SONNETTE-GRILLE.md`

État de la version source consultée avant les présentes modifications :
- Branche : `main`.
- SHA du fichier : `e20b915955576bb457acd0d1c1ed9742358b2917`. (version précédente étant donné que je vais sauver ce fichier et que le SHA va changer !)
- Taille : 5 336 lignes.
- Dernière section technique de cette version : §22.22.
- Dernière section de reprise de cette version : §23.

**Important :** ce SHA identifie la version consultée avant les modifications documentaires du 2 décembre 2026. Il ne correspondra plus au fichier après leur intégration.

À chaque nouvelle reprise, récupérer la version actuelle du rapport et relever son SHA avant de travailler.

La nouvelle section §23 documente les résultats statiques concernant `requestDownloadUrlV2`, le filtre KVS et le préchargement Media3. La présente fiche §24 doit être lue en tenant compte de cette section, qui contient les conclusions les plus récentes sur ces parcours.

Les preuves détaillées sont dans le rapport et dans le dossier local `evidence-replay-v4`. Les fichiers locaux doivent être vérifiés par leur présence et leurs empreintes avant d'être utilisés comme preuves.

### 24.5. Résultats établis — analyse statique

Les éléments suivants sont établis par l'analyse de l'APK Wyze 3.26.0.1046 et de sa bibliothèque native.

**A. Ressource KVS**
- Le serializer `Lepu$a` enregistre le champ de version comme deuxième élément de sérialisation (index 1 selon l'ordre d'enregistrement) ; son nom JSON exact n'est pas identifié.
- `Lepu.g()` retourne cette valeur sous forme de `long`.
- Le ViewModel la convertit en `int` avant de la transmettre au repository.
- La valeur est transmise comme paramètre `resource_version`.
- La sélection du chemin KVS est conditionnée par `Lepu.f() == "kvs"`.

**B. Chemin Ktor**
- L'implémentation `EventGroupRepositoryRemoteImplementation` construit une requête vers :
  `https://kvs-service.wyzecam.com/app/v4/replay_url`
- Les paramètres identifiés sont :
  `device_id`, `product_model`, `start_time`, `end_time`, `is_live`, `resource_version`.
- Un en-tête Authorization est ajouté.
- Le paramètre `resource_version` est converti en chaîne par le mécanisme Ktor.
- La réponse est désérialisée en `KvsReplayUrlResponse`, avec les champs `code`, `message` et `data`.
- Le chemin attend `code == 1` et une valeur `data` non vide pour produire un résultat positif.

**C. Chemin WyzeEventNet**
- `WyzeEventNet.u(String,String,long,long,boolean,int)` construit également une requête Replay v4.
- Il utilise le même endpoint `/app/v4/replay_url`.
- Il ajoute les paramètres de requête identifiés et un en-tête Authorization.
- La réponse passe par `WyzeEventNet.z(Response)`.
- Le traitement des réponses HTTP 200 et non-200 est analysé : l'extraction de `data` intervient dans la branche HTTP 200 lorsque le code applicatif vaut `1` ; la branche non-200 n'extrait pas ce champ.
- Cette analyse statique ne démontre pas qu'une URL exploitable a été renvoyée par le serveur.

**D. Signature2**
- Le chemin de construction de la signature a été suivi dans `GetBuilder.build()`, `WpkSignature2Service`, `WpkSecurityUtil` et la bibliothèque native.
- La fonction native `getSignatureByString` a été désassemblée.
- `getSortParams(JSONObject)` trie les clés et construit la chaîne `sortedParams`, transmise comme message au HMAC.
- Le secret applicatif est recherché dans une map native à partir de `MD5(appId)`, puis concaténé après `access_token`.
- Le second MD5 fournit une chaîne hexadécimale minuscule de 32 caractères utilisée comme clé HMAC.
- La fonction native `hmac<MD5>` utilise `ipad = 0x36` et `opad = 0x6a` : il s'agit d'une variante Wyze non standard, et non du HMAC-MD5 standard.
- `initKey` traite une table de 508 enregistrements. Son mécanisme de déclenchement et le moment où la map qu'elle initialise devient disponible restent à déterminer.
- `initKC()` traite une table distincte de deux enregistrements et initialise une autre map, utilisée par `getDataByString()`.
- Le déclenchement de `initKC()` est désormais établi : `getDataByString()` appelle cette fonction lorsque la map `kc_map` n'est pas encore initialisée. Il s'agit d'une initialisation différée, à la première utilisation de ce chemin.
- Ni `JNI_OnLoad` ni le constructeur ELF ne déclenchent directement cette reconstruction de la table `initKC`.
- Les deux mécanismes d'initialisation sont donc distincts. Aucun élément établi ne permet, à ce stade, d'affirmer que `initKC()` intervient dans le calcul de Signature2.
- Les secrets, valeurs déchiffrées et matériaux permettant de reproduire les clés ne doivent pas être recopiés dans ce document public.

Les détails, offsets et limites de preuve figurent en §§22.14 à 22.17.

**E. Parcours requestDownloadUrlV2 et Media3 — analyse du 2 décembre 2026**

- `requestDownloadUrlV2$2` recharge l'événement via `C(deviceId,eventId)`.
- La coroutine vérifie que l'événement n'est pas live.
- Lorsque `h(event)` est vrai, elle passe par `Q()`, puis `O()`, puis `WyzeEventNet.u()`.
- Le filtre `h(event)` reconnaît les ressources `kvs` sans limiter l'acceptation applicative aux seules versions 5 ou 6.
- La ressource KVS v3 satisfait donc le filtre applicatif étudié.
- `WyzeMediaPlayer.preloadEvent` possède un parcours de préchargement non-live utilisant Media3 `Downloader`.
- Ce parcours récupère un média jouable via `KvsViewModel.getPlayableMediaOrNull`.
- L'objet `IMedia` expose son URI via `EventPagingSourceKt.getVideoUrl(EventData)`.
- Le téléchargeur Media3 appelle ensuite `Downloader.download(...)`.

Les preuves et les limites de ces conclusions sont détaillées en §23.

### 24.6. Ce qui n'est PAS démontré

Les points suivants restent ouverts et ne doivent pas être présentés comme acquis :

1. Le succès d'une requête Replay v4 avec les paramètres d'un événement réel de la sonnette.
2. La validité de la signature reconstruite auprès du serveur Wyze.
3. L'acceptation effective de `resource_version: 3` par le serveur Replay v4.
4. L'exécution réelle de `requestDownloadUrlV2` pour l'événement GW_BE1 étudié.
5. L'obtention d'une URL Replay v4 exploitable.
6. La durée de validité d'une éventuelle URL de replay.
7. Le raccord entre le résultat `WyzeEventVideoUrlData` de `requestDownloadUrlV2` et l'URI consommée par le préchargement Media3.
8. Le rôle exact de `EventPagingSourceKt.getVideoUrl(EventData)` dans la résolution de cette URI.
9. Le format réel des données téléchargées par Media3 : fichier direct, manifeste, fragments ou autre mécanisme.
10. La production d'un fichier MP4 autonome par le parcours Media3.
11. La reconstruction complète et la validation d'un MP4 à partir d'une vidéo Wyze réelle.
12. La possibilité d'effectuer l'ensemble du processus de manière autonome depuis SERVOR.
13. La signification fonctionnelle exacte des deux valeurs finales produites par la première couche de `initKC()`, au-delà de leur insertion dans la map et de leur utilisation ultérieure par `getDataByString()`.

**Une analyse statique, même complète, ne démontre ni l'acceptation d'une requête par le serveur, ni l'obtention d'une vidéo réelle.**

Les conclusions établies et leurs limites sont détaillées en §§22 et 23.

### 24.7. Prochaine étape technique recommandée

L'analyse de la bibliothèque native `libwyze_olive-lib.so` et du lecteur Replay a permis de résoudre plusieurs questions, mais trois axes restent ouverts.

**Priorité 1 — examiner le callback StoryViewer et les demandes concurrentes**

Les trois effets Compose sont désormais analysés en §25.

La prochaine étape consiste à :

1. Identifier précisément le callback transmis comme `$onRequestVideoUrl`.
2. Remonter jusqu'à son implémentation dans le ViewModel.
3. Vérifier si plusieurs demandes portant sur le même couple `event_id` / `device_id` sont dédupliquées.
4. Identifier les éventuelles annulations ou substitutions de demandes.
5. Déterminer si la demande anticipée pour l'événement suivant peut être conservée et réutilisée lorsque cet événement devient courant.

Ne pas assimiler une invocation du callback à une requête HTTP : cette relation doit être démontrée dans le code en aval.

**Priorité 2 — terminer l'analyse de l'initialisation native**

La question de `initKC()` est résolue : `getDataByString()` déclenche son initialisation si nécessaire.

La question de `initKey` reste ouverte :

1. Identifier le mécanisme qui déclenche `initKey`.
2. Examiner les références indirectes, pointeurs de fonction et mécanismes d'initialisation différée.
3. Déterminer à quel moment la map utilisée par `getSignatureByString()` devient disponible.

Ne pas confondre `initKey` et `initKC()` : ces fonctions alimentent des structures distinctes.

**Priorité 3 — terminer le raccord avec Media3**

1. Examiner le corps complet de `KvsViewModel.getPlayableMediaOrNull(eventId,mac)` et de sa coroutine `$2`.
2. Examiner `EventPagingSourceKt.getVideoUrl(EventData)` et identifier précisément la provenance de l'URI.
3. Remonter les appelants de `requestDownloadUrlV2` et le callback `SimpleCallback`.
4. Déterminer si `WyzeEventVideoUrlData` alimente directement ou indirectement le parcours `EventData` / `getVideoUrl`.
5. Comparer les conditions de sélection de média dans le parcours de lecture et dans le parcours de préchargement.
6. Identifier si le format de média est déduit de l'URI ou imposé explicitement au téléchargeur.

Ne pas relancer une comparaison générale entre Ktor et `WyzeEventNet.u()` sans nouvel élément : les deux chemins et leurs limites sont documentés en §25.

**Priorité 4 — examiner statiquement le renouvellement de jeton Ktor**

Identifier les conditions exactes du traitement `handle2001OrAccessTokenError` et du déclenchement de `triggerRefreshToken`.

Cette analyse doit rester strictement statique. Aucun renouvellement de jeton ne doit être déclenché pendant les essais courants.

**Limites opérationnelles**

Ne pas exécuter la bibliothèque native, lancer de requête réseau Wyze ou modifier le NAS sans accord explicite de l'utilisateur.

### 24.8. Objectif opérationnel à terme

Une fois l'analyse statique suffisamment consolidée et après autorisation explicite de l'utilisateur, le parcours de validation pourra être envisagé par étapes :

1. Sélectionner un événement réel récent de `GW_BE1`.
2. Vérifier ses paramètres et ses ressources à partir des données déjà disponibles.
3. Préparer une requête Replay v4 conforme au comportement de l'application.
4. Effectuer, si autorisé, un unique test contrôlé et documenté.
5. Vérifier la réponse HTTP et son contenu sans publier de données sensibles.
6. Si une URL est renvoyée, déterminer le mécanisme de récupération vidéo et ses contraintes de validité.
7. Télécharger un seul clip, uniquement après validation explicite.
8. Vérifier le fichier avec `ffprobe`, puis contrôler son décodage.
9. Documenter les résultats avant d'envisager une automatisation.
10. Tester ensuite le stockage et l'archivage sur un emplacement de laboratoire, avant toute intégration à la production NAS.

Le premier objectif opérationnel est modeste mais décisif : **obtenir et valider une seule vidéo réelle de la Sonnette Grille.** L'automatisation et les autres caméras viennent après.

### 24.9. Protocole de reprise par un nouvel assistant

À chaque nouvelle session :

1. Lire intégralement la présente fiche §24, puis la section technique récente §23.
2. Récupérer la version actuelle du rapport GitHub et relever son SHA.
3. Lire les dernières sections du rapport, en particulier §§21 à 23, ainsi que les éventuelles sections ajoutées après la présente fiche.
3 bis. Lire également la §25, qui contient les conclusions les plus récentes sur Replay Ktor et les effets Compose du StoryViewer.
4. Comparer les conclusions récentes avec celles de cette fiche. En cas de contradiction, privilégier les preuves les plus récentes et les plus directement vérifiables.
5. Vérifier la présence des fichiers locaux nécessaires avant de demander à l'utilisateur de les rechercher.
6. Vérifier les empreintes des fichiers de preuve lorsqu'elles sont disponibles.
7. Identifier clairement la machine concernée avant de proposer une commande : Mac mini ou SERVOR.
8. Ne pas installer d'outil. Vérifier d'abord les outils déjà présents.
9. Présenter le constat actuel et proposer une seule commande ou une seule action à la fois.
10. Attendre le résultat de l'utilisateur avant de poursuivre.
11. Consigner toute nouvelle conclusion dans le rapport avec sa preuve, son niveau de certitude et ses limites.
12. Ne jamais prétendre qu'une opération réseau, un téléchargement ou une modification a été effectué si ce n'est pas le cas.

### 24.10. Principe directeur

La reconstitution statique doit continuer à distinguer les différents parcours de l'application Wyze.

Les acquis et les limites sont désormais les suivants :

**Signature native :**
- le mécanisme de Signature2 est reconstitué statiquement ;
- `initKey` et `initKC()` alimentent des structures distinctes ;
- le déclenchement de `initKey` reste à établir.

**Replay v4 :**
- le chemin Ktor standard est raccordé depuis `EventGroupViewModel.fetchVideoUrl$2` jusqu'à `getKvsReplayUrl$1` ;
- le chemin Ktor standard est distingué de `WyzeEventNet.u()` ;
- l'absence d'`appid` dans le chemin Ktor étudié conduit l'intercepteur à ignorer la génération de Signature2 ;
- le contrat de réponse Ktor est identifié, mais aucune réponse positive réelle n'a été obtenue.

**StoryViewer :**
- trois effets Compose distincts demandent une URL pour l'événement courant ou l'événement suivant ;
- leurs clés et conditions de relancement sont identifiées ;
- une possible double invocation du callback pour l'événement courant est établie au niveau du code ;
- la déduplication éventuelle par le ViewModel reste à examiner.

**Media3 :**
- le parcours de préchargement a été identifié ;
- son raccord complet avec le résultat de Replay v4 reste à démontrer.

Il faut toujours distinguer :
- la sélection applicative d'une ressource KVS ;
- la construction d'une requête Replay v4 ;
- la génération éventuelle de Signature2 ;
- l'acceptation de la requête par le serveur ;
- l'obtention d'une URL réelle ;
- le téléchargement des données vidéo ;
- la reconstruction d'un MP4 autonome.

**État au 9 décembre 2026 :** Signature2 reconstituée statiquement, initialisation de `initKey` encore ouverte ; chemin Replay Ktor standard raccordé ; différence avec `WyzeEventNet.u()` établie ; trois effets Compose StoryViewer analysés ; déduplication des demandes par le ViewModel non établie ; raccord complet avec Media3 toujours ouvert ; aucune URL réelle obtenue ; aucun clip téléchargé ; aucun appel réseau Wyze supplémentaire ; aucun renouvellement de jeton ; aucune modification de production.

La prochaine étape prioritaire est d'examiner le callback StoryViewer et son traitement par le ViewModel, puis de poursuivre le raccord avec Media3. L'analyse de `initKey` reste un axe parallèle.

## 25. Complément d'analyse statique — chemin Replay Ktor et effets Compose du StoryViewer — 9 décembre 2026

### 25.1. Périmètre et méthode

Cette étape complète les analyses des §§22 et 23 à partir des dumps DEX de l'APK Wyze 3.26.0.1046 (versionCode 62746).

L'analyse porte sur :

- le raccord complet entre `EventGroupViewModel.fetchVideoUrl$2` et l'implémentation Ktor de Replay v4 ;
- la génération éventuelle de `Signature2` dans ce parcours ;
- la distinction avec l'implémentation `WyzeEventNet.u()` ;
- les trois effets Compose du `StoryViewerScreenKt` qui déclenchent le callback de demande d'URL vidéo.

Aucune bibliothèque native n'a été exécutée. Aucun appel réseau Wyze n'a été effectué. Aucun jeton n'a été renouvelé et aucune vidéo n'a été téléchargée.

### 25.2. Chaîne d'appel complète du chemin Replay Ktor standard

Le raccord précédemment incomplet entre le ViewModel et l'implémentation Ktor est désormais établi.

Chaîne d'appel :

```text
EventGroupViewModel.fetchVideoUrl$2
    -> kwc.f(...)
    -> Liwc.f(...)
    -> EventGroupRepositoryRemoteImplementation.f(...)
    -> EventGroupRepositoryRemoteImplementation$getKvsReplayUrl$1
    -> GET /app/v4/replay_url
```

La coroutine `getKvsReplayUrl$1` construit une requête vers :

```text
https://kvs-service.wyzecam.com/app/v4/replay_url
```

Les paramètres de requête identifiés sont :

- `device_id`
- `product_model`
- `start_time`
- `end_time`
- `is_live`
- `resource_version`

Le chemin de lecture standard transmet `is_live=false`.

Un en-tête `Authorization` est ajouté à la requête.

Le paramètre `resource_version` est transmis sous forme d'entier depuis le ViewModel, puis sérialisé dans les paramètres de requête Ktor. Pour l'événement étudié, la valeur propagée est `3`.

Le raccord entre le ViewModel, les wrappers intermédiaires et la coroutine du repository est donc établi statiquement. Il ne s'agit plus d'une simple concordance de signatures de méthodes.

### 25.3. Signature2 : distinction entre le chemin Ktor et WyzeEventNet

Il est nécessaire de distinguer deux implémentations qui utilisent le même endpoint Replay v4.

**A. Chemin Ktor standard**

Le chemin `EventGroupRepositoryRemoteImplementation$getKvsReplayUrl$1` construit la requête avec Authorization et les six paramètres décrits en §25.2.

Aucun paramètre `appid` n'est transmis explicitement par cette méthode.

L'intercepteur Ktor commun appelle `KtorDiModuleInterceptUtilKt.d(...)` en lui transmettant notamment la valeur de l'en-tête `appid`.

Dans cette fonction, lorsque `appid` est nul ou vide, le traitement de génération de Signature2 est ignoré. Le code journalise alors le message :

```text
is null or empty, skip generate signature 2 process
```

L'examen de la configuration Ktor étudiée n'a pas mis en évidence d'ajout automatique d'`appid` dans `defaultRequest`.

**Conclusion limitée au parcours étudié :** le chemin Ktor standard ne déclenche pas la génération de Signature2 lorsque l'en-tête `appid` n'est pas présent. Il ne faut donc pas lui appliquer automatiquement les conclusions cryptographiques de la section 22.

Cela ne signifie pas que toutes les requêtes de l'application sont dépourvues de Signature2 : d'autres méthodes savent ajouter explicitement un `appid` et emprunter le mécanisme correspondant.

**B. Chemin WyzeEventNet**

Le chemin `WyzeEventNet.u()` constitue une autre implémentation de `/app/v4/replay_url`.

Il utilise explicitement :

```text
WpkSignature2Service.builder(...)
    -> GetBuilder
    -> getSortParams(...)
    -> WpkSecurityUtil
    -> fonction native getSignatureByString(...)
```

Il ajoute ensuite Signature2 aux en-têtes de la requête.

Ce parcours et le parcours Ktor doivent rester séparés dans toute reconstitution ultérieure.

**C. Autre implémentation Ktor**

Une seconde classe, `ReplayUrlRepositoryRemoteImplementation$getReplayUrl$1`, construit également une requête vers `/app/v4/replay_url`.

Elle utilise elle aussi un `HttpClient` injecté et ajoute Authorization et les paramètres nécessaires.

Son appelant n'a pas été identifié dans cette étape. Il ne faut donc pas l'assimiler au parcours standard de `EventGroupViewModel`.

### 25.4. Contrat de réponse du chemin Ktor standard

La réponse du chemin Ktor est désérialisée dans le modèle `KvsReplayUrlResponse`.

Les champs identifiés sont :

- `code`
- `message`
- `data`

La coroutine vérifie que :

- `code == 1` ;
- `data` est présent et non vide.

Elle peut alors produire une chaîne correspondant au résultat de la demande de replay.

Cette analyse établit le contrat attendu par le code applicatif. Elle ne prouve pas que le serveur a effectivement renvoyé une réponse positive, ni que `data` contient une URL exploitable pour l'événement GW_BE1.

Il ne faut pas transposer automatiquement ce traitement au parseur `WyzeEventNet.z(Response)`, qui constitue un autre chemin de réponse.

### 25.5. Analyse des trois effets Compose du StoryViewer

L'examen de `StoryViewerScreenKt.i` a permis de retrouver trois appels distincts à `EffectsKt.LaunchedEffect`.

Les trois effets utilisent un callback de type `Function2`, qui reçoit deux chaînes correspondant à l'identifiant de l'événement et à l'identifiant de l'appareil.

Le callback est conservé dans les classes de coroutine sous le champ `$onRequestVideoUrl`.

Les trois effets ne possèdent pas les mêmes clés et ne sont pas soumis aux mêmes conditions.

#### 25.5.1. Premier effet : demande systématique pour l'événement courant

Le premier effet est construit lorsque l'événement courant existe et que son identifiant n'est pas vide.

Sa clé Compose est l'identifiant de l'événement courant.

La coroutine associée :

1. récupère `$currentEvent` ;
2. appelle `currentEvent.k()` pour obtenir la première chaîne ;
3. appelle `currentEvent.i()` pour obtenir la seconde chaîne ;
4. invoque `$onRequestVideoUrl` avec ces deux valeurs.

Aucun test de `$isActive` n'est effectué dans cette coroutine.

Cet effet peut donc déclencher le callback pour l'événement courant indépendamment du fait que la page correspondante soit la page actuellement active du pager.

#### 25.5.2. Deuxième effet : demande pour l'événement courant lorsque la page est active

Le deuxième effet possède deux clés Compose :

- la valeur booléenne `isActive` ;
- l'identifiant de l'événement courant.

La valeur `isActive` est calculée à partir de la comparaison entre la page courante du `PagerState` et l'index de l'élément concerné.

La coroutine vérifie explicitement `$isActive`.

Si la valeur est fausse, elle ne déclenche pas le callback.

Si elle est vraie, elle transmet à `$onRequestVideoUrl` les deux identifiants de l'événement courant.

L'effet est donc relancé lorsque l'identifiant de l'événement change ou lorsque son état actif change.

#### 25.5.3. Troisième effet : demande pour l'événement suivant lorsque la page est active

Le troisième effet n'est construit que si l'événement suivant existe et possède un identifiant non vide.

Ses clés Compose sont :

- la valeur booléenne `isActive` ;
- l'identifiant de l'événement suivant.

La coroutine vérifie également `$isActive`.

Lorsque cette valeur est vraie, elle transmet au callback les deux identifiants de `$nextEvent`.

Cet effet correspond donc à une demande concernant l'événement suivant, et non l'événement courant.

Il peut être interprété comme un mécanisme de préparation anticipée du média de l'événement suivant lorsque la page courante est active.

### 25.6. Conséquence : plusieurs demandes de callback peuvent concerner le même événement

Les deux premiers effets peuvent tous deux appeler le callback pour l'événement courant :

- le premier sans condition d'activité ;
- le deuxième lorsque la page est active.

Il existe donc, dans le code statique, une possibilité de double invocation du callback pour le même événement lorsque les deux effets sont actifs.

Le troisième effet ajoute une demande distincte pour l'événement suivant lorsque la page courante est active.

Cette observation ne prouve pas que trois requêtes réseau distinctes sont systématiquement émises.

Il faut encore examiner le callback situé en aval, le ViewModel et les éventuels mécanismes de cache, de déduplication, d'annulation ou de remplacement des demandes. Une invocation du callback ne correspond pas nécessairement à une nouvelle requête HTTP.

### 25.7. Références DEX et offsets

Les éléments déterminants se trouvent dans `base-classes21.txt`.

**Construction des trois effets dans `StoryViewerScreenKt.i` :**

- Premier `LaunchedEffect`, clé correspondant à l'identifiant de l'événement courant : `0x1709d2`.
- Deuxième `LaunchedEffect`, clés `isActive` et identifiant de l'événement courant : `0x170a4a`.
- Troisième `LaunchedEffect`, clés `isActive` et identifiant de l'événement suivant : `0x170ada`.

Les instructions correspondantes se trouvent dans le corps de `StoryViewerScreenKt.i`, autour de la zone `0x170948–0x170ada`.

**Coroutines associées :**

| Effet | Classe de coroutine | `invokeSuspend` |
|---|---|---:|
| Événement courant, sans condition d'activité | `StoryViewerScreenKt$StoryViewerScreen$7$3$1$4$3$3$1$1$1$1` | `0x16fa8c` |
| Événement courant, si actif | `StoryViewerScreenKt$StoryViewerScreen$7$3$1$4$3$3$1$1$2$1` | `0x16fb80` |
| Événement suivant, si actif | `StoryViewerScreenKt$StoryViewerScreen$7$3$1$4$3$3$1$1$3$1` | `0x16fc84` |

Les appels au callback sont respectivement visibles à :

- `0x16facc` ;
- `0x16fbc8` ;
- `0x16fccc`.

Les tests de `$isActive` sont visibles dans les deux dernières coroutines :

- `0x16fba4–0x16fba8` ;
- `0x16fca8–0x16fcac`.

Le code montre explicitement que les deux coroutines conditionnelles abandonnent l'appel au callback lorsque `$isActive` est faux.

### 25.8. Raccord avec le ViewModel et Replay v4

Le callback `$onRequestVideoUrl` constitue le point de sortie du composable StoryViewer vers la logique applicative de récupération d'URL.

Les analyses ont identifié le chemin général entre le StoryViewer, le ViewModel et le parcours Replay v4. Toutefois, l'implémentation exacte du callback transmis au composable et le traitement des invocations répétées doivent encore être confirmés.

Cette analyse permet de distinguer :

1. la décision Compose de demander une URL pour l'événement courant ;
2. la demande conditionnelle pour l'événement courant actif ;
3. la demande anticipée pour l'événement suivant ;
4. le traitement de la demande par le ViewModel ;
5. la construction de la requête Replay v4.

Elle ne démontre pas que le callback a été exécuté pour l'événement GW_BE1 de la capture du 23 novembre 2026.

Elle ne démontre pas non plus que le serveur a renvoyé une URL.

### 25.9. Déduplication et cache dans EventGroupViewModel

L'examen de `EventGroupViewModel.h0(eventId, deviceId)` et de sa coroutine `EventGroupViewModel$fetchVideoUrl$2` permet désormais de préciser le traitement des invocations répétées du callback StoryViewer.

**A. Protection contre les demandes simultanées**

Avant de lancer la coroutine, `h0` consulte un ensemble (`Set`) contenant les identifiants d'événements dont le traitement est en cours.

La méthode tente d'ajouter l'`eventId` à cet ensemble.

- Si l'ajout réussit, le traitement peut être lancé dans le `ViewModelScope`.
- Si l'identifiant est déjà présent, la méthode retourne sans lancer une nouvelle coroutine.

Cette protection empêche donc plusieurs traitements simultanés pour un même `eventId` dans cette instance du ViewModel.

**B. Cache et délai de validité**

La méthode consulte également :
- une map de résultats indexée par `eventId` ;
- une map d'horodatages indexée par `eventId`.

Lorsqu'un résultat existe et que son horodatage est âgé de moins de 400 000 ms (6 min 40 s), une nouvelle demande est abandonnée.

Si le résultat est plus ancien, le code retire l'entrée correspondante avant de tenter un nouveau traitement.

**C. Enregistrement du résultat**

La coroutine `fetchVideoUrl$2` :
1. récupère les données de l'événement ;
2. tente d'obtenir les informations vidéo via le parcours `WyzeEventManager` ;
3. extrait l'URL de `WyzeEventVideoUrlData` ;
4. enregistre le résultat dans la map du ViewModel ;
5. enregistre l'heure courante dans la map d'horodatages ;
6. retire l'`eventId` de l'ensemble des traitements en cours.

Les chemins d'événement introuvable, d'exception et d'annulation comportent également un retrait de l'identifiant.

**D. Conséquence pour StoryViewer**

Les deux premiers effets Compose peuvent invoquer le callback pour le même événement courant.

Cependant, lorsque ces invocations atteignent `EventGroupViewModel.h0`, le mécanisme du `Set` empêche le lancement de deux traitements simultanés pour le même `eventId`.

Le troisième effet peut, lui, déclencher le traitement d'un événement différent, notamment l'événement suivant.

**Limite importante :** les structures de déduplication et de cache sont indexées par `eventId`, et non par le couple `eventId` / `deviceId`. La protection ne distingue donc pas deux appareils si un même identifiant d'événement leur était présenté.

Cette analyse démontre la déduplication au niveau du ViewModel. Elle ne démontre pas à elle seule le nombre de requêtes HTTP émises dans tous les scénarios, ni la validité de l'URL retournée par le serveur.

**Références DEX :**
- `EventGroupViewModel.h0(String,String)` : `0x180568–0x180640`.
- Ajout à l'ensemble des traitements en cours : `0x180606–0x180616`.
- Lancement de la coroutine : `0x180618–0x180640`.
- Coroutine `EventGroupViewModel$fetchVideoUrl$2` : `0x177b84–0x178248`.
- Retrait de l'identifiant après traitement : `0x1781cc–0x1781e2`.
- Enregistrement de l'URL : `0x178138–0x178164`.
- Enregistrement de l'horodatage : `0x17816a–0x178190`.

### 25.10. État des vérifications restantes

Les points suivants ont été résolus depuis la rédaction initiale de cette section :

1. **Callback StoryViewer → ViewModel : résolu.** Le raccord est démontré dans le parcours réel de l'onglet Événements : `m89.invoke()` → `DaeventgrouptabScreenKt.E()` → `EventGroupViewModel.h0()`.
2. **Déduplication : résolue.** Le ViewModel utilise un ensemble des événements en cours et un cache indexés par `eventId`, et non par le couple `eventId` / `deviceId`.
3. **Indépendance des traitements : établie.** Le callback déclenche une coroutine dans le `ViewModelScope`. L'annulation d'un `LaunchedEffect` ne suffit donc pas à annuler cette coroutine.

Les investigations encore ouvertes sont :

1. Examiner plus précisément les conditions de sélection entre le parcours Ktor `/app/v4/replay_url` et le parcours de repli `WyzeEventNet.u()`.
2. Déterminer le comportement exact lorsque le parcours de repli ne renvoie pas d'URL HTTPS exploitable.
3. Poursuivre le raccord entre l'URL obtenue par `EventGroupViewModel` et l'URI consommée par le lecteur et le préchargement Media3.
4. Examiner les conditions exactes du traitement des erreurs d'authentification et du renouvellement de jeton dans l'intercepteur Ktor, sans exécuter ce mécanisme.

Aucun renouvellement de jeton, aucune requête réseau Wyze et aucun téléchargement ne doivent être déclenchés pendant ces investigations statiques.

### 25.11. Conclusion et statut au 9 décembre 2026

Les conclusions suivantes sont désormais établies statiquement :

- Le chemin Replay Ktor standard est raccordé depuis `EventGroupViewModel.fetchVideoUrl$2` jusqu'à `getKvsReplayUrl$1`.
- Il construit une requête vers `/app/v4/replay_url` avec les six paramètres identifiés et Authorization.
- Il ne fournit pas explicitement d'`appid` dans la méthode étudiée.
- L'intercepteur Ktor ignore la génération de Signature2 lorsque l'en-tête `appid` est absent.
- Le chemin Ktor standard doit être distingué de `WyzeEventNet.u()`, qui utilise Signature2.
- Le contrat de réponse du chemin Ktor attend `code == 1` et un champ `data` non vide.
- Trois effets Compose distincts demandent une URL vidéo pour l'événement courant ou l'événement suivant.
- Les clés de relancement de ces effets sont identifiées.
- Les deux effets conditionnels vérifient explicitement l'état `isActive`.
- Le premier effet peut demander l'URL de l'événement courant sans attendre que sa page soit active.
- Le code autorise une possible double invocation du callback pour l'événement courant, mais le nombre de requêtes HTTP réellement émises reste inconnu.

**Aucun résultat serveur supplémentaire n'a été obtenu. Aucun appel réseau Wyze, aucun renouvellement de jeton, aucun téléchargement et aucune modification de production n'ont été effectués.**

### 25.12. Raccord effectif du callback StoryViewer au ViewModel et parcours de repli Replay

L'analyse des appelants de `StoryViewerScreenKt` permet désormais de démontrer le raccord effectif entre les effets Compose et `EventGroupViewModel`.

**A. Callback effectivement transmis**

Dans `DaeventgrouptabScreenKt`, le code crée une instance de `m89` en lui transmettant l'instance de `EventGroupViewModel`.

Cette instance est ensuite passée comme paramètre `Function2` au composable `StoryViewerScreenKt.E(...)`.

La méthode `m89.invoke(String,String)` délègue à `DaeventgrouptabScreenKt.E(viewModel,eventId,deviceId)`, qui appelle directement :

`EventGroupViewModel.h0(eventId,deviceId)`.

Le raccord réel est donc :

`StoryViewerScreenKt` → `m89.invoke()` → `DaeventgrouptabScreenKt.E()` → `EventGroupViewModel.h0()`.

**B. Distinction avec le callback neutre**

La classe `m8r` appelle `StoryViewerScreenKt.j(String,String)`.

Cette dernière méthode ne fait que vérifier ses deux arguments puis retourner `Unit` : elle ne déclenche aucune demande vidéo.

Toutefois, dans le parcours de l'onglet Événements étudié, le parent transmet explicitement `m89`. `m8r` correspond au callback neutre utilisé lorsque le paramètre facultatif n'est pas fourni. Il ne faut donc pas confondre ce cas avec le parcours réel de l'onglet Événements.

**C. Conséquence des cycles de vie Compose**

Les trois effets `LaunchedEffect` déclenchent le callback.

Celui-ci appelle `h0`, qui lance ensuite `fetchVideoUrl$2` dans le `ViewModelScope`.

La coroutine de récupération vidéo est donc distincte de celle du `LaunchedEffect`. Le changement des clés Compose et l'annulation de l'effet ne suffisent pas à annuler le traitement déjà lancé dans le ViewModel.

Une éventuelle annulation doit être recherchée dans le cycle de vie du ViewModel ou dans un mécanisme explicite de gestion de la coroutine.

**D. Le parcours Ktor possède un parcours de repli Signature2**

L'analyse de `EventGroupViewModel$fetchVideoUrl$2` montre que la récupération d'URL ne repose pas exclusivement sur le chemin Ktor.

Le code tente d'abord `kwc.f(...)`, qui construit la requête Ktor vers `/app/v4/replay_url`.

Lorsque le résultat ne fournit pas l'URL attendue, le code peut poursuivre par un parcours de repli :

1. récupération des données de l'événement via `WyzeEventManager.G(...)` ;
2. sélection d'un événement `WyzeEventData` ;
3. appel de `WyzeEventManager.Q(...)` ;
4. délégation à `WyzeEventManager.O(...)` ;
5. dans le parcours KVS concerné, appel de `WyzeEventNet.u(...)` ;
6. extraction de l'URL depuis `WyzeEventVideoUrlData`.

`WyzeEventNet.u()` utilise le mécanisme Signature2 étudié précédemment.

Il faut donc distinguer deux niveaux :

- le parcours primaire Ktor, sans ajout explicite d'`appid` dans la méthode étudiée ;
- le parcours de repli, qui peut utiliser `WyzeEventNet.u()` et son mécanisme Signature2.

L'absence de Signature2 dans la première requête ne signifie donc pas que le parcours complet de récupération d'URL ne peut pas employer Signature2.

**E. Références DEX**

`base-classes21.txt` :

- Création et transmission du callback `m89` : `0x145c4a`.
- Implémentation `m89.invoke(String,String)` : `0x0dd944`.
- Délégation `DaeventgrouptabScreenKt.E()` : `0x142af8`.
- Méthode neutre `StoryViewerScreenKt.j()` : `0x170f6c`.
- Implémentation de `EventGroupViewModel.h0()` : `0x180568`.
- Coroutine `EventGroupViewModel$fetchVideoUrl$2` : `0x177b84–0x178248`.

`base-classes14.txt` :

- `WyzeEventManager.O(WyzeEventData,boolean,Continuation)` : `0x130348`.
- Vérification de la disponibilité de l'appareil et du type d'événement : `0x130412–0x130476`.
- Construction des paramètres de repli et appel `WyzeEventNet.u(...)` : `0x13047a–0x130508`.

**Limites**

Cette analyse établit le chemin applicatif et ses mécanismes de repli, mais ne prouve pas qu'un serveur a effectivement répondu avec une URL pour `GW_BE1`.

Aucune URL réelle, aucun manifeste DASH, aucun flux KVS et aucun fichier vidéo n'ont encore été obtenus dans cette investigation.

## 26. Analyse du chemin historique Doorbell — DBCloudApi.getEventListByCount

### 26.1. Raccord entre LiveMenuController et la récupération des événements

L'analyse statique de `base-classes5.txt` établit que la méthode :

`LiveMenuController.a(long)`

instancie le callback `LiveMenuController$3`, puis le transmet à :

`DBCloudApi.getEventListByCount(...)`.

L'appel est visible à l'offset DEX `0x1f8c44`.

Les arguments transmis sont :

- `Context` obtenu via `ViewController.a()` ;
- `C.currentCamMac` ;
- chaîne `"1"` ;
- entier `0` ;
- valeur `long` reçue par `LiveMenuController.a(long)` ;
- entier `20` ;
- entier `0` ;
- callback `LiveMenuController$3`.

La signification exacte des paramètres numériques et de la valeur `long` reste à déterminer à partir de la déclaration de `getEventListByCount` et des appelants de `LiveMenuController.a(long)`.

### 26.2. Traitement de la réponse par LiveMenuController$3

Le callback `LiveMenuController$3` est défini dans `base-classes5.txt`.

- Constructeur : `0x1f6584`.
- `onError(...)` : `0x1f65a0`.
- `onResponse(CommSuccessData,int)` : `0x1f65e0`.

Dans `onResponse`, le code :

1. vérifie `CommSuccessData.isSuccess()` ;
2. récupère la réponse avec `CommSuccessData.getData()` ;
3. construit un `JSONObject` à partir de la chaîne reçue ;
4. appelle `DbUtils.parseJson(JSONObject)` à `0x1f661e` ;
5. transmet la liste obtenue à `LiveMenuController.a(List)` à `0x1f662a`.

Le message d'erreur journalisé par `onError` est `getEventListByCount error :`.

### 26.3. Nature des objets produits par le parseur

L'analyse de `DbUtils.parseJson(JSONObject)` dans `base-classes3.txt` établit que ce parseur lit la racine `event_list` et construit des objets `DbEventData`.

Chaque événement peut contenir une liste `file_list`, avec des entrées de type 1 (image) ou de type 2 (vidéo).

Pour les entrées vidéo, le parseur affecte notamment :

- `file_id` ;
- `url` vers `videoUrl` ;
- `status` vers `alarm_video_status` ;
- les champs d'algorithme et de mot de passe de chiffrement ;
- `videoType = 1`.

Ce parseur ne doit pas être confondu avec `WyzeEventPlayerHelper.parseJson`, qui construit des objets `WpkEventData`.

### 26.4. Limites et vérifications restantes

La déclaration de `DBCloudApi.getEventListByCount` n'est pas encore retrouvée dans les éléments examinés.

Il reste à établir :

1. le contrat exact de ses paramètres ;
2. l'endpoint appelé ;
3. la signification du paramètre `long` ;
4. la signification des constantes `20` et `0` ;
5. la relation éventuelle entre les URL vidéo produites par `DbUtils.parseJson` et le mécanisme de lecture utilisé par le lecteur Doorbell.

À ce stade, le raccord entre le contrôleur Doorbell, l'appel `getEventListByCount` et le parsing de la réponse est démontré statiquement. La récupération effective d'une URL vidéo exploitable pour GW_BE1 ne l'est pas.

### 26.5. Contrat réseau de getEventListByCount

La déclaration et le corps de `DBCloudApi.getEventListByCount` sont localisés dans `base-classes14.txt`, méthode `0x0c01d8`.

L’appel construit un objet JSON avec les champs suivants :
- `sv` : constante `"b5849fbf22244b3da854360ceeb23050"`.
- `device_mac` : adresse MAC reçue en paramètre.
- `event_type` : chaîne reçue en paramètre.
- `event_value` : entier reçu en paramètre, ajouté uniquement s'il est non nul.
- `search_time` : valeur `long` reçue en paramètre.
- `count` et `order_by` : deux entiers reçus en paramètres.

La requête est un POST vers `/app/v2/device/get_event_list_by_count`, via `WpkHLService.postString(...)`, avec le JSON transmis par `addContent(...)`.

**Limites :** l'unité et la sémantique exacte de `search_time`, ainsi que les valeurs attendues pour `count` et `order_by`, ne sont pas encore établies. Cette API de liste d'événements ne doit pas être confondue avec l'API Replay KVS v4.

**Preuve statique :** APK Wyze 3.26.0.1046, `base-classes14.txt`, méthode `DBCloudApi.getEventListByCount`, offset `0x0c01d8`, instructions `0000–006a`.

### 26.7. Initialisation temporelle et déclenchement de la pagination

Le constructeur `LiveMenuController.<init>()V` initialise le champ `X:J` avec `System.currentTimeMillis()` (`base-classes5.txt`, offset `0x1f71da–0x1f71e2`). Ce champ représente donc l'heure courante en millisecondes au moment de la construction du contrôleur.

Lors de `J()V`, le contrôleur initialise sa liste `F`, appelle `s()`, puis transmet `X` à `a(J)V` (`0x1f76c2–0x1f76cc`). Le premier chargement utilise donc comme `search_time` l'heure de création du contrôleur.

La pagination supplémentaire est associée à `LiveMenuController$14`, classe qui hérite de `RecyclerView.OnScrollListener`. Dans sa méthode `onScrollStateChanged(RecyclerView, int)`, le contrôleur appelle `L()` lorsque la liste contient au moins 20 éléments (`base-classes5.txt`, offset `0x1f53de–0x1f53ea`).

`L()` vérifie ensuite deux conditions : le premier événement de la liste doit être antérieur à la borne `X - 48 heures`, et la liste doit contenir au moins 19 éléments. Si ces conditions sont réunies, `L()` rappelle `a(J)V` en lui transmettant le timestamp du premier événement (`base-classes5.txt`, méthode `L()V`, offset `0x1f779c`).

Cette chaîne établit le mécanisme de pagination temporelle du contrôleur Doorbell : chargement initial à partir de l'heure de création, puis chargement supplémentaire à partir du timestamp du premier événement lorsque le défilement atteint les conditions prévues.

### 26.8. Modèle ServiceSecurityCameraEvent et parcours de lecture associé

L'analyse complémentaire des DEX met en évidence un second modèle d'événement : `com.wyze.plugin.servicebasic.models.ServiceSecurityCameraEvent`.

**A. Héritage du modèle commun**

La déclaration de classe dans `base-classes16.txt` établit :

`ServiceSecurityCameraEvent extends WpkEventData`

Ce modèle hérite donc des propriétés et mécanismes communs de `WpkEventData`, notamment ceux utilisés pour les données KVS et l'état de lecture.

**B. Parseur JSON**

La méthode statique `Ls7q.x(JSONObject)` construit un `ServiceSecurityCameraEvent`.

L'analyse de son corps a identifié la lecture des champs :
- `event_id`, `device_id`, `device_model` ;
- `event_value`, `event_ts`, `read_state`, `thumbnail_only` ;
- `file_list` ;
- `event_params.link_device_mac_list` ;
- `event_resources`.

Pour les ressources KVS, le parseur lit notamment `resource_type`, `resource_version`, `begin_time` et `end_time`. Lorsque `end_time` vaut zéro, il positionne `WpkEventData.isLive` à 1.

Pour les événements dont `event_value` vaut `"10"`, `"12"` ou `"13"`, `begin_time` intervient également dans la détermination du début de l'événement.

**C. Conversion depuis WyzeEventData**

Dans `base-classes23.txt`, une méthode statique est référencée :

`Ls7q.y(WyzeEventData): ServiceSecurityCameraEvent`

L'appel est visible à l'offset `0x0f08dc`.

Cette méthode constitue un point de conversion entre le modèle `WyzeEventData` et `ServiceSecurityCameraEvent`. Les champs effectivement transférés et les conditions de cette conversion restent à examiner.

**D. Consommation par les composants de lecture**

Les références de `base-classes23.txt` montrent que `ServiceSecurityCameraEvent` est utilisé par plusieurs composants :

- `RecordEventVideoCard` conserve l'événement dans son champ `n`.
- Le composant peut construire un Intent vers `ServiceDoorbellPlaybackActivity.i3(...)`.
- Un autre parcours construit un Intent vers `ServiceFullScreenSimplePlayerActivity.u3(...)`.
- `T2MonitoringEventsActivity.t3(...)` utilise les méthodes `Ls7q.D(...)` et `Ls7q.C(...)` pour traiter l'événement.

Ces références démontrent que le modèle est consommé par des parcours applicatifs de lecture, et pas uniquement par le parseur JSON.

**E. Limites**

Il n'est pas encore démontré que `Ls7q.x(JSONObject)` est le parseur utilisé par l'API historique `getEventListByCount`, ni qu'il alimente directement la liste d'événements de `GW_BE1`.

Il faut également éviter de confondre le champ `isLive` hérité de `WpkEventData` avec le paramètre `is_live` de Replay v4 tant que leur correspondance exacte n'a pas été démontrée.

**Références DEX :**
- `base-classes16.txt`, déclaration de `ServiceSecurityCameraEvent` : lignes 1224369–1224373.
- `base-classes16.txt`, corps de `Ls7q.x(JSONObject)` : offsets `0x12f898–0x12fdfe`.
- `base-classes23.txt`, conversion `Ls7q.y(WyzeEventData)` : appel à `0x0f08dc`.
- `base-classes23.txt`, parcours `RecordEventVideoCard` vers les activités de lecture : autour de `0x1ca5a0–0x1ca626`.
- `base-classes23.txt`, traitement par `T2MonitoringEventsActivity` : autour de `0x178130–0x1781f2`.

### 27. Parcours applicatif de téléchargement des vidéos KVS : downloadKvs et Downloader

L'analyse du rapport d'extraction DEX de Wyze 3.26.0.1046 a permis de reconstituer le parcours applicatif utilisé par le téléchargement explicite d'une vidéo d'événement KVS.

Ce parcours est distinct, au niveau de son point d'entrée, du préchargement vidéo utilisé par le lecteur. Il ne constitue toutefois pas un moteur indépendant de Media3 : le composant `com.wyze.eventplayer.download2.Downloader` utilise lui-même `androidx.media3.exoplayer.offline.DownloadManager`, ainsi qu'une source réseau fondée sur OkHttp.

#### 27.1. Point d'entrée : KvsViewModel.downloadEventVideoFile

Dans `base-classes11.txt`, la méthode :

`KvsViewModel.downloadEventVideoFile(Context, IMediaEventVideo)`

est localisée à l'offset `0x19cacc`.

Elle publie d'abord un état `Loading`, puis appelle `IMedia.getUri()`.

Si l'URI est disponible, elle construit un callback et délègue le téléchargement à :

`WyzeMediaPlayerUtils.downloadKvs(Context, IMediaEventVideo, Function1)`.

Si l'URI est nulle, le ViewModel publie une erreur indiquant que l'URL vidéo de l'événement est nulle.

Le parcours `downloadEventVideoFileForSharing(...)`, localisé à `0x19cb40`, délègue également à `downloadKvs(...)`, avec un callback distinct.

Les deux parcours partagent donc le même mécanisme de téléchargement et se différencient notamment par le traitement du résultat.

#### 27.2. Construction du nom de fichier

La méthode :

`WyzeMediaPlayerUtils.getEventVideoFilePath(IMediaEventVideo)`

est localisée à `0x11ba78`.

Elle récupère `IMediaEventVideo.getEventId()` et construit le nom :

`wyze_event_<eventId>.mp4`

Le nom de fichier est donc directement déterminé par l'identifiant de l'événement.

#### 27.3. Préparation du téléchargement dans downloadKvs

La méthode :

`WyzeMediaPlayerUtils.downloadKvs(Context, IMediaEventVideo, Function1)`

est localisée à `0x11bd7c`, dans `base-classes11.txt`.

Le parcours observé est le suivant :

1. Construction du nom de fichier avec `getEventVideoFilePath(...)`.
2. Récupération du dossier de destination avec `IMediaEventVideo.getDownloadFolderPath()`.
3. Utilisation de la constante `GALLERY_PATH` lorsque le chemin fourni est nul.
4. Vérification préalable de l'existence du fichier définitif avec `isFileSaved(...)`.
5. Si le fichier existe déjà, retour de son chemin par le callback, sans nouveau téléchargement.
6. Sinon, création du chemin temporaire à partir de `WpkFileUtil.getPluginCachePath("camsdk")`, suivi du sous-répertoire `/download/`.
7. Création du fichier temporaire portant le nom `wyze_event_<eventId>.mp4`.
8. Récupération de l'URI vidéo par `IMedia.getUri()`.
9. Récupération des en-têtes HTTP par `getDefaultDownloadHeaders()`.
10. Construction d'une configuration `com.wyze.eventplayer.download2.Downloader$b`.
11. Appel de `com.wyze.eventplayer.download2.Downloader.L(Downloader$b)`.

Le constructeur de `Downloader$b` reçoit notamment :

- `Context` ;
- `Uri` ;
- `Map` d'en-têtes ;
- `File` de sortie temporaire ;
- plusieurs callbacks Kotlin (`Function0`, `Function1` et `Function2`) ;
- des paramètres entiers supplémentaires.

L'appel au constructeur est visible à `0x11bebe`, et l'appel à `Downloader.L(...)` à `0x11bec8`.

Le contenu exact de la méthode `getDefaultDownloadHeaders()` n'est pas encore établi. Le rapport confirme uniquement qu'elle fournit une Map transmise à la configuration du téléchargement.

#### 27.4. Architecture interne du composant Downloader

Le composant `com.wyze.eventplayer.download2.Downloader` est présent dans `base-classes12.txt`.

**A. Source réseau : Downloader.J()**

La méthode `Downloader.J()` est localisée à `0x12c1c4`.

Elle construit :

- un `OkHttpClient.Builder` ;
- un délai de lecture de 15 secondes ;
- un intercepteur `Downloader$e` ;
- un `OkHttpDataSource.Factory` Media3 construit à partir du client OkHttp.

La source réseau du gestionnaire de téléchargement est donc fondée sur OkHttp via l'intégration Media3 `OkHttpDataSource`.

**B. Initialisation du gestionnaire : Downloader.K(Context)**

La méthode `Downloader.K(Context)` est localisée à `0x12c228`.

Elle initialise notamment :

- un `StandaloneDatabaseProvider` ;
- un répertoire de cache ;
- un `SimpleCache` avec `NoOpCacheEvictor` ;
- un `DownloadManager` Media3 ;
- une configuration `Requirements(0)` ;
- une limite d'un téléchargement parallèle ;
- une valeur de trois pour `setMinRetryCount(...)` ;
- un listener `Downloader$downloadManager$2$1`.

Le `DownloadManager` est conservé dans le champ statique `Downloader.b`.

**C. Répertoire interne : Downloader.S(Context)**

La méthode `Downloader.S(Context)`, localisée à `0x12c644`, détermine le répertoire interne du gestionnaire.

Elle utilise `Context.getExternalFilesDir(null)` et, si nécessaire, `Context.getFilesDir()`, puis ajoute le sous-répertoire :

`downloader`

Ce répertoire correspond au stockage interne du gestionnaire Media3. Il ne doit pas être confondu avec le fichier temporaire créé par `downloadKvs` dans le cache du plugin `camsdk`.

**D. Préparation Media3**

La classe interne `Downloader$downloadVideo$2` possède une méthode `onPrepared(DownloadHelper, boolean)`, localisée à `0x12bdd4`.

Cette référence confirme que le cycle de préparation `DownloadHelper` intervient dans l'architecture de téléchargement du composant `Downloader`.

**E. Contrôle des téléchargements concurrents**

Dans le code du gestionnaire, autour de `0x12d22e–0x12d2d0`, le composant consulte `DownloadManager.getCurrentDownloads()`.

Si la liste n'est pas vide, le lancement est refusé avec le message :

`Previous file is still being downloaded`

Une `IOException` est alors transmise par le callback d'erreur.

Le gestionnaire consulte également `DownloadManager.getNotMetRequirements()` et transmet un résultat d'erreur lorsque des conditions requises ne sont pas satisfaites.

Le comportement observé est donc conçu autour d'un téléchargement à la fois.

#### 27.5. Finalisation et insertion dans la galerie

La coroutine :

`WyzeMediaPlayerUtils$downloadKvs$config$2$1.invokeSuspend(...)`

est localisée à `0x11b6a4`, dans `base-classes11.txt`.

Après le traitement du téléchargement, elle :

1. récupère le fichier temporaire ;
2. récupère le chemin relatif avec `WyzeMediaPlayerUtils.getSavedRelativePath(rootPath)` ;
3. appelle `WpkFileUtil.insertVideoToGalley(tempVideo, relativePath)` ;
4. vérifie si le fichier temporaire existe encore ;
5. tente de supprimer ce fichier temporaire.

L'appel à `insertVideoToGalley(...)` est visible à `0x11b6dc`. La suppression conditionnelle est visible à `0x11b6f6`.

Le corps de `WpkFileUtil.insertVideoToGalley(...)` n'est pas disponible dans le rapport actuel. Il n'est donc pas encore possible de déterminer si cette fonction copie le fichier, le déplace ou utilise un mécanisme Android de type MediaStore.

#### 27.6. Chemin de destination fourni par LiveCameraLayout

La méthode :

`LiveCameraLayout.getRecordingFolderPath()`

est localisée à `0x209e70`, dans `base-classes11.txt`.

Elle récupère `CameraData` par `AbstractCameraLayout.getCameraData()`, puis appelle :

`ddo.g(CameraData): File`

Enfin, elle retourne `File.getPath()`.

Les implémentations de `IMediaEventVideo.getDownloadFolderPath()` observées dans les classes internes de `LiveCameraLayout` délèguent à `getRecordingFolderPath()`.

Le chemin de destination est donc associé aux données de la caméra. Le corps de `ddo.g(CameraData)` n'est pas encore analysé et la destination exacte reste à déterminer.

#### 27.7. Conséquences pour l'archivage NAS

Cette analyse établit une chaîne applicative importante :

`IMedia.getUri()` + `getDefaultDownloadHeaders()`
→ `Downloader$b`
→ `Downloader.L(...)`
→ gestionnaire Media3 / source OkHttp
→ fichier temporaire MP4
→ insertion dans la galerie Android
→ suppression du temporaire s'il existe encore.

Pour l'archivage NAS, les éléments les plus importants ne sont pas nécessairement les opérations Android de galerie ou de rangement final. Le point essentiel est de reproduire correctement la récupération de l'URI vidéo et les en-têtes associés, puis de télécharger le contenu vers un fichier contrôlé sur le NAS.

Le rapport démontre que l'application transmet bien une URI et une Map d'en-têtes au composant Downloader. Il ne démontre pas encore le contenu exact de ces en-têtes ni le contrat complet de la configuration `Downloader$b`.

Il ne faut donc pas considérer cette analyse comme la preuve qu'une requête HTTP directe sans en-têtes particuliers suffira à récupérer les vidéos.

#### 27.8. Éléments restant à extraire

Les investigations prioritaires sont désormais :

1. **`getDefaultDownloadHeaders()`** : récupérer son corps complet et identifier les en-têtes réellement transmis au téléchargement.
2. **`Downloader.L(Downloader$b)`** : récupérer son corps complet et suivre la transformation de l'URI, de la Map d'en-têtes et du fichier de sortie vers la demande Media3.
3. **`Downloader$b`** : récupérer les champs, le constructeur et les getters afin d'établir le contrat exact de configuration.
4. **`WpkFileUtil.insertVideoToGalley(File, String)`** : déterminer le comportement réel de l'insertion et les opérations sur le fichier.
5. **`getSavedRelativePath(String)`** : déterminer la transformation du chemin racine en chemin relatif.
6. **`ddo.g(CameraData)`** : identifier le chemin de destination associé à la caméra.
7. **Raccord avec Replay KVS v4** : vérifier que l'URI fournie par le modèle `IMedia` correspond bien à l'URL exploitable obtenue par le parcours Replay v4 déjà étudié.

#### 27.9. Conclusion provisoire

Le téléchargement explicite d'une vidéo d'événement KVS est désormais identifié jusqu'au gestionnaire Media3 et à la phase de finalisation du fichier.

Il ne s'agit pas simplement d'un préchargement du lecteur : `downloadKvs(...)` construit une configuration spécifique contenant l'URI, les en-têtes, le fichier de sortie et les callbacks.

En revanche, le moteur de téléchargement repose bien sur Media3, avec un `DownloadManager`, une source OkHttp et une configuration de téléchargement dédiée.

**Résultat :** le point de raccord entre l'URI vidéo et le fichier MP4 local est identifié. Le contenu exact des en-têtes, le contrat complet de `Downloader$b` et le comportement de l'insertion dans la galerie restent à établir avant de pouvoir reproduire ce mécanisme de manière fiable sur SERVOR.

**Références DEX :**

- `base-classes11.txt` :
  - `KvsViewModel.downloadEventVideoFile` : `0x19cacc–0x19cb16`.
  - `WyzeMediaPlayerUtils.downloadKvs` : `0x11bd7c–0x11bece`.
  - `WyzeMediaPlayerUtils.getEventVideoFilePath` : `0x11ba78–0x11babc`.
  - `WyzeMediaPlayerUtils$downloadKvs$config$2$1.invokeSuspend` : `0x11b6a4–0x11b734`.
  - `LiveCameraLayout.getRecordingFolderPath` : `0x209e70–0x209e9c`.
- `base-classes12.txt` :
  - `Downloader$downloadVideo$2.onPrepared` : `0x12bdd4`.
  - `Downloader.J` : `0x12c1c4–0x12c20e`.
  - `Downloader.K` : `0x12c228–0x12c314`.
  - `Downloader.S` : `0x12c644–0x12c678`.
  - Contrôle des téléchargements en cours et des conditions requises : autour de `0x12d22e–0x12d2d0`.
 
    ### 27.10. Après téléchargement : publication dans la Galerie Android

Le coroutine `WyzeMediaPlayerUtils$downloadKvs$config$2$1.invokeSuspend` (`0x11b6a4`) exécute, après la phase de téléchargement :

1. récupère le chemin relatif à partir de `$rootPath` avec `getSavedRelativePath(rootPath)` ;
2. appelle `WpkFileUtil.insertVideoToGalley(tempVideo, relativePath)` (`0x11b6dc`) ;
3. vérifie si le fichier temporaire existe encore ;
4. tente de le supprimer (`0x11b6f6`).

**Conséquence pour l’architecture NAS :** la publication dans la Galerie est postérieure à la récupération du fichier. Le NAS n’a pas besoin de reproduire cette étape Android. Il doit conserver le fichier vidéo obtenu, avec son nom et ses métadonnées d’événement.

Attention : le corps de `getSavedRelativePath(String)` et celui de `WpkFileUtil.insertVideoToGalley(File,String)` ne sont pas établis par les extraits actuellement disponibles.

### 27.11. Confirmation du rôle de MediaStore dans le SDK

Un autre chemin du SDK, dans `com.gwell.common.utils.GmMediaHelper`, montre explicitement une publication de vidéo dans la Galerie Android :

- création d’une entrée via `ContentResolver.insert(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, ContentValues)` ;
- ouverture du flux de sortie avec `ContentResolver.openOutputStream(uri, "rw")` ;
- lecture du fichier source avec `FileInputStream` ;
- copie par blocs de 4096 octets vers le flux de sortie ;
- vidage et fermeture du flux.

Le code renseigne notamment le type MIME `video/mp4` et utilise un champ `relative_path` construit avec le sous-chemin `/wyze/`.

Le SDK contient donc bien une mécanique de copie vers MediaStore. En revanche, le lien d’appel exact entre cette implémentation `GmMediaHelper` et `WpkFileUtil.insertVideoToGalley` reste à démontrer : il ne faut pas les considérer comme une seule méthode sans retrouver le corps du wrapper.

Cette mécanique confirme que la Galerie est une destination Android, distincte du stockage d’archives sur le NAS.

### 27.12. Le dossier de destination fourni par LiveCameraLayout

La méthode `LiveCameraLayout.getRecordingFolderPath()` (`0x209e70`) est très courte :

- récupère `AbstractCameraLayout.getCameraData()` ;
- transmet cet objet à `ddo.g(CameraData)` ;
- récupère le `File` retourné et renvoie son `getPath()`.

Le chemin de destination utilisé par les objets `IMediaEventVideo` est donc construit à partir des données de la caméra dans le contexte de l’application Android. Il ne s’agit pas, dans les extraits examinés, d’un chemin NAS ou d’une destination distante.

Le corps de `ddo.g(CameraData)` n’est pas encore établi. On ne peut donc pas affirmer quel répertoire Android précis est utilisé ni comment il est organisé par caméra.

### 27.13. Contrat de téléchargement : éléments établis et éléments manquants

Dans `WyzeMediaPlayerUtils.downloadKvs()` (`0x11bd7c`), le code :

- obtient le nom du fichier par `getEventVideoFilePath(eventVideo)` ;
- récupère `IMediaEventVideo.getDownloadFolderPath()` et utilise `GALLERY_PATH` si cette valeur est absente ;
- vérifie si le fichier existe déjà dans ce répertoire ;
- construit un répertoire temporaire sous `getPluginCachePath("camsdk") + "/download/"` ;
- récupère l’URI avec `IMedia.getUri()` ;
- récupère une map d’en-têtes avec `getDefaultDownloadHeaders()` ;
- construit `Downloader$b` avec le contexte Android, l’URI, la map d’en-têtes, le fichier temporaire et les callbacks ;
- transmet cet objet à `Downloader.L()` (`0x11bec8`).

La signature du constructeur de `Downloader$b` confirme les types des paramètres : `Context`, `Uri`, `Map`, `File`, puis plusieurs paramètres de callbacks.

Le composant `Downloader` utilise par ailleurs les classes Media3 `DownloadManager` et `DownloadHelper`. La méthode `Downloader$downloadVideo$2.onPrepared(DownloadHelper, boolean)` (`0x12bdd4`) constitue une preuve directe de l’utilisation de `DownloadHelper` dans ce composant.

**Les deux informations décisives restent à extraire :**

1. le contenu exact de `getDefaultDownloadHeaders()` : noms des en-têtes ajoutés, origine des valeurs et éventuelle dépendance à une session ;
2. le corps de `Downloader.L(Downloader$b)` et les méthodes appelées ensuite : construction de la requête, transmission de l’URI et des en-têtes, traitement des erreurs et destination finale.

Sans ces éléments, il serait prématuré de reproduire la requête HTTP sur le NAS.

### 27.14. Conséquence pour la stratégie de récupération sur SERVOR

Le parcours applicatif observé permet maintenant de séparer les responsabilités :

| Élément | Rôle établi | Équivalent nécessaire côté NAS |
|---|---|---|
| `IMedia.getUri()` | Fournit l’URI du média | Oui : obtenir l’URI exploitable |
| `getDefaultDownloadHeaders()` | Fournit une map d’en-têtes HTTP | Oui : reproduire les en-têtes nécessaires |
| `Downloader$b` | Transporte URI, en-têtes, fichier temporaire et callbacks | Non : objet Android à remplacer |
| `Downloader` / Media3 | Gère le téléchargement applicatif | Non : un client HTTP côté NAS peut remplir ce rôle |
| `insertVideoToGalley` | Publie le fichier dans la Galerie Android | Non |
| Suppression du fichier temporaire | Nettoyage après publication | À remplacer par archivage durable, jamais par suppression du seul exemplaire |

Le point de bascule reste donc l’obtention d’un couple **URI + en-têtes valides** pour un événement KVS donné. Une fois ce couple obtenu et validé, le téléchargement vers un fichier temporaire puis le déplacement atomique vers `Wyze-Archive` constitue une voie d’implémentation indépendante de la Galerie Android.

### 27.15. État de preuve et travaux restant à faire

**Établi statiquement :**
- l'existence du parcours de téléchargement KVS ;
- la récupération de l'URI depuis `IMedia.getUri()` ;
- l'en-tête `Wyze-Authorization` alimenté par `Center.access_token` ;
- le stockage de la Map d'en-têtes dans `Downloader` ;
- son ajout effectif aux requêtes OkHttp par `Downloader$e` ;
- la transmission de l'URI à Media3 via `MediaItem` et `DownloadHelper` ;
- le traitement post-téléchargement par le mécanisme de Galerie Android.

**Non établi à ce stade :**
- la provenance de l'URI vidéo fournie par `IMedia.getUri()` dans le cas précis des événements KVS de `GW_BE1` ;
- le lien exact entre cette URI et le résultat de Replay KVS v4 ;
- la durée de validité de cette URI ;
- les éventuelles contraintes supplémentaires de session ou de signature du serveur vidéo ;
- la possibilité de reproduire le téléchargement de bout en bout depuis SERVOR.

**Prochaine priorité :** remonter à la source de l'URI vidéo, puis valider une requête de téléchargement indépendante de l'application Android.

## 28. Analyse complémentaire du transport HTTP historique HLApi — CloudCallBack.returnMsg — 12 décembre 2026

### 28.1. Objet de l'investigation

L'objectif de cette recherche était de remonter depuis `CloudCallBack.returnMsg(Context, Message)` vers les méthodes qui transmettent les réponses au gestionnaire de callbacks.

La recherche a porté sur les références à :

`Lcom/HLApi/CloudAPI/CloudCallBack;.returnMsg:(Landroid/content/Context;Landroid/os/Message;)V`

dans les rapports DEX `base-classes*.txt`.

Trois appels ont été identifiés dans `base-classes31.txt`.

### 28.2. Premier appel : fin de la tâche HTTP asynchrone

Le premier appel se trouve dans :

`HttpModel$HttpsRequestWorkerTask.onPostExecute(Message)`

Offset DEX : `0x402dfa`.

Après l'exécution de la tâche asynchrone, le code :

1. récupère l'instance de `CloudCallBack` dans le champ `httpCallBack` ;
2. récupère le `Context` à partir d'une `WeakReference` ;
3. appelle `CloudCallBack.returnMsg(Context, Message)`.

Cet appel correspond au chemin normal de transmission du résultat après l'exécution de la tâche HTTP.

Il ne constitue pas le point de construction de la requête ni celui de création de l'URL.

### 28.3. Deuxième appel : réponse provenant du cache mémoire

Un deuxième appel apparaît à l'offset `0x403088`, dans une méthode de `HttpModel`.

Le code examine notamment :

`HttpModel.getMessageFromMemoryCache(String)`

Lorsqu'un message est disponible dans le cache, il :

- construit un nouvel objet `Message` ;
- renseigne `what` avec la valeur 102 ;
- copie l'identifiant de requête dans `arg1` ;
- renseigne `arg2` avec la valeur 20001 ;
- récupère le `Context` ;
- appelle `CloudCallBack.returnMsg(...)`.

Il s'agit donc d'un chemin de retour anticipé utilisant une réponse conservée en mémoire, et non d'un nouvel appel réseau.

### 28.4. Troisième appel : détection d'une requête déjà en cours

Le troisième appel se trouve à l'offset `0x4037be`, dans la même méthode de `HttpModel` que le chemin précédent.

Le code vérifie la présence d'une tâche dans `taskCollection`.

Lorsqu'une tâche correspondant à l'identifiant de requête existe déjà, il :

- construit un objet `Message` ;
- renseigne `what` avec la valeur 102 ;
- place l'identifiant de requête dans `arg1` ;
- renseigne `arg2` avec la valeur 20001 ;
- transmet le message à `CloudCallBack.returnMsg(...)` ;
- journalise le message `request: repeat!!!!!!`.

Ce chemin correspond à la détection d'une requête répétée ou déjà en cours. Il ne démontre pas qu'une seconde requête réseau est effectivement exécutée.

### 28.5. Rôle de CloudCallBack.returnMsg()

Le corps de :

`CloudCallBack.returnMsg(Context, Message)`

est localisé dans `base-classes31.txt` autour de l'offset `0x3f9078`.

Le code :

1. lit `Message.arg1` ;
2. copie cette valeur dans `CloudCallBack.index` ;
3. récupère le champ `handler`, de type `ControlHandler` ;
4. transmet le traitement du message à ce gestionnaire.

`CloudCallBack.index` joue donc un rôle d'identifiant de routage de la réponse vers le mécanisme de traitement des callbacks. Il ne constitue ni une URL, ni un paramètre de génération d'URL.

### 28.6. Conclusion et limites

Les trois appels à `CloudCallBack.returnMsg(...)` identifiés dans `base-classes31.txt` correspondent à trois situations du transport HTTP historique :

- fin normale d'une tâche HTTP asynchrone ;
- réponse issue du cache mémoire ;
- détection d'une requête déjà en cours.

Ils ne constituent pas trois points d'entrée indépendants vers le réseau.

Cette analyse permet de comprendre le retour des réponses dans le mécanisme historique `HLApi/HttpModel`. Elle ne démontre pas que ce transport intervient dans le parcours Replay KVS v4 de la sonnette `GW_BE1`.

Aucune de ces méthodes ne permet d'identifier la construction de l'URL vidéo recherchée.

**Références DEX :**
- `base-classes31.txt`, `CloudCallBack.returnMsg(Context, Message)` : autour de `0x3f9078`.
- `base-classes31.txt`, `HttpModel$HttpsRequestWorkerTask.onPostExecute(Message)` : autour de `0x402dfa`.
- `base-classes31.txt`, chemins cache et requête répétée dans `HttpModel` : autour de `0x403088` et `0x4037be`.

## 29. Remontée de la provenance de l'URI et de videoUrl — 12 décembre 2026

### 29.1. En-têtes réellement transmis par downloadKvs

L'analyse du corps de :

`WyzeMediaPlayerUtils.getDefaultDownloadHeaders()`

dans `base-classes11.txt`, autour des lignes 129764–129780 et de l'offset `0x11bb28`, établit que cette méthode construit une Map contenant un seul en-tête :

| Nom | Valeur |
|---|---|
| `Wyze-Authorization` | `Center.access_token` |

Le code récupère directement le champ statique `Lcom/wyze/platformkit/Center;.access_token`.

Il ne construit pas un en-tête `Authorization: Bearer ...`.

Cette Map est transmise par `WyzeMediaPlayerUtils.downloadKvs(...)` au constructeur de `Downloader$b`.

### 29.2. Transmission effective des en-têtes par Downloader

La classe `com.wyze.eventplayer.download2.Downloader` est déclarée dans `base-classes14.txt`, autour de la ligne 470291.

La méthode `Downloader.L(Downloader$b)`, autour de la ligne 472684 et à l'offset `0x12d178`, reçoit la configuration de téléchargement.

Elle récupère notamment :

- l'URI avec `Downloader$b.k()` ;
- la Map d'en-têtes avec `Downloader$b.b()` ;
- le fichier de sortie avec `Downloader$b.i()` ;
- la rotation avec `Downloader$b.j()`.

Le corps de la méthode vérifie ensuite l'état du gestionnaire de téléchargement Media3. Il refuse notamment de démarrer un nouveau téléchargement si un téléchargement précédent est encore actif et traite les contraintes non satisfaites.

Lorsque le lancement est possible, la méthode :

1. crée le répertoire parent du fichier de sortie si nécessaire ;
2. récupère la Map d'en-têtes ;
3. stocke cette Map dans le champ statique `Downloader.i` ;
4. obtient la `DataSource.Factory` par `Downloader.J()` ;
5. construit un `MediaItem` à partir de l'URI reçue ;
6. crée un `DownloadHelper.Factory` avec la source de données et la configuration de rendu ;
7. prépare le téléchargement avec `DownloadHelper.prepare()` ;
8. installe les callbacks de suivi et de traitement du téléchargement.

La Map n'est donc pas seulement transportée dans `Downloader$b` : elle est stockée par `Downloader` pour être utilisée par l'intercepteur réseau.

### 29.3. Ajout des en-têtes à la requête OkHttp

La méthode `Downloader.J()` construit un client `OkHttpClient` et lui ajoute un intercepteur `Downloader$e`.

Cet intercepteur :

1. récupère la requête avec `Interceptor.Chain.request()` ;
2. construit une nouvelle requête ;
3. récupère la Map par `Downloader.A()` ;
4. parcourt ses entrées ;
5. ajoute chaque paire clé/valeur avec `Request.Builder.addHeader(...)` ;
6. transmet la requête avec `Interceptor.Chain.proceed(...)`.

`Downloader.A()` retourne le champ statique `Downloader.i`.

Le client est ensuite utilisé par `OkHttpDataSource.Factory`, qui fournit la source réseau à Media3.

**Conséquence :** pour le téléchargement KVS étudié, l'en-tête `Wyze-Authorization` contenant `Center.access_token` est effectivement ajouté aux requêtes HTTP effectuées par cette source réseau.

Cela établit le mécanisme d'authentification utilisé par le téléchargement applicatif. Cela ne démontre pas encore que toute URL vidéo obtenue par un autre parcours accepte exactement le même en-tête.

### 29.4. Ce que le téléchargement applicatif reçoit réellement

Le parcours de téléchargement ne construit pas lui-même l'URL vidéo.

`KvsViewModel.downloadEventVideoFile(...)` récupère l'URI avec `IMedia.getUri()`, vérifie qu'elle n'est pas nulle, puis transmet l'objet vidéo à `WyzeMediaPlayerUtils.downloadKvs(...)`.

`downloadKvs(...)` récupère à nouveau cette URI et la transmet à `Downloader$b`.

Le composant `Downloader` utilise ensuite cette URI pour construire le `MediaItem`.

La chaîne est donc :

`IMedia.getUri()`
→ `KvsViewModel.downloadEventVideoFile(...)`
→ `WyzeMediaPlayerUtils.downloadKvs(...)`
→ `Downloader$b`
→ `Downloader.L(...)`
→ `MediaItem` / Media3
→ source OkHttp avec les en-têtes.

Le point encore inconnu est la provenance de l'URI fournie par l'objet `IMedia`.

### 29.5. Adaptateurs IMediaEventVideo et origine possible de l'URI

L'interface `IMediaEventVideo` hérite de `IMedia`. Elle ajoute notamment `getDownloadFolderPath()` et `getEventId()`. La méthode `getUri()` provient de `IMedia`.

Plusieurs classes anonymes de `LiveCameraLayout` implémentent cette interface.

Les classes utilisées pour le téléchargement et le partage, notamment :

- `LiveCameraLayout$downloadEvent$2$1` ;
- `LiveCameraLayout$downloadEvent$4$1` ;
- `LiveCameraLayout$shareEvent$2$1` ;
- `LiveCameraLayout$shareEvent$4$1` ;

reçoivent un objet `IMedia` dans leur constructeur et recopient son URI dans leur propre champ.

Un autre adaptateur, `LiveCameraLayout$getVideoPlayBackConfig$1$1`, reçoit un `IEvent` et récupère l'URI par :

`IEvent.getVideoUri()`.

Cet adaptateur constitue une piste directe vers le modèle d'événement utilisé pour la lecture. Il ne construit toutefois pas l'URI : il la récupère depuis `IEvent`.

### 29.6. Construction de EventListItem à partir de WyzeEventData

Dans `base-classes11.txt`, la méthode :

`EventPagingSourceKt.prepareForUi(List)`

parcourt une liste de `WyzeEventData`.

Pour chaque événement, elle appelle :

`EventPagingSourceKt.getVideoUrl(WyzeEventData)`.

La chaîne retournée est convertie en URI avec `Uri.parse(...)`, puis transmise au constructeur de `EventListItem`.

Le champ `EventListItem.videoUri` est donc alimenté à partir du résultat de `getVideoUrl(...)`. Le getter `EventListItem.getVideoUri()` ne fait que retourner ce champ.

### 29.7. Limite importante de EventPagingSourceKt.getVideoUrl

La méthode `EventPagingSourceKt.getVideoUrl(WyzeEventData)`, à l'offset `0x19438c`, ne construit pas d'URL.

Elle :

1. récupère `WyzeEventData.getFileList()` ;
2. parcourt les éléments `WyzeEventFileData` ;
3. ignore les éléments identifiés comme images par `isPic(...)` ;
4. vérifie `EventPagingSourceKt.isS3(WyzeEventData)` ;
5. si cette condition est vraie, récupère `WyzeEventFileData.getUrl()` ;
6. retourne cette chaîne, ou une chaîne vide si l'URL est nulle ou si aucun élément vidéo correspondant n'est trouvé.

`isS3(WyzeEventData)` vérifie la valeur de :

`WyzeEventData.getEventResources().getResourceType()`

et la compare exactement à `"s3"`.

Cette condition est importante : la méthode décrite ici sélectionne une URL de fichier lorsque la ressource de l'événement est de type `s3`.

Pour un événement dont `resourceType` vaut `"kvs"`, cette méthode ne constitue donc pas la preuve d'une récupération de l'URL de replay KVS v4.

Il faut distinguer l'URL d'un fichier S3 déjà présent dans `fileList` de l'URI exploitable par le parcours de lecture KVS.

### 29.8. Conversion de WpkEventData vers WyzeEventFileData

Dans `base-classes14.txt`, la méthode :

`com.wyze.event.widget.WyzeEventHelp.changeEventBean(WpkEventData):EventBean`

est localisée autour de l'offset `0x12013c`.

Elle construit un `WyzeEventResourceData` à partir des propriétés de `WpkEventData`, notamment :

- `start_time` vers `beginTime` ;
- `end_time` vers `endTime` ;
- `isKvs()` pour déterminer si `resourceType` doit recevoir la valeur `"kvs"`.

La méthode récupère ensuite `WpkEventData.getVideoUrl()`.

Si la chaîne n'est pas vide, elle crée un `WyzeEventFileData`, lui affecte `type = 2` et copie la chaîne dans son champ `url` avec `setUrl(...)`.

Elle effectue une opération comparable pour `getPicUrl()`, avec `type = 1`.

Enfin, elle affecte la liste obtenue à `EventBean`.

**Conclusion :** cette conversion ne génère pas l'URL vidéo. Elle copie une URL déjà présente dans `WpkEventData` vers un objet `WyzeEventFileData`.

Ce chemin doit être distingué du parcours `WyzeEventData` utilisé par `EventPagingSourceKt.prepareForUi`. La correspondance exacte entre ces modèles et le flux KVS v4 reste à établir.

### 29.9. WpkEventData.setVideoUrl : les écritures du champ ne génèrent pas l'URL

La déclaration de `WpkEventData` et le corps de `setVideoUrl(String)` ont été examinés dans `base-classes3.txt`.

La méthode `setVideoUrl(String)`, à l'offset `0x2faf20`, se limite à écrire le paramètre reçu dans le champ `videoUrl` à l'offset `0x2faf30`.

Les autres écritures identifiées dans cette classe correspondent à :

- l'initialisation du champ à une chaîne vide dans le constructeur sans argument ;
- la restauration du champ par `Parcel.readString()` dans le constructeur recevant un `Parcel`.

Aucun de ces emplacements ne construit ou ne transforme une URL.

La recherche globale des appels à `WpkEventData.setVideoUrl(String)` a ensuite identifié plusieurs sites d'appel dans les rapports DEX.

### 29.10. Sites d'appel de setVideoUrl à examiner

La recherche effectuée avec :

`grep -n -H -F 'WpkEventData;.setVideoUrl:'`

dans l'ensemble des fichiers `base-classes*.txt` a retourné notamment les références suivantes :

**base-classes14.txt**
- ligne 341318, offset `0x10f61c` ;
- ligne 341720, offset `0x10f828` ;
- ligne 342122, offset `0x10fa34` ;
- ligne 342524, offset `0x10fc40` ;
- ligne 343903, offset `0x110306` ;
- ligne 344258, offset `0x1104d2` ;
- ligne 399505, offset `0x120d7c`.

**base-classes16.txt**
- ligne 251999, offset `0x170bac` ;
- ligne 253992, offset `0x1714c4` ;
- ligne 632464, offset `0x1e2c12` ;
- ligne 632865, offset `0x1e2d68` ;
- ligne 635152, offset `0x1e2fea` ;
- ligne 635626, offset `0x1e3b5a` ;
- ligne 1205115, offset `0x2713dc` ;
- ligne 1383645, offset `0x12f6d2` ;
- ligne 1385900, offset `0x12f9e2` ;
- ligne 1386944, offset `0x12ff58`.

**base-classes19.txt**

Plusieurs autres appels sont présents, notamment entre les lignes 661494 et 686392.

Ces références sont des appels au setter : elles transmettent une chaîne à `WpkEventData.setVideoUrl(String)`. Elles ne suffisent pas à déterminer l'origine de cette chaîne.

Les méthodes englobantes et l'origine des registres transmis au setter n'ont pas encore été examinées.

### 29.11. État de preuve et prochaine investigation

**Établi :**
- le téléchargement KVS applicatif utilise `Wyze-Authorization` avec `Center.access_token` ;
- l'intercepteur OkHttp ajoute effectivement les en-têtes transmis à la Map ;
- `Downloader` reçoit une URI déjà fournie par l'objet média ;
- `EventListItem` peut obtenir une URI depuis `EventPagingSourceKt.getVideoUrl(...)` ;
- cette méthode sélectionne une URL de fichier uniquement pour les événements dont `resourceType` vaut `"s3"` ;
- `WyzeEventHelp.changeEventBean(...)` copie `WpkEventData.videoUrl` vers `WyzeEventFileData.url` sans générer l'URL ;
- `WpkEventData.setVideoUrl(String)` est un simple setter ;
- plusieurs appelants de ce setter existent dans les DEX 14, 16 et 19.

**Non établi :**
- l'origine de la chaîne passée à `setVideoUrl` ;
- la méthode qui alimente `WpkEventData.videoUrl` dans le parcours concerné ;
- le lien exact entre les appels identifiés et le flux d'événements de `GW_BE1` ;
- le mécanisme qui fournit l'URI à `IEvent.getVideoUri()` dans le parcours KVS ;
- la correspondance entre cette URI et le résultat de Replay KVS v4 ;
- la possibilité de télécharger une vidéo de la sonnette sur SERVOR.

**Prochaine étape :** examiner le premier appel à `WpkEventData.setVideoUrl(String)` dans `base-classes14.txt`, à la ligne 341318 et à l'offset `0x10f61c`. Identifier sa méthode englobante, puis suivre la valeur du registre `v3` transmis au setter jusqu'à sa source.

Il faudra procéder appel par appel et distinguer les parseurs de réponses réseau des conversions de modèles et des éventuelles constructions locales d'URL.

Aucune modification de production ni aucun téléchargement vidéo n'a été réalisé dans le cadre de cette analyse.

## 30. Mise en place d'un environnement d'investigation avec Claude Code et Ollama — 13 décembre 2026

### 30.1. Objectif

Mettre en place un agent local capable d'explorer directement les fichiers DEX et leurs cross-references, d'exécuter des recherches et de documenter les résultats, afin de réduire les allers-retours manuels de commandes Bash et de sorties copiées dans une conversation.

La priorité est de réutiliser l'installation Ollama existante sur le Mac mini, sans perturber AnythingLLM, Open WebUI, Homer, le NAS SERVOR ni les autres services.

### 30.2. Installation de Claude Code

La commande suivante a été lancée depuis le terminal du Mac mini :

`ollama launch claude`

Ollama a installé Claude Code et affiché les informations suivantes :

- Version Claude Code : `2.1.346`.
- Emplacement : `~/.local/bin/claude`.
- Avertissement : `~/.local/bin` n'est pas présent dans le `PATH` du shell. La correction proposée par l'installateur n'a pas encore été appliquée.

Le premier démarrage a présenté un sélecteur de modèles comprenant des modèles distants marqués `:cloud` et plusieurs modèles locaux.

Le modèle `gemma3:12b` apparaissait déjà dans la section « More », sans indication « not downloaded ». Aucun nouveau modèle n'a été téléchargé pendant cette étape.

### 30.3. Création de l'espace de travail et accès aux crossrefs

Le premier démarrage de Claude Code a été effectué depuis :

`/Users/florian/lavasr-audio`

À l'écran de confiance du dossier, le choix « No, exit » a été retenu. Aucun accès général à ce projet n'a donc été accordé.

Un espace de travail distinct a ensuite été créé :

`$HOME/wyze-agent-workspace`

Claude Code a été relancé avec :

```bash
mkdir -p "$HOME/wyze-agent-workspace" &&
cd "$HOME/wyze-agent-workspace" &&
ollama launch claude --model gemma3:12b -- \
  --permission-mode plan \
  --add-dir "$HOME/wyze-apk-audit-2026-11-25/dex-work/crossrefs"
```

À l'écran de confiance concernant le répertoire supplémentaire `dex-work/crossrefs`, le choix « Yes, add it » a été retenu.

La session affichait :

- Répertoire courant : `~/wyze-agent-workspace`.
- Modèle : `gemma3:12b`.
- Mode : `plan mode on`.

**Limite de sécurité :** le mode Plan est un mode de permissions de Claude Code, mais ne constitue pas une protection en lecture seule au niveau du système de fichiers. L'écran de confiance précisait que Claude Code et ses outils pouvaient lire, modifier et exécuter des fichiers dans le répertoire ajouté.

Aucune protection système supplémentaire (droits Unix, compte macOS dédié ou sandbox) n'a été mise en place à cette étape. Aucune modification des fichiers crossrefs n'a été rapportée.

### 30.4. Vérification de la connexion Ollama

La commande `/status` de Claude Code a affiché :

| Paramètre | Valeur observée |
|---|---|
| Version | `2.1.346` |
| Répertoire courant | `/Users/florian/wyze-agent-workspace` |
| Auth token | `ANTHROPIC_AUTH_TOKEN` |
| Anthropic base URL | `http://127.0.0.1:11434` |
| Modèle | `gemma3:12b` |
| Peer address | `uds:/tmp/cc-socks/4507.sock` |

La valeur `Anthropic base URL = http://127.0.0.1:11434` confirme que le point d'accès configuré pour les requêtes de modèle est le serveur Ollama local.

L'écran d'accueil affichait néanmoins le libellé « API Usage Billing ». Ce libellé ne permet pas, à lui seul, de conclure à une facturation Anthropic ni à l'absence de communications réseau annexes.

Aucun audit réseau complet de Claude Code n'a encore été réalisé.

Claude Code affichait également :

`Model "gemma3:12b" isn't recognized · context assumed to be 1m tokens`

La fenêtre de contexte effectivement utilisée par Gemma 3 dans cette intégration n'a donc pas été vérifiée. La valeur d'un million de tokens est une hypothèse par défaut affichée par Claude Code, et non une mesure de la capacité réelle du modèle.

### 30.5. Échec du test d'utilisation des outils avec Gemma 3 12B

Une mission d'analyse statique a été soumise à Claude Code afin d'examiner les quatre écritures du champ `WpkEventData.isKvs`, d'identifier leurs méthodes englobantes et de suivre l'origine des valeurs.

La mission exigeait l'utilisation des outils locaux de Claude Code pour rechercher et examiner les fichiers crossrefs, sans les modifier.

La requête a échoué immédiatement avec :

```text
API Error: 400
registry.ollama.ai/library/gemma3:12b does not support tools
```

**Conclusion établie :** le modèle Ollama `gemma3:12b` ne prend pas en charge les appels d'outils requis par cette intégration Claude Code.

Claude Code est installé et son point d'accès de modèle est configuré sur Ollama local, mais Gemma 3 12B ne permet pas de conduire l'investigation autonome demandée dans cette configuration.

L'installation de Claude Code est donc réalisée, mais l'objectif d'un agent local autonome opérationnel n'est pas atteint.

### 30.6. Ressources disponibles et modèles envisagés

Une vérification de l'espace disque du Mac mini a retourné :

- Volume de données : 460 GiB.
- Espace utilisé : 157 GiB.
- Espace disponible : 278 GiB.

La préférence exprimée est de privilégier des modèles non chinois.

Les modèles envisagés sont :

- `gemma4:12b`, modèle Google DeepMind, comme candidat à tester pour remplacer Gemma 3 ;
- un modèle Mistral, notamment Mistral Small, comme alternative française.

Aucun de ces modèles supplémentaires n'a été téléchargé ou testé dans cette séquence.

Leur compatibilité effective avec Claude Code et les appels d'outils devra être vérifiée avant toute mission d'investigation. Il faudra également vérifier le contexte réellement accepté par le modèle.

### 30.7. Outil Python de recherche ponctuelle

Un script Python autonome `wyze_probe.py` a été fourni et placé par l'utilisateur dans :

`$HOME/Downloads/wyze_probe.py`

Le script a été exécuté avec succès sur les crossrefs existantes. Il a détecté 36 fichiers `base-classes*.txt`.

Commande de test :

```bash
python3 "$HOME/Downloads/wyze_probe.py" method WpkEventData.isKvs
```

Le script a retrouvé la définition dans `base-classes3.txt`, ligne 1362217, offset `0x2f9984`, et extrait le corps suivant :

```smali
iget-boolean v0, v0, Lcom/wyze/platformkit/model/WpkEventData;.isKvs:Z
return v0
```

Une seconde recherche :

```bash
python3 "$HOME/Downloads/wyze_probe.py" search 'WpkEventData;.isKvs:Z' --limit 80
```

a retourné sept références au champ `WpkEventData.isKvs:Z` dans `base-classes3.txt` :

**Quatre écritures `iput-boolean` :**

- Ligne 1359792, offset `0x2fa602`.
- Ligne 1359927, offset `0x2fa71a`.
- Ligne 1360121, offset `0x2fa9c2`.
- Ligne 1362959, offset `0x2faca0`.

**Trois lectures `iget-boolean` :**

- Ligne 1362218, offset `0x2f9994`.
- Ligne 1363733, offset `0x2fa332`.
- Ligne 1364394, offset `0x2fb0ec`.

Le corps du getter établit que `WpkEventData.isKvs()` retourne directement le champ booléen `isKvs`.

L'origine de ce champ dépend donc de l'analyse des quatre écritures. Elle n'est pas encore déterminée.

Cet outil constitue une première automatisation des recherches ponctuelles. Il ne réalise pas encore d'indexation SQLite ni de reconstitution automatique complète des chaînes d'appels.

### 30.8. État et prochaines étapes — mise à jour du 13 décembre 2026

**État établi :**

- Claude Code `2.1.346` est installé sous `~/.local/bin/claude`.
- L'espace de travail utilisé est `~/wyze-agent-workspace`.
- Ollama expose le point d'accès local `http://127.0.0.1:11434`.
- Le modèle initial `gemma3:12b` ne prenait pas en charge les appels d'outils dans cette intégration. Le test correspondant avait échoué avec une erreur HTTP 400.
- Une session ultérieure a été lancée avec `gemma4:12b` au moyen de `ollama launch claude`.
- Après quatre tentatives infructueuses et environ 25 minutes d'attente, Claude Code a démarré. La mission exécutée ensuite a duré environ cinq minutes et s'est terminée à 21 h 37.
- Le mode Plan était activé pendant cette session.
- Le démarrage de Claude Code avec Gemma 4 est donc effectivement obtenu. Cela ne suffit toutefois pas à démontrer que toutes les fonctions d'outillage nécessaires à une investigation prolongée sont fiables.

**Limite d'accès au corpus DEX :**

Lors du lancement de la session Gemma 4, l'accès supplémentaire à :

`$HOME/wyze-apk-audit-2026-11-25/dex-work/crossrefs`

a fait l'objet d'une demande de confirmation de confiance. Le choix de refus a été retenu.

Claude Code a indiqué que la session démarrait sans ce répertoire supplémentaire. Il ne faut donc pas considérer que cette session disposait d'un accès direct aux 36 fichiers `base-classes*.txt`.

Cette situation doit être distinguée de la session Gemma 3 décrite au §30.3, dans laquelle l'accès au répertoire avait été accepté.

Le mode Plan ne constitue pas une protection système en lecture seule. Toute investigation autonome prolongée devra disposer d'un accès au corpus explicitement vérifié et d'une protection adaptée contre sa modification.

**Résultats DEX complémentaires identifiés pendant la reprise de l'analyse :**

Les recherches effectuées sur les extraits disponibles ont fait apparaître plusieurs pistes à examiner, sans les considérer comme des chaînes de provenance entièrement démontrées :

- Dans `base-classes3.txt`, plusieurs traitements comparent une valeur JSON à la chaîne `"kvs"` avant d'appeler `WpkEventData.setKvs(true)`.
- Dans `base-classes19.txt`, autour de `0x214436`, un traitement lit `resource_type`, appelle `WssCpEventUtil.isKvsOrWvs` et renseigne `isKvs`.
- Dans `base-classes21.txt`, autour de `0x105462`, un traitement lit également `resource_type`, le compare à `"kvs"` et renseigne le champ correspondant.
- Dans `base-classes16.txt`, autour de `0x12fd90` et `0x130070`, des comparaisons avec `"kvs"` sont présentes.
- Dans `base-classes23.txt`, autour de `0x1cb380`, `RecordEventVideoCard` recopie `isKvs` de `ServiceSecurityCameraEvent` vers `WpkEventData`, puis appelle `WssCpEventHelper.getEventUrl` avec le callback `RecordEventVideoCard$a`.

**Réserve :** `WssCpEventHelper` appartient au traitement `camplus.thumbnail` et le callback identifié est associé à `WssCpThumbnailConsumer`. Ces éléments ne démontrent pas que la valeur retournée est une URL de lecture vidéo. Il faut déterminer précisément la nature de cette URL avant de la raccorder au parcours Replay v4.

Ces observations ne remplacent pas l'analyse des quatre écritures de `WpkEventData.isKvs` déjà recensées au §30.7, ni l'examen des appelants de `WpkEventData.setVideoUrl` prévu au §29.10.

**Prochaine investigation : provenance de l'URL vidéo**

La mission suivante devra reprendre les travaux du §29.11 et se concentrer sur les points suivants :

1. Examiner tous les sites d'appel de `WpkEventData.setVideoUrl(String)`, notamment dans `base-classes14.txt`, `base-classes16.txt` et `base-classes19.txt`.
2. Pour chaque appel, identifier la valeur effectivement transmise au setter et remonter jusqu'à sa source : réponse réseau, objet d'événement, conversion de modèle ou autre traitement.
3. Examiner `WssCpEventHelper.getEventUrl`, `RecordEventVideoCard$a` et `WssCpThumbnailConsumer` afin d'établir si le résultat concerne une miniature, un fichier vidéo ou une autre ressource.
4. Reconstituer le parcours KVS Replay v4 depuis les données de l'événement jusqu'à la réponse du serveur et à l'affectation finale de `videoUrl`.
5. Distinguer explicitement ce parcours du mécanisme Gwell et du parcours de repli Signature2 déjà documentés dans les sections précédentes.
6. Comparer les résultats avec les données de l'événement `GW_BE1` afin de déterminer si les informations disponibles permettent de reconstruire une demande de replay exploitable.
7. Déterminer quelles opérations seraient nécessaires pour reproduire ce mécanisme depuis SERVOR et quelles informations d'authentification seraient requises.

**Conditions d'exécution et de sécurité :**

- Utiliser exclusivement le modèle local `gemma4:12b` via Ollama, afin de ne pas consommer le quota d'un modèle distant.
- Vérifier explicitement l'accès effectif aux fichiers DEX avant de commencer l'investigation.
- Prévoir un corpus de travail protégé en lecture seule au niveau du système de fichiers, tout en conservant la possibilité d'écrire les rapports et les points de reprise dans `~/wyze-agent-workspace`.
- Ne pas modifier les APK, les DEX ou les crossrefs d'origine.
- Ne pas effectuer de requête réseau vers Wyze.
- Ne pas renouveler de jeton, ne pas télécharger de vidéo et ne pas intervenir sur les services de production ou le NAS.
- Enregistrer les résultats, les références de fichiers, les lignes, les offsets et les limites de preuve dans un rapport Markdown distinct, dans `~/wyze-agent-workspace`.
- Conserver des points de reprise réguliers pour permettre de poursuivre l'analyse après interruption.

**Critère de réussite :**

L'investigation ne sera considérée comme achevée que lorsque la provenance de l'URL vidéo aura été reconstituée à partir des éléments DEX, que les parcours KVS et Gwell auront été distingués, et qu'un rapport documentera précisément les éléments établis, les hypothèses restantes et les conditions nécessaires à une récupération reproductible des vidéos sur SERVOR.

À ce stade, le démarrage de Claude Code avec Gemma 4 est obtenu, mais la capacité à mener cette investigation complète de manière autonome et l'accès effectif au corpus DEX restent à valider.

### 30.9. Protocole opérationnel pour les sessions d'investigation avec Claude Code et Ollama

Cette section définit les précautions techniques et méthodologiques à appliquer lors des sessions d'analyse DEX confiées à Claude Code avec un modèle local Ollama. Elle servira de référence pour la préparation des missions longues, notamment les sessions nocturnes autonomes.

L'objectif est de limiter les erreurs d'interprétation, les pertes de contexte, les interruptions et les modifications accidentelles du corpus. Ce protocole complète les conditions de sécurité du §30.8.

#### 30.9.1. Vérifications préalables de l'environnement

Avant toute investigation, Claude Code doit vérifier et consigner :

- La version effective de Claude Code.
- La version d'Ollama et l'état du serveur local.
- Le modèle réellement chargé et utilisé (`gemma4:12b`).
- Le point d'accès configuré, qui doit rester local (`http://127.0.0.1:11434`).
- Le répertoire de travail courant.
- Les outils effectivement disponibles et fonctionnels.
- Les répertoires auxquels la session a réellement accès.
- Les permissions effectives de lecture et d'écriture.
- Les paramètres de délai d'attente et de nouvelle tentative.
- La capacité de contexte effectivement configurée et acceptée par le modèle, sans reprendre comme une mesure fiable une valeur simplement supposée par Claude Code.

Le démarrage réussi de Claude Code ne démontre pas à lui seul que les appels d'outils fonctionnent correctement. Un test élémentaire de lecture et de recherche dans les fichiers autorisés doit être effectué avant de commencer une longue mission.

La compatibilité de Gemma 4 avec les outils doit être vérifiée dans la configuration réellement utilisée. Les résultats obtenus avec Gemma 3 ne doivent pas être extrapolés à Gemma 4.

#### 30.9.2. Gestion des délais et des interruptions

Les paramètres suivants ont été utilisés lors du lancement de Gemma 4 :

- `CLAUDE_STREAM_IDLE_TIMEOUT_MS=900000`
- `API_TIMEOUT_MS=900000`

Ils correspondent à des délais de 15 minutes. Ils réduisent le risque d'interruption pendant une opération longue, mais ne garantissent pas une exécution sans limite de durée.

Commande de référence déjà testée :

```bash
CLAUDE_STREAM_IDLE_TIMEOUT_MS=900000 API_TIMEOUT_MS=900000 ollama launch claude --model gemma4:12b -- --permission-mode plan
```

Ces paramètres ne doivent pas être considérés comme une garantie de reprise automatique. La mission doit pouvoir être reprise à partir des fichiers de suivi, même après une fermeture de session, une interruption du flux ou un redémarrage.

Il faut éviter les recherches répétitives sans résultat, les sorties massives inutiles et les tâches concurrentes qui mobiliseraient inutilement les ressources du Mac mini.

#### 30.9.3. Accès au corpus et protection des sources

Le répertoire de référence des crossrefs est :

```text
$HOME/wyze-apk-audit-2026-11-25/dex-work/crossrefs/
```

L'accès à ce répertoire doit être vérifié explicitement à chaque nouvelle session. Une option `--add-dir` présente dans une commande ne prouve pas que l'accès a été accordé : la réponse à la demande de confiance et le résultat effectif de la lecture doivent être contrôlés.

Le mode Plan de Claude Code ne constitue pas une protection système en lecture seule.

Avant une mission prolongée, il faut donc mettre en place une séparation effective :

- Corpus DEX et crossrefs d'origine : lecture seule au niveau du système de fichiers.
- Espace de travail de l'agent : écriture autorisée uniquement dans le répertoire de mission prévu.
- Rapports, journaux et points de reprise : enregistrés dans l'espace de travail.
- Aucun accès en écriture aux APK, DEX, crossrefs d'origine, archives d'audit ou fichiers de production.

La méthode de protection retenue doit être vérifiée avant de lancer la mission. Il ne faut pas modifier les permissions du corpus d'origine sans autorisation explicite.

#### 30.9.4. Précautions spécifiques à l'interprétation des dumps DEX

**A. Ne pas confondre unités de code et octets**

Dans les dumps DEX, la valeur `insns size` est exprimée en unités de code de 16 bits, et non directement en octets.

Il faut donc multiplier cette valeur par deux pour obtenir la taille en octets du tableau d'instructions.

Exemple :

```text
insns size : 529
```

Cela correspond à :

```text
529 unités de 16 bits = 1058 octets
```

Cette conversion concerne la taille du tableau d'instructions. Elle ne doit pas être appliquée aveuglément à tous les offsets rencontrés dans les dumps.

Pour chaque valeur numérique, Claude Code doit préciser ce qu'elle représente et son unité :

- Offset dans le fichier DEX.
- Offset de méthode ou de structure.
- Position dans le dump textuel.
- Numéro de ligne.
- Taille en unités de code de 16 bits.
- Taille en octets.

Les offsets hexadécimaux affichés dans les dumps doivent être conservés exactement. Leur signification doit être vérifiée avant toute conversion ou comparaison.

**B. Vérifier l'en-tête complet de chaque méthode**

Aucun extrait de code ne doit être interprété isolément sans identification de la méthode qui le contient.

Pour chaque méthode étudiée, relever autant que possible :

- Le nom du fichier `base-classesXX.txt`.
- Le descripteur complet de la classe.
- Le nom de la méthode.
- Son prototype et ses types de paramètres et de retour.
- Son numéro ou identifiant de méthode lorsqu'il est disponible.
- Son offset.
- Ses flags et son type d'accès.
- Les informations de registres (`registers_size`, `ins_size`, `outs_size` lorsqu'elles sont présentes).
- La valeur `insns size`.
- Le début et la fin du corps de méthode.

Si un extrait commence au milieu d'une méthode, remonter jusqu'à son en-tête avant de tirer une conclusion.

Les extractions par `grep`, `sed` ou scripts doivent conserver suffisamment de contexte pour identifier sans ambiguïté la méthode concernée.

**C. Reconstituer correctement les registres et les appels**

Lorsqu'une valeur est suivie à travers plusieurs instructions, il faut :

- Identifier le registre source et le registre destination de chaque instruction.
- Suivre les éventuels `move`, `move-object` et conversions.
- Examiner les instructions `invoke-*` et leurs arguments dans le bon ordre.
- Examiner l'instruction `move-result*` immédiatement associée à l'appel.
- Tenir compte des paramètres de méthode et de leur correspondance avec les registres.
- Tenir compte des valeurs larges occupant deux registres (`long` et `double`).
- Ne pas confondre un registre local avec un registre de paramètre.
- Remonter jusqu'à la véritable source de la donnée, et non s'arrêter au premier appel intermédiaire.

Toute chaîne de provenance doit être vérifiable instruction par instruction.

**D. Distinguer les opérations de sérialisation, les conversions et les affectations**

Un setter ne démontre pas que la valeur qu'il reçoit a été générée à cet endroit. De même, une méthode de conversion ou de sérialisation ne prouve pas l'origine d'une donnée.

Il faut distinguer :
- La lecture d'une valeur depuis une réponse ou un objet.
- La conversion d'un modèle vers un autre.
- La copie d'un champ.
- L'affectation par setter.
- La construction effective d'une URL.
- L'utilisation finale de cette URL par le lecteur vidéo.

Une conclusion sur la provenance de `videoUrl` doit remonter jusqu'à la source réelle de la valeur.

#### 30.9.5. Organisation obligatoire des fichiers de suivi

Chaque mission longue doit disposer de son propre sous-répertoire dans :

```text
~/wyze-agent-workspace/
```

Pour la prochaine investigation, le répertoire proposé est :

```text
~/wyze-agent-workspace/nightly-kvs-investigation/
```

Les fichiers suivants doivent être créés dès le début de la mission :

| Fichier | Contenu |
|---|---|
| `00-SESSION.md` | Date, versions, modèle, configuration, permissions et accès vérifiés. |
| `01-PLAN.md` | Objectif, questions, ordre des investigations et critères de réussite. |
| `02-INDEX-METHODES.md` | Inventaire des classes, méthodes, prototypes et offsets examinés. |
| `03-ANALYSE-ISKV.md` | Analyse des quatre écritures de `WpkEventData.isKvs` et de leur provenance. |
| `04-VIDEOURL-CALLSITES.md` | Analyse des appels à `WpkEventData.setVideoUrl(String)` et des valeurs transmises. |
| `05-KVS-REPLAY-V4.md` | Reconstitution du parcours KVS Replay v4 jusqu'à l'URL vidéo. |
| `06-GWELL-COMPARAISON.md` | Analyse séparée du mécanisme Gwell et comparaison avec KVS. |
| `07-PREUVES.md` | Références précises aux fichiers, lignes, méthodes, offsets et extraits justificatifs. |
| `08-QUESTIONS-OUVERTES.md` | Hypothèses, contradictions, inconnues et pistes non résolues. |
| `JOURNAL.md` | Historique chronologique des opérations, recherches et résultats. |
| `ETAT-REPRISE.md` | État courant de la mission et instructions précises pour reprendre après interruption. |

Ces fichiers sont des documents de travail. Ils ne doivent pas être confondus avec le rapport d'audit public du dépôt GitHub.

Le journal et le fichier d'état de reprise doivent être actualisés après chaque étape significative, et impérativement avant toute interruption volontaire.

Les recherches répétitives peuvent être automatisées par des scripts locaux, mais les scripts et leurs résultats doivent rester dans le répertoire de mission. Le corpus source ne doit jamais être modifié.

#### 30.9.6. Exigences de preuve et qualification des résultats

Chaque résultat doit être classé dans l'une des catégories suivantes :

- **Établi** : démontré directement par les instructions ou les données examinées.
- **Vérifié** : confirmé par une seconde méthode ou une autre source indépendante.
- **Hypothèse** : interprétation plausible qui reste à démontrer.
- **Inconnu** : information qui n'a pas été retrouvée.
- **Contradiction** : éléments incompatibles qui nécessitent une investigation supplémentaire.

Une affirmation doit être accompagnée de références permettant de la retrouver :

- Fichier exact.
- Classe et méthode.
- Prototype.
- Offset et, si nécessaire, numéro de ligne.
- Extrait de code pertinent.
- Explication du raisonnement reliant l'observation à la conclusion.

Il est interdit de présenter comme démontrée une conclusion fondée uniquement sur le nom d'une méthode, d'une classe, d'une variable ou d'un package.

Exemple : la présence de `WssCpEventHelper.getEventUrl` ne permet pas à elle seule de conclure à la production d'une URL de lecture vidéo. Son association avec `camplus.thumbnail` et `WssCpThumbnailConsumer` impose de déterminer la nature exacte de la ressource retournée avant de la rattacher au parcours Replay v4.

#### 30.9.7. Règles de conduite d'une mission nocturne prolongée

Claude Code doit travailler de manière autonome dans le périmètre autorisé, sans attendre une validation humaine à chaque recherche documentaire.

Il doit néanmoins respecter les règles suivantes :

1. Lire les sections pertinentes du rapport existant avant de commencer, afin d'éviter les doublons et les conclusions déjà invalidées.
2. Vérifier les accès et les outils avant de lancer les analyses.
3. Suivre une question jusqu'à sa résolution ou documenter précisément le blocage.
4. Ne pas répéter indéfiniment une recherche qui échoue.
5. En cas de piste bloquée, passer à une autre piste utile et revenir ensuite si nécessaire.
6. Ne pas s'arrêter après quelques résultats intéressants si des appels ou des sources restent à examiner.
7. Ne pas inventer de résultats, de chemins de fichiers, d'offsets ou de vérifications.
8. Ne pas modifier le rapport GitHub pendant la mission.
9. Ne pas effectuer de requête réseau vers Wyze, de renouvellement de jeton, de téléchargement de vidéo ou d'opération sur le NAS.
10. Conserver un état de reprise suffisamment précis pour qu'une autre session puisse continuer sans recommencer les travaux.

Si le contexte du modèle devient insuffisant, Claude Code doit produire un état de reprise complet avant de poursuivre dans une nouvelle session.

#### 30.9.8. Bilan obligatoire en fin de mission

À la fin de la session, Claude Code doit produire un bilan qui distingue clairement :

- Les objectifs atteints.
- Les chaînes de provenance entièrement reconstituées.
- Les éléments vérifiés mais encore incomplets.
- Les hypothèses non démontrées.
- Les contradictions rencontrées.
- Les opérations impossibles ou bloquées, avec leurs raisons.
- Les fichiers de preuve et de suivi créés.
- Les prochaines étapes concrètes, classées par priorité.

Le fichier `ETAT-REPRISE.md` doit être actualisé une dernière fois. Le rapport final doit permettre de reprendre l'investigation sans dépendre de l'historique de la conversation Claude Code.

Ce protocole est destiné à être réutilisé dans les futurs prompts de mission. Il ne remplace pas la définition de l'objectif technique : chaque mission doit conserver un périmètre précis, des critères de réussite mesurables et des interdictions explicites.

### 30.10. Activation effective de `/goal` dans Claude Code — incident et résolution — 14 décembre 2026

Cette section consigne un incident rencontré pendant le lancement de la mission `nightly-kvs-investigation`. Il a montré qu'il ne suffit pas de voir la chaîne de caractères `/goal` au début d'un texte pour pouvoir conclure que Claude Code a enregistré un objectif actif.

#### 30.10.1. Incident observé

Le prompt initial préparé pour la mission commençait bien par une commande de cette forme :

```text
/goal Poursuis automatiquement la mission nightly-kvs-investigation, tour après tour, jusqu'à ce que les critères techniques soient satisfaits ou que 75 tours aient été évalués. [...]
```

La commande était suivie du cahier des charges détaillé : reprise depuis `ETAT-REPRISE.md` et `JOURNAL.md`, priorités KVS Replay v4, preuves DEX, mise à jour des rapports, restrictions de sécurité et poursuite automatique.

Cependant, après le lancement de l'investigation, l'interrogation de l'état de Goal avait renvoyé :

```text
Goal
No goal set
/goal <condition> to set one
```

Le fait que le texte du prompt commence par `/goal` n'avait donc pas produit un objectif enregistré dans la session. La mission pouvait effectuer des recherches pendant son tour courant, mais aucun état Goal actif n'était établi.

#### 30.10.2. Résolution effectivement observée

Après un bilan de recherche, la commande a été saisie directement dans l'interface interactive de Claude Code, comme une commande slash autonome, et non intégrée au corps d'un long prompt :

```text
/goal La mission nightly-kvs-investigation n'est terminée que lorsque la chaîne KVS Replay v4 est reconstruite et documentée avec preuves, que l'origine de resource_version est établie ou précisément déclarée indéterminable après vérification, que le fallback Signature2 est expliqué, que le transfert de l'URL jusqu'au lecteur est démontré et que les rapports sont cohérents. Poursuis automatiquement d'un tour au suivant. À chaque tour, reprends depuis ETAT-REPRISE.md, effectue une investigation nouvelle, sauvegarde les preuves dans reports/ et actualise JOURNAL.md et ETAT-REPRISE.md. Ne déclare pas la mission terminée sur la base d'une simple synthèse.
```

Cette fois, Claude Code a affiché :

```text
Goal set: La mission nightly-kvs-investigation [...]
Goal active
running 21s

Goal: La mission nightly-kvs-investigation [...]
```

La condition complète était réaffichée dans l'état de la session. C'est la confirmation observable que l'objectif était désormais enregistré et actif. La session poursuivait alors l'analyse de `base-classes15.txt`.

#### 30.10.3. Règle opérationnelle à appliquer désormais

Pour toute mission nécessitant une poursuite multi-tour :

1. Lancer Claude Code et préparer l'environnement de travail conformément au §30.9.
2. Envoyer le prompt de mission comme consignes de travail, sans considérer la présence éventuelle de la chaîne `/goal` dans ce texte comme une activation suffisante.
3. Dans l'interface interactive de Claude Code, saisir ensuite `/goal` suivi de la condition de réussite, comme commande slash autonome. Ne pas l'inclure au milieu d'un bloc de texte destiné au modèle.
4. Attendre la réponse de Claude Code. Vérifier qu'elle indique explicitement `Goal set` et/ou `Goal active`, et que la condition affichée correspond à celle voulue.
5. En cas de doute, saisir `/goal` seul pour consulter l'état. Si la réponse indique `No goal set`, aucun objectif n'est actif : ressaisir la commande complète dans l'interface interactive.
6. Ne pas confondre le lancement d'un tour d'analyse, le mode d'autorisation des outils et l'activation de Goal : ce sont des états distincts qui doivent être contrôlés séparément.

**Règle de preuve :** ne jamais écrire dans un compte rendu que Goal est actif sur la seule base du prompt préparé ou de la présence de `/goal` dans celui-ci. Seul l'état retourné par Claude Code après l'exécution de la commande permet de le confirmer.

#### 30.10.4. Limite constatée dans la résolution

Le premier prompt demandait que 75 tours soient évalués au maximum. La commande slash finalement activée ne reprenait pas cette limite. L'état affiché confirmait donc l'objectif technique et la poursuite multi-tour, mais ne confirmait pas une limite de 75 tours. Pour toute prochaine mission avec un plafond de tours ou de durée, cette limite doit figurer explicitement dans la condition transmise à la commande `/goal`, puis être contrôlée dans l'état affiché.

L'activation de Goal ne constitue pas une garantie d'exécution pendant une durée fixe ni une preuve que les critères techniques sont atteints. Elle établit que Claude Code dispose d'une condition de poursuite à évaluer. Les résultats doivent toujours être contrôlés dans les rapports et les preuves sources, conformément au §30.9.

#### 30.10.5. Leçon à retenir

L'incident ne provenait pas d'une condition de réussite mal formulée : le texte initial contenait bien une condition explicite et commençait bien par `/goal`. L'erreur a été de ne pas vérifier que cette commande avait été interprétée et enregistrée comme commande slash par l'interface Claude Code.

À l'avenir, l'ordre fiable est donc : **préparer le prompt, exécuter `/goal` séparément dans l'interface, vérifier `Goal active`, puis seulement compter sur la poursuite multi-tour.**

### 30.11. PostgreSQL 17 dédié à l'archive Wyze et réseau Docker — installation et validation — 14 décembre 2026

Cette section consigne la préparation de l'infrastructure PostgreSQL dédiée au futur collecteur Wyze sur le NAS SERVOR. L'objectif est de disposer d'une base indépendante du PostgreSQL interne de DSM, puis de démontrer qu'un conteneur connecté au réseau Docker dédié peut s'y authentifier et effectuer des opérations SQL.

À la date de rédaction, le collecteur Wyze lui-même n'est pas encore déployé et aucune récupération vidéo n'a été effectuée par cette infrastructure.

#### 30.11.1. Décision d'architecture : préserver le PostgreSQL interne DSM

L'inventaire a mis en évidence deux installations distinctes :

| Élément | PostgreSQL interne DSM | PostgreSQL SynoCommunity |
|---|---|---|
| Version | 11.11 | 17.12 |
| Exécutable | `/usr/bin/postgres` | `/volume1/@appstore/postgresql/bin/postgres` |
| Répertoire de données | `/var/services/pgsql` | `/volume1/@appdata/postgresql/data` |
| Port constaté | 5432, écoute sur `127.0.0.1` | 5433 |
| Rôle | Services internes Synology | Base dédiée au projet Wyze |

Le PostgreSQL interne DSM est utilisé par plusieurs composants Synology. Il ne doit pas être modifié, redémarré, reconfiguré ni utilisé pour les données du projet Wyze.

L'instance SynoCommunity est indépendante et constitue la cible de la base applicative.

Le paquet installé est `postgresql 17.12-7`. Son répertoire de données est détenu par `sc-postgresql:synocommunity`, avec des permissions restrictives : répertoire en mode 700 et fichiers de configuration sensibles en mode 600.

#### 30.11.2. État du service SynoCommunity et anomalie de supervision

Les vérifications ont établi les faits suivants :

- Le processus PostgreSQL 17.12 est effectivement présent, avec ses processus auxiliaires.
- `pg_ctl status`, exécuté sous le compte `sc-postgresql`, indique que le serveur fonctionne (PID observé : 15745).
- `pg_isready -h 127.0.0.1 -p 5433` indique que le serveur accepte les connexions.
- Les sockets observées sont `127.0.0.1:5432` pour PostgreSQL DSM et `0.0.0.0:5433` ainsi que `:::5433` pour PostgreSQL 17.
- En revanche, `synopkg status postgresql` a retourné le statut 263, avec le message `failed to get unit status` et une présentation du paquet comme arrêté.

Cette divergence entre l'état réel du processus et le statut remonté par `synopkg` n'a pas été expliquée.

Aucune modification du script de service et aucun redémarrage n'ont été entrepris pour corriger cet affichage. Avant toute opération future nécessitant un redémarrage, il faudra comprendre le mécanisme de supervision DSM et cette anomalie.

#### 30.11.3. Réseau Docker dédié et accès PostgreSQL

Le réseau Docker dédié a été créé avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Nom | `wyze-net` |
| Pilote | `bridge` |
| Sous-réseau | `172.28.50.0/24` |
| Passerelle | `172.28.50.1` |
| Interface hôte | `docker-ede59e9d` |
| IPv6 | désactivé |

Commande utilisée :

```bash
sudo docker network create --driver bridge \
  --subnet 172.28.50.0/24 \
  --gateway 172.28.50.1 \
  wyze-net
```

Un premier test avec `busybox:1.36.1` a confirmé que le port TCP 5433 de la passerelle `172.28.50.1` était accessible depuis un conteneur connecté à `wyze-net`.

Configuration PostgreSQL 17 observée :

```conf
listen_addresses = '*'
port = 5433
unix_socket_directories = '/volume1/@appdata/postgresql'
```

Le paramètre `listen_addresses` implique une écoute sur les interfaces IPv4 et IPv6. L'autorisation des connexions est contrôlée séparément par `pg_hba.conf`.

La règle dédiée au collecteur est :

```conf
host    wyze_archive    wyze_collector    172.28.50.0/24    scram-sha-256
```

Une sauvegarde du fichier original a été créée avant modification :

```text
/volume1/@appdata/postgresql/data/pg_hba.conf.pre-wyze-20261214
```

La sauvegarde a conservé le propriétaire et les permissions du fichier original. Le fichier modifié appartient à `sc-postgresql:synocommunity` et est en mode 600.

Le rechargement a été demandé sans redémarrer le serveur :

```bash
sudo -u sc-postgresql \
  /var/packages/postgresql/target/bin/pg_ctl \
  -D /volume1/@appdata/postgresql/data reload
```

Résultat observé : `server signaled`.

La vue `pg_hba_file_rules` a confirmé la règle à la ligne 125, sans erreur de syntaxe :

| Champ | Valeur |
|---|---|
| database | `{wyze_archive}` |
| user_name | `{wyze_collector}` |
| address | `172.28.50.0` |
| netmask | `255.255.255.0` |
| auth_method | `scram-sha-256` |
| error | NULL |

La vérification du masque confirme bien le sous-réseau `172.28.50.0/24`.

#### 30.11.4. Création du rôle et de la base applicatifs

Les objets suivants ont été créés sur PostgreSQL 17.12 :

- Rôle de connexion : `wyze_collector`.
- Limite de connexions : 5.
- Base : `wyze_archive`.
- Propriétaire de la base : `wyze_collector`.
- Encodage : UTF8.
- Locale observée : `en_US.UTF8`.

Création du rôle :

```sql
CREATE ROLE wyze_collector
    LOGIN
    CONNECTION LIMIT 5;
```

Création de la base :

```sql
CREATE DATABASE wyze_archive
    OWNER wyze_collector;
```

Le mot de passe du rôle a été défini de manière interactive avec la méta-commande :

```text
\password wyze_collector
```

Le secret n'est pas consigné dans ce document et ne doit jamais être copié dans le dépôt, dans les journaux ou dans une commande conservée dans l'historique du shell.

Les vérifications SQL ont confirmé :

- `wyze_archive` est la base courante lors de la connexion de test.
- Son propriétaire est `wyze_collector`.
- `datallowconn = true`.
- Le propriétaire du schéma `public` est `pg_database_owner`.

Ce dernier résultat est normal sur PostgreSQL récent : `pg_database_owner` représente le propriétaire de la base courante pour les privilèges concernés.

Une première tentative de création du rôle avait échoué à cause d'une commande SQL incomplète recollée dans le tampon `psql`. Le tampon a été réinitialisé avec `\r`, puis les commandes ont été exécutées séparément et ont répondu respectivement `CREATE ROLE` et `CREATE DATABASE`. Cette erreur de saisie n'a laissé aucun objet partiellement créé.

#### 30.11.5. Test des privilèges SQL du rôle applicatif

Une connexion TCP locale a été ouverte avec le rôle `wyze_collector`, sur la base `wyze_archive`, avec demande interactive du mot de passe.

La requête :

```sql
SELECT current_database(), current_user;
```

a renvoyé :

```text
current_database | current_user
-----------------+--------------
wyze_archive     | wyze_collector
```

Le rôle a ensuite réussi les opérations suivantes :

```sql
CREATE TABLE test_connection (
    id integer PRIMARY KEY,
    message text
);

INSERT INTO test_connection VALUES (1, 'Connexion Wyze OK');

SELECT * FROM test_connection;

DROP TABLE test_connection;
```

Résultats observés : `CREATE TABLE`, `INSERT 0 1`, lecture de la ligne insérée, puis `DROP TABLE`.

Cela démontre que le rôle applicatif peut créer, alimenter, lire et supprimer une table dans sa base. La table de test a été supprimée ; elle ne fait pas partie du schéma permanent.

Une première commande avait utilisé par inadvertance le client `psql` interne DSM 11.11 contre le serveur 17.12, ce qui a produit l'avertissement de différence de versions.

Pour les opérations futures, utiliser explicitement le client du paquet :

```bash
/var/packages/postgresql/target/bin/psql --version
```

Le test final depuis Docker a bien utilisé le client PostgreSQL 17.12.

#### 30.11.6. Test de bout en bout depuis un conteneur Docker

Aucune image PostgreSQL n'était initialement présente sur le NAS. L'image officielle `postgres:17-alpine` a été téléchargée pour utiliser son client `psql`. Elle a servi uniquement de client temporaire ; aucun serveur PostgreSQL supplémentaire n'a été démarré.

Téléchargement :

```bash
sudo docker pull postgres:17-alpine
```

Connexion depuis un conteneur éphémère connecté à `wyze-net` :

```bash
sudo docker run --rm -it \
  --network wyze-net \
  postgres:17-alpine \
  psql -h 172.28.50.1 -p 5433 \
  -U wyze_collector -d wyze_archive -W
```

Le mot de passe a été saisi à l'invite interactive, sans être placé dans la ligne de commande.

La requête suivante a été exécutée depuis le conteneur :

```sql
SELECT
    current_database(),
    current_user,
    inet_client_addr(),
    inet_server_addr();

SHOW server_version;
```

Résultat observé :

| Champ | Valeur |
|---|---|
| current_database | `wyze_archive` |
| current_user | `wyze_collector` |
| inet_client_addr | `172.28.50.2` |
| inet_server_addr | `172.28.50.1` |
| server_version | `17.12` |

La connexion SCRAM a réussi depuis le conteneur.

Le conteneur temporaire a été supprimé automatiquement à la sortie grâce à `--rm`. L'image `postgres:17-alpine` reste téléchargée dans le cache Docker et pourra resservir aux diagnostics.

**Conclusion établie :** le chemin réseau Docker `wyze-net` → passerelle hôte `172.28.50.1` → PostgreSQL 17.12 sur le port 5433 fonctionne. La règle `pg_hba.conf` correspondante est chargée ; le rôle `wyze_collector` s'authentifie et accède à `wyze_archive`.

#### 30.11.7. Sécurité et limites de ce qui a été validé

- L'authentification configurée est `scram-sha-256`.
- Le chiffrement TLS PostgreSQL est désactivé (`ssl = off`) et aucun certificat ou fichier de clé serveur n'a été trouvé dans le répertoire de données lors de l'inspection.
- SCRAM protège l'authentification ; il ne chiffre pas à lui seul le trafic SQL. Le test effectué concerne un conteneur et le serveur PostgreSQL sur le même NAS, via le bridge Docker dédié. Si l'architecture réseau ou le modèle de menace évolue, réévaluer le besoin de TLS.
- Le serveur écoute actuellement sur toutes les interfaces, tandis que les règles HBA observées limitent les connexions TCP autorisées aux règles locales et à la règle dédiée au sous-réseau Docker. Ne pas confondre écoute réseau et autorisation d'authentification.
- La règle HBA ne remplace pas une politique de pare-feu. Toute évolution des interfaces, du réseau Docker ou des règles HBA doit être réévaluée.
- Aucun mot de passe, jeton Wyze ou secret d'API n'est consigné ici.
- Aucun conteneur collecteur Wyze permanent n'a encore été créé.
- Aucun événement Wyze n'a été interrogé et aucune vidéo n'a été téléchargée dans le cadre de cette étape.
- Les archives existantes sous `/volume1/Wyze-Archive` n'ont pas été modifiées.

#### 30.11.8. État et prochaines étapes

**Établi et vérifié :**

1. Une instance PostgreSQL 17.12 indépendante du PostgreSQL interne DSM 11.11 fonctionne sur SERVOR.
2. La base `wyze_archive` et le rôle `wyze_collector` existent ; le rôle a un mot de passe défini interactivement et une limite de cinq connexions.
3. La règle HBA dédiée au réseau `172.28.50.0/24` est chargée et ne présente pas d'erreur.
4. Le rôle peut effectuer des opérations DDL/DML élémentaires dans sa base.
5. Un conteneur sur `wyze-net` s'est authentifié et a interrogé le serveur PostgreSQL 17.12 avec succès.

**À faire avant le déploiement du collecteur :**

1. Concevoir le schéma SQL de suivi des appareils, événements, ressources KVS, états de récupération, tentatives et chemins des fichiers archivés. Les vidéos ne doivent pas être stockées dans PostgreSQL : conserver les MP4 et JSON sur le volume d'archive.
2. Définir le conteneur applicatif, son image, son utilisateur non privilégié, ses volumes persistants et sa politique de redémarrage.
3. Préparer le stockage du secret PostgreSQL hors du dépôt Git et hors des lignes de commande ou journaux.
4. Définir précisément le montage en écriture limité au répertoire d'archive nécessaire ; garder les corpus d'audit et les autres données en lecture seule.
5. Vérifier le mécanisme de supervision DSM à l'origine du statut 263 contradictoire du paquet SynoCommunity avant toute opération exigeant un redémarrage.
6. Déployer d'abord le collecteur en mode contrôlé, sans téléchargement continu ni flux live, puis tester la récupération d'un événement ciblé avant toute automatisation périodique.

Cette étape valide uniquement l'infrastructure de stockage relationnel et son accès depuis Docker. Elle ne démontre pas encore que l'API Wyze peut fournir une URL KVS Replay exploitable, ni que le collecteur saura récupérer les vidéos.

### 30.12. Création du schéma d'archivage et première ingestion GW_BE1 — 14 décembre 2026

Cette étape poursuit la préparation de PostgreSQL sur SERVOR. Elle ne concerne plus l'installation du serveur, la création de la base ou la connexion Docker, déjà documentées en §30.11. Elle porte exclusivement sur la structure des données Wyze et l'enregistrement d'un premier événement KVS.

#### 30.12.1. Création du schéma `wyze`

Dans la base `wyze_archive`, connectée avec le rôle `wyze_collector`, un schéma `wyze` a été créé.

Cinq tables ont été définies et vérifiées :

| Table | Fonction |
|---|---|
| `wyze.devices` | Référentiel des appareils Wyze. |
| `wyze.events` | Événements détectés et leurs données brutes. |
| `wyze.event_resources` | Ressources associées aux événements, notamment KVS. |
| `wyze.retrieval_attempts` | Historique des tentatives de récupération. |
| `wyze.archive_files` | Référencement des fichiers effectivement archivés. |

Les tables utilisent des identifiants `BIGINT GENERATED ALWAYS AS IDENTITY` et des clés étrangères pour relier les appareils, les événements, leurs ressources, les tentatives de récupération et les fichiers archivés.

Les données JSON sont stockées dans des colonnes `JSONB`. Les horodatages sont stockés en `TIMESTAMPTZ` et les tailles de fichiers en octets (`BIGINT`).

La structure distingue ainsi :
- l'existence d'un événement Wyze ;
- l'existence d'une ressource vidéo associée ;
- les tentatives effectuées pour récupérer cette ressource ;
- l'existence d'un fichier effectivement archivé.

**Point important :** l'enregistrement d'une ressource KVS ne signifie pas que sa vidéo a été récupérée. La table `archive_files` est destinée à référencer les fichiers réellement obtenus et vérifiés.

#### 30.12.2. Index et correction de la stratégie d'identification

Les index suivants ont été créés :

- `events_device_time_idx` : recherche des événements d'un appareil par date décroissante ;
- `events_source_key_idx` : recherche par identifiant source lorsqu'il existe ;
- `events_device_payload_idx` : recherche par appareil et empreinte SHA-256 du payload ;
- index sur `event_resources.event_id` ;
- index sur le type et la version de ressource ;
- index sur les tentatives par événement et date ;
- index sur les tentatives par résultat et date ;
- index sur les fichiers par événement et par empreinte SHA-256.

Une première version avait défini un index unique sur `(device_id, payload_sha256)`.

Cette contrainte a été abandonnée : deux événements distincts peuvent parfaitement présenter un payload identique. Une empreinte identique ne constitue donc pas une preuve d'identité entre deux événements.

L'index a été remplacé par un index ordinaire non unique :

```sql
CREATE INDEX events_device_payload_idx
ON wyze.events(device_id, payload_sha256)
WHERE payload_sha256 IS NOT NULL;
```

La contrainte de format SHA-256 reste présente : une empreinte renseignée doit comporter 64 caractères hexadécimaux minuscules.

Cette correction évite de fusionner ou de rejeter à tort des événements distincts.

#### 30.12.3. Enregistrement de la sonnette GW_BE1

Le premier appareil a été enregistré à partir des informations précédemment obtenues par l'API Wyze `get_object_list`.

Valeurs enregistrées :

| Champ | Valeur |
|---|---|
| `device_id` | `GW_BE1_7C78B2A71D53` |
| `device_name` | `Sonnette Grille` |
| `product_model` | `GW_BE1` |
| `product_type` dans les métadonnées | `Camera` |
| `source` dans les métadonnées | `get_object_list` |

L'identifiant `GW_BE1_7C78B2A71D53` correspond à la valeur retournée dans le champ `mac` par l'API Wyze. Il ne faut pas le présenter comme une adresse MAC Ethernet physique vérifiée.

L'insertion a retourné l'identifiant interne `id = 1`.

L'appareil est enregistré comme actif. Les champs `first_seen_at` et `last_seen_at` sont destinés à suivre son observation dans le temps.

Aucune nouvelle insertion de cet appareil n'est nécessaire pour poursuivre les essais.

#### 30.12.4. Première ingestion d'un événement

Le premier événement enregistré provient du fichier d'audit filtré :

`06-event-GW_BE1-filtered.json`

Son contenu est le suivant :

```json
{
  "event_date_utc": "2026-11-23T08:15:17.004Z",
  "event_category": 0,
  "event_resources": [
    {
      "resource_type": "kvs",
      "resource_version": 3,
      "required": true,
      "begin_time": 1795421717004,
      "end_time": 1795421737004,
      "is_playable": true
    }
  ]
}
```

Les valeurs temporelles ont été vérifiées :

- début : `1795421717004` ms, soit `2026-11-23T08:15:17.004Z` ;
- fin : `1795421737004` ms, soit `2026-11-23T08:15:37.004Z` ;
- durée : 20 secondes.

L'événement a été associé à l'appareil interne `id = 1`.

La ressource KVS enregistrée présente les caractéristiques suivantes :

| Champ | Valeur |
|---|---|
| `resource_type` | `kvs` |
| `resource_version` | `3` |
| `required` | `true` |
| `is_playable` | `true` |
| `begin_time` | `2026-11-23T08:15:17.004Z` |
| `end_time` | `2026-11-23T08:15:37.004Z` |

L'insertion de l'événement et de sa ressource a été effectuée dans une transaction.

L'événement a reçu l'identifiant interne `event_id = 1` et la ressource l'identifiant `resource_id = 1`.

Les champs `source_event_key`, `event_type` et `payload_sha256` de l'événement sont restés à `NULL`, car les informations disponibles ne permettaient pas de les renseigner de façon fiable.

**Limite de provenance :** le JSON utilisé est une version filtrée produite pendant l'audit. Il ne doit pas être présenté comme la réponse API originale complète. Il ne contient notamment ni identifiant source d'événement, ni URL vidéo, ni `file_id`.

#### 30.12.5. Vérification de l'ingestion

Une requête de jointure entre les tables `devices`, `events` et `event_resources` a confirmé la cohérence de l'enregistrement.

Résultat vérifié :

| Élément | Valeur |
|---|---|
| Appareil | Sonnette Grille |
| Modèle | GW_BE1 |
| Identifiant événement interne | `1` |
| Date de l'événement | `2026-11-23 16:15:17.004+08` |
| Timestamp Unix en ms | `1795421717004` |
| Identifiant ressource interne | `1` |
| Type de ressource | `kvs` |
| Version | `3` |
| Ressource requise | `true` |
| Ressource lisible | `true` |

Le décalage horaire affiché (`+08`) correspond à l'heure locale de SERVOR ; il ne modifie pas l'instant UTC enregistré.

À ce stade, les volumes attendus sont :

| Table | Nombre de lignes |
|---|---:|
| `wyze.devices` | 1 |
| `wyze.events` | 1 |
| `wyze.event_resources` | 1 |
| `wyze.retrieval_attempts` | 0 |
| `wyze.archive_files` | 0 |

La première ingestion est donc validée au niveau de la base relationnelle.

#### 30.12.6. Limites et précautions avant développement du collecteur

Cette étape valide le stockage des métadonnées et les relations entre les objets. Elle ne valide pas encore la récupération effective d'une vidéo Wyze.

Plusieurs points restent à traiter :

1. **Identité des événements :** aucun identifiant source stable n'a encore été établi pour cet événement. Le hash du payload ne doit pas servir seul de clé d'unicité.
2. **Provenance des données :** le champ `raw_payload` contient ici un JSON filtré. Il faudra distinguer explicitement les réponses API originales des données filtrées ou transformées.
3. **Conservation des originaux :** JSON originaux, réponses API et vidéos doivent être conservés sous forme de fichiers sur le volume d'archive, avec leurs empreintes SHA-256. `JSONB` ne préserve pas les octets originaux ni leur mise en forme.
4. **Version de ressource :** `resource_version` est actuellement stocké en `TEXT`. Ce choix devra être confronté au contrat réel des API Wyze avant de figer l'interface du collecteur.
5. **Idempotence :** les règles d'insertion et de mise à jour devront empêcher les doublons sans fusionner des événements distincts.
6. **Traçabilité :** les valeurs possibles de `retrieval_attempts.outcome` et la sémantique de `last_seen_at` restent à formaliser.
7. **Sécurité :** le rôle et le mot de passe PostgreSQL ne doivent pas être inscrits dans le dépôt Git, les scripts en clair ou les journaux. Le trafic PostgreSQL testé précédemment n'est pas chiffré par TLS (`ssl=off`).
8. **Stockage vidéo :** les vidéos ne doivent pas être stockées dans PostgreSQL. La base ne doit conserver que leurs chemins, tailles, empreintes et métadonnées.

#### 30.12.7. État et prochaines étapes

**Établi et vérifié :**
- Schéma `wyze` créé dans `wyze_archive`.
- Cinq tables créées et vérifiées.
- Relations et index principaux créés.
- Index unique sur le hash du payload remplacé par un index non unique.
- Sonnette GW_BE1 enregistrée.
- Premier événement du 23 novembre 2026 enregistré.
- Ressource KVS v3 associée et vérifiée par jointure.

**Non encore réalisé :**
- Aucun collecteur Wyze n'est déployé.
- Aucune tentative de récupération n'a encore été enregistrée dans `retrieval_attempts`.
- Aucun fichier vidéo n'a été récupéré ni référencé dans `archive_files`.
- Aucune automatisation périodique n'est en place.
- La récupération d'une URL KVS Replay exploitable et l'obtention effective du média restent à démontrer.

**Prochaine priorité :** poursuivre la reconstruction du mécanisme KVS Replay v4 et établir précisément les paramètres, les conditions de repli, l'authentification et la transmission de l'URL au lecteur. Le développement du collecteur ne devra commencer qu'une fois cette chaîne suffisamment démontrée, avec un essai ciblé sur un événement existant.

## 30.13. Reprise de l'investigation KVS Replay v4 avec Claude Code et Gemma 4 — 15 et 16 décembre 2026

### 30.13.1. Objectif de la reprise

La reprise du travail avec Claude Code avait pour objectif de poursuivre l'analyse statique des DEX de Wyze afin de comprendre la transmission de `resource_version` jusqu'à la requête KVS Replay v4.

L'investigation devait notamment clarifier :

- l'origine de la valeur transmise au paramètre `resource_version` ;
- les modèles intermédiaires susceptibles de transporter cette valeur ;
- le raccord entre les modèles issus des réponses réseau et la construction de la requête Ktor ;
- le parcours de repli vers `WyzeEventNet` ;
- la transmission de l'URL obtenue jusqu'au lecteur vidéo.

L'objectif final reste inchangé : pouvoir récupérer sur SERVOR les vidéos historiques des événements de la sonnette `GW_BE1`, sans dépendre d'une consultation manuelle dans l'application Wyze et sans mettre en place une récupération continue susceptible de solliciter inutilement la batterie.

### 30.13.2. Environnement utilisé

L'investigation a été conduite sur le Mac mini, dans l'espace de travail :

`~/wyze-agent-workspace/nightly-kvs-investigation`

Environnement observé :

| Élément | Version ou valeur |
|---|---|
| Claude Code | `2.1.346` |
| Ollama | `0.35.1` |
| Modèle | `gemma4:12b` |
| Identifiant du modèle | `6114515d63c1` (préfixe du digest observé) |
| Taille du modèle | Environ 8 Go |
| Point d'accès Ollama | `http://127.0.0.1:11434` |
| Répertoire de mission | `nightly-kvs-investigation` |
| Répertoire des rapports | `nightly-kvs-investigation/reports` |

Le modèle `gemma3:12b` avait précédemment échoué avec une erreur indiquant qu'il ne prenait pas en charge les appels d'outils dans cette intégration Claude Code (voir §30.5).

Le passage à `gemma4:12b` a permis de démarrer Claude Code et de conduire une investigation utilisant les outils de lecture et de recherche sur les fichiers disponibles.

Cette observation ne constitue pas une garantie générale de fiabilité de toutes les opérations d'outillage ni de toutes les missions prolongées.

Les délais d'attente avaient été augmentés pour les opérations longues :

```bash
CLAUDE_STREAM_IDLE_TIMEOUT_MS=900000
API_TIMEOUT_MS=900000
```

Des erreurs API et des périodes d'attente prolongées ont néanmoins été observées pendant la mission. Claude Code a notamment affiché des phases prolongées de traitement (« Crystallizing… »).

### 30.13.3. Organisation de la mission et précautions

Les travaux ont été regroupés dans :

`~/wyze-agent-workspace/nightly-kvs-investigation`

Les rapports sont conservés dans le sous-répertoire `reports`.

Le protocole de travail vise à :

- conserver les fichiers DEX et les cross-references comme sources de référence ;
- éviter toute modification du corpus original ;
- limiter les écritures de l'agent au répertoire de mission ;
- documenter les en-têtes complets des méthodes et la provenance des registres ;
- distinguer les faits établis, les éléments vérifiés, les hypothèses et les points non déterminés ;
- ne pas considérer une simple proximité de lignes ou de classes comme une preuve de liaison entre deux parcours.

Le mode Plan de Claude Code ne constitue pas, à lui seul, une protection en lecture seule au niveau du système de fichiers. Les restrictions effectives d'accès doivent être vérifiées séparément.

Les éléments disponibles ne permettent pas de conclure ici à une vérification exhaustive des permissions effectives de tous les répertoires de la mission.

### 30.13.4. Piste A — Construction de la requête KVS Replay v4

L'analyse de `base-classes15.txt` a fait ressortir les éléments suivants :

- Ligne 680718 : instruction `const/4 v6, #int 3`.
- Ligne 687629 : présence de l'endpoint `https://kvs-service.wyzecam.com/app/v4/replay_url`.
- Présence d'un traitement de l'en-tête `Authorization`.
- Référence à `Lzaz;.c`, relevée dans le contexte de la récupération du token ou de la valeur d'autorisation.

La classe `EventGroupOnboardingRepositoryRemoteImplementation$offboard$1` a été mentionnée pendant l'analyse, mais son identification exacte et l'en-tête complet de la méthode contenant les instructions doivent encore être confirmés.

**Interprétation :**

La constante entière `3` apparaît dans le chemin Ktor étudié pour la construction de la requête Replay v4.

Le lien entre cette constante, le registre `v6` et le paramètre sérialisé `resource_version` a été évoqué pendant la session, mais la chaîne complète des transferts de registres et de la sérialisation n'est pas encore documentée avec les éléments DEX nécessaires à une vérification indépendante.

Il n'est donc pas encore établi que la constante `3` corresponde effectivement à la valeur envoyée sous le nom `resource_version`.

Il ne faut pas davantage généraliser cette valeur à toutes les voies de récupération vidéo de Wyze.

**État : valeur et endpoint repérés ; provenance complète et association au paramètre `resource_version` à démontrer.**

### 30.13.5. Piste B — Affectations de `ServiceSecurityCameraEvent.resource_version`

Dans `base-classes16.txt`, trois affectations du champ `ServiceSecurityCameraEvent.resource_version` ont été relevées :

| Ligne | Instruction rapportée |
|---|---|
| 122469 | `iput-object v3, v0, ...ServiceSecurityCameraEvent;.resource_version:Ljava/lang/String;` |
| 122485 | `iput-object v6, v12, ...ServiceSecurityCameraEvent;.resource_version:Ljava/lang/String;` |
| 122492 | `iput-object v1, v0, ...ServiceSecurityCameraEvent;.resource_version:Ljava/lang/String;` |

La présence de ces trois affectations est consignée dans le rapport de preuves.

En revanche, les éléments disponibles ne permettent pas encore de reconstituer :

- les en-têtes complets des méthodes englobantes ;
- la provenance exacte des registres `v3`, `v6` et `v1` ;
- les valeurs effectivement transportées ;
- le rôle de ces objets dans le parcours de récupération KVS ;
- un éventuel raccord avec la requête Ktor de la piste A.

**État : affectations repérées ; provenance des valeurs et raccord avec la piste A non démontrés.**

### 30.13.6. Piste C — `WssCpEventModel.resource_version`

Dans `base-classes19.txt`, les éléments suivants ont été relevés :

- Ligne 663964 : déclaration du champ `WssCpEventModel.resource_version`, de type `String`.
- Lignes 685367 à 685434 : méthode identifiée comme `parseObjectToEventModel`, chargée de convertir un `JSONObject` en `WssCpEventModel`.
- Ligne 685674 : affectation du champ au moyen de l'instruction :

```smali
iput-object v1, v0, Lcom/wyze/plugin/camplus/model/WssCpEventModel;.resource_version:Ljava/lang/String;
```

L'extraction de la propriété JSON `resource_version`, notamment au moyen d'un éventuel appel à `JSONObject.optString("resource_version")`, a été évoquée pendant l'analyse.

Toutefois, l'instruction exacte d'extraction et la provenance du registre `v1` n'ont pas été établies dans les éléments consignés.

Il n'est donc pas encore possible d'affirmer que l'affectation observée provient directement de cette propriété JSON.

Aucun raccord entre ce modèle, les affectations de la piste B et la requête Ktor de la piste A n'est démontré.

**État : champ, méthode de parsing et affectation repérés ; extraction JSON exacte et raccord avec les autres pistes non démontrés.**

### 30.13.7. Relations entre les pistes A, B et C

Les trois pistes concernent le champ ou la valeur `resource_version`, mais elles portent sur des éléments distincts :

| Piste | Élément étudié | Résultat disponible |
|---|---|---|
| A | Construction Ktor de Replay v4 | Constante `3`, endpoint et traitement d'autorisation repérés |
| B | `ServiceSecurityCameraEvent` | Trois affectations du champ `resource_version` repérées |
| C | `WssCpEventModel` | Champ, méthode de parsing et affectation repérés |

À ce stade, aucun élément ne démontre que :

- la valeur affectée dans le modèle B est celle qui alimente le modèle C ;
- la valeur issue du parsing C est celle transmise à la requête A ;
- les trois pistes appartiennent nécessairement à un même parcours d'événement ;
- la constante `3` observée dans A est la valeur récupérée dans B ou C.

Ces rapprochements restent des hypothèses de travail et ne doivent pas être présentés comme des faits établis.

### 30.13.8. Parcours de repli et lecture vidéo

Les rapports antérieurs documentent un raccord entre le parcours Replay v4 et `WyzeEventNet`, notamment au moyen des références relevées dans `base-classes14.txt`.

Ce résultat identifie un chemin de repli, mais ne détermine pas encore la condition exacte qui provoque son utilisation.

Restent notamment à établir :

- le statut HTTP, l'exception ou la condition métier qui déclenche le fallback ;
- le comportement lorsque Replay v4 ne fournit pas d'URL exploitable ;
- la relation entre le résultat de Replay v4 et les objets transmis au lecteur ;
- le point exact où l'URL obtenue est remise à Media3 ;
- la possibilité de réutiliser ce parcours pour une récupération historique indépendante de l'interface de l'application.

Le raccord final entre l'URL de replay et Media3 n'est donc pas démontré.

### 30.13.9. État des rapports et sauvegardes au 16 décembre 2026

Les rapports de la mission ont été relus et consolidés au cours des sessions des 15 et 16 décembre.

**`07-PREUVES.md`**

Le document contient sept preuves antérieures concernant notamment :

- l'intercepteur Signature2 et le cas où `appid` est nul ;
- le raccord ViewModel–Ktor ;
- la déduplication par `eventId` ;
- le cache de 400 ms ;
- le raccord Replay v4–`WyzeEventNet` ;
- les écritures de `WpkEventData.isKvs` ;
- les effets Compose du StoryViewer.

Un complément daté du 15 décembre y consigne les pistes A, B et C, leurs références et leurs limites.

Empreinte SHA-256 observée le 16 décembre :

`e330cafa9f03fa261f8a2d3b6ca87634809be523031c31e5e5d17332306226e5`

Une copie fidèle a été créée sous le nom :

`07-PREUVES-avant-correction-20261216.md`

Les deux fichiers ont été comparés par SHA-256 et leurs empreintes étaient identiques.

Une vérification ultérieure par `od` a confirmé que le début du fichier contient bien les caractères Markdown attendus (`#` et `|`). Les antislashs apparus dans certaines sorties copiées dans la conversation ne doivent donc pas être considérés comme une corruption générale du fichier.

**`JOURNAL.md`**

Une mise à jour a été effectuée le 16 décembre afin de consigner la consolidation des pistes A, B et C et l'état de la mission.

Empreinte SHA-256 observée :

`f96c2af50ac15736583a739a523605be84e726dfb9b15ca0c2843d323b0d45f1`

**`ETAT-REPRISE.md`**

Une mise à jour a été effectuée le 16 décembre. Elle reprend les résultats des pistes A, B et C, les limites de preuve et les travaux encore nécessaires.

Empreinte SHA-256 observée :

`b888b12e585f9d5d65ccee798d46b27742336f836f7d993f2872c1d789b72a8e`

Ce document conserve toutefois des rubriques antérieures dont le statut doit être harmonisé avec la mise à jour du 16 décembre. Il ne faut pas interpréter la présence simultanée de tâches dans « terminés » et « en cours » comme une preuve de leur achèvement complet.

**Sauvegardes antérieures :**

- Un instantané des rapports a été réalisé le 15 décembre dans `reports-snapshot-20261215-2125/`.
- Un instantané du fichier de session Claude Code a été réalisé le 15 décembre dans `session-snapshot-20261215/`.
- L'empreinte SHA-256 du fichier de session source et de sa copie était identique au moment de cette sauvegarde : `f1a3ce32519710e92937f1eb9da7b85238ea9e55d5672061b0cff100fb1275a3`.

Ces instantanés représentent l'état des fichiers à la date de leur copie. Ils ne garantissent pas que les fichiers source n'ont pas évolué ensuite.

### 30.13.10. État de la mission au 16 décembre et prochaines étapes

La mission Claude Code prolongée a rencontré des erreurs API et des délais d'attente importants. L'objectif `/goal` a finalement été mis en pause.

Les rapports ont été consolidés, mais la chaîne complète de récupération vidéo n'est pas démontrée.

Les prochaines étapes techniques sont, dans cet ordre :

1. **Terminer la piste A :** retrouver l'en-tête complet de la méthode contenant la constante `3`, puis suivre les registres jusqu'à la sérialisation de la requête KVS Replay v4.
2. **Terminer la piste B :** identifier les méthodes englobantes et reconstituer la provenance des registres affectés à `ServiceSecurityCameraEvent.resource_version`.
3. **Terminer la piste C :** retrouver l'instruction exacte qui extrait `resource_version` du `JSONObject` et suivre la valeur jusqu'à son affectation dans `WssCpEventModel`.
4. **Comparer les parcours :** ne relier B et C à A que si les instructions et les appels établissent effectivement cette relation.
5. **Examiner le fallback :** identifier sa condition exacte de déclenchement.
6. **Terminer le parcours vidéo :** suivre l'URL obtenue jusqu'au lecteur Media3 et déterminer si le téléchargement peut être effectué indépendamment de l'interface.

Les sources DEX doivent rester en lecture seule. Les nouveaux résultats devront être consignés dans des fichiers distincts avant toute modification des rapports de référence.

### 30.13.11. Conclusion

Au 16 décembre 2026, l'environnement Claude Code associé à Ollama et à Gemma 4 a permis de poursuivre l'investigation et de consigner plusieurs pistes supplémentaires concernant `resource_version`.

Les résultats les plus importants sont l'identification d'une constante `3` dans le parcours Ktor Replay v4, de trois affectations de `ServiceSecurityCameraEvent.resource_version` et d'une affectation de `WssCpEventModel.resource_version` dans une méthode de parsing.

Cependant, la provenance complète de ces valeurs et leur convergence vers la requête Replay v4 ne sont pas démontrées.

Le parcours de repli est identifié, mais sa condition de déclenchement reste inconnue. La transmission finale de l'URL à Media3 reste également à établir.

**Aucune récupération effective d'une vidéo historique de `GW_BE1` sur SERVOR n'est démontrée par ces travaux.**

La priorité demeure la démonstration de la chaîne de données et de la requête permettant de récupérer un clip historique, avant toute automatisation de l'archivage.
