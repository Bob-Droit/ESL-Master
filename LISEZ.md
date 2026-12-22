# ESL Monitor Lite NFC 4.2.0 — pilotage ESL et NFC sur Android

**[Firmware V10 et mode d’emploi](../../COMPILÉ/EXPERIMENTAL/V10_MULTI_NFC/LISEZMOI.md)**. Le scanner sait accéder au fichier Type 4 par ISO-DEP lorsque le téléphone ne fournit pas l’interface Android NDEF. Les actions **Activer le BLE** et **Désactiver le BLE** ciblent uniquement l’UID scanné et exigent une nouvelle présentation.

Cette édition regroupe **Connexion · Relevés · Affichage · Éditeur · Images · LED · Scanner NFC** en Java et composants
Android, **sans Qt, sans bibliothèque JNI et sans upload de firmware**. Android
**5.0 minimum** (API 21), cible et compilation API 34. Cette base couvre Android 5 à 7,
Android 8 et les versions récentes. Une APK indépendante
du processeur convient aux appareils ARM et x86.

L’édition **ESL Monitor Lite NFC** (`fr.esl.monitor.lite.nfc.v4`) est la version 4.2.0. Son identifiant
distinct permet de l’installer à côté de la 3.5.0, dont la signature de publication n’est plus disponible.

## Scanner la Stellar

1. Activez le NFC du téléphone, ouvrez **Scanner NFC**, puis approchez la Stellar du dos du téléphone.
   L’écran affiche son **UID**, le type (par exemple **Type 4**) et le texte ou l’URL NDEF lue.
2. Choisissez **Copier l’UID** ou **Exporter scan-nfc.json**. Sur le PC, ouvrez **Connexions → NFC du téléphone…**
   pour retrouver ou associer la fiche.
3. Pour l’envoi direct, branchez le câble USB, activez le **débogage USB** sur Android et acceptez ce PC.
   Dans Monitor Windows, cliquez sur **Activer le lien USB**, puis sur Android cochez **Envoyer les prochains scans au PC par USB**.
   **Envoyer le dernier scan au PC** permet de renvoyer un scan déjà lu.

Le téléphone est le lecteur NFC ; il communique avec Windows via le câble. La lecture fonctionne avec
la Stellar sous firmware Hanshow d’origine.

## Faire un relevé NFC de la Stellar

Dans **Scanner NFC → Diagnostic NFC…**, sélectionnez **Hanshow d’origine**, puis **Démarrer le relevé**.
Gardez la Stellar contre le téléphone jusqu’au résultat, puis utilisez **Exporter le relevé (.txt)**.
Le fichier consigne l’UID, les technologies NFC, ATQA/SAK, les octets historiques ISO-DEP, le CC,
la taille `NLEN`, le NDEF annoncé et la trace des seules lectures standard. Un échec reste exportable.
**Détection radio seule** relève les métadonnées sans essayer de lire le NDEF, pour comparer avec le custom.
Android n’expose pas l’ATS complet, les registres ni le bus interne de l’étiquette.

## Écrire dans la puce NFC

1. Scannez l’étiquette. Si Android lit son message NDEF et l’annonce inscriptible, appuyez sur
   **Écrire un texte ou un lien…**. Choisissez **Texte** ou **Lien web**, entrez le message et appuyez sur
   **Préparer l’écriture**. Le nouveau message remplace le contenu NDEF précédent.
2. Éloignez puis rapprochez la même étiquette. L’application contrôle l’UID, le contenu lu et la place
   disponible avant d’écrire directement via Android.
3. Retirez l’étiquette, appuyez sur **Vérifier après retrait**, puis rapprochez-la. **Écriture vérifiée**
   indique que le téléphone a relu le message attendu. Sur une Stellar Hanshow, une capacité d’écriture
   annoncée ne garantit pas que le firmware conserve le message ; ce point reste à valider sur l’étiquette.

## Utilisation

- **Navigation** : barre latérale permanente, icônes dessinées et panneau actif surligné. Rail compact sur téléphone, libellés complets sur grand écran ; le menu du haut ouvre les mêmes libellés sur téléphone. Aucune barre de navigation inférieure ni bouton de retour à l’accueil ajouté par l’application.
- **Vue d’ensemble** : température, heure de lecture, min/max et pile de la session. Aucun bouton, raccourci ou panneau repliable. Lecture à la connexion ou via **Connexions → Relire les informations**, sans interrogation périodique. Les données de la liaison disparaissent à la déconnexion.
- **Étiquette** : identité et géométrie, choix du modèle ou autodétection, nom Bluetooth et sauvegarde. **Affichage** : scène, rafraîchissement, mode rapide et cadence horloge. **Journal / Diagnostic** : événements et export du rapport ; cet export n’est plus proposé ailleurs.
- **Affichage** : sur un classique reconnu, la Lite écrit la scène puis relit son identifiant. Sur `UNIV-all-v3`, elle vérifie la confirmation de scène et le sous-mode température. Les choix Image et Diaporama dépendent du nombre d’images mémorisées.
- **Connexion** : autoriser le Bluetooth, rechercher, toucher une étiquette. **Reconnecter** reprend la dernière adresse effectivement connectée. Sous Android 8–11, autoriser aussi la localisation et activer le
  service Localisation du téléphone. Sous Android 12+, autoriser Appareils à
  proximité ; la refonte native ne demande plus la localisation.
- **Éditeur** : crayon, gomme, texte, ligne, rectangle, cercle et remplissage. Le curseur de taille du pinceau est accessible directement dans les outils.
  Import d'image déplaçable et redimensionnable, annuler/rétablir, export PNG.
  `Format` choisit l'écran ; le curseur règle l’épaisseur. `Mes images` conserve le dessin dans
  la bibliothèque locale ; `Afficher` l'envoie à l'étiquette compatible.
- **Images** : import multiple, sélection, rotation, cadrage et tramage.
  `Afficher` envoie la première image sélectionnée en mémoire vive.
  `Enregistrer sur l'étiquette` remplace ses images après confirmation et utilise
  le diaporama si plusieurs images sont sélectionnées. Les limites de stockage
  du modèle restent appliquées.
- **LED** : curseurs Rouge/Vert/Bleu et luminosité, couleurs préréglées avec aperçu, durées et modes du protocole E4 v1 : éteinte, fixe,
  clignotante, arc-en-ciel, arc-en-ciel clignotant, automatique. `Relire` attend la
  réponse réelle ; `Appliquer` attend la confirmation des réglages.

Chaque outil possède son panneau accessible depuis la barre latérale, y compris le scanner NFC. L’accueil reste uniquement consacré aux mesures. Les réglages longs défilent ; le retour système Android reste disponible.

Le dessin est sauvegardé localement quand l'application passe en arrière-plan ;
la bibliothèque est également conservée après fermeture. L'historique de dessin
est en mémoire, limité à 24 étapes / 8 Mio. Exporter un PNG reste recommandé pour
une sauvegarde indépendante. Garder l'application ouverte pendant les transferts.
Graphique et horloge fixe n'acceptent pas les envois d'images. Le flash UART et l'installation OTA sont absents.

## Correctifs hérités de la 3.0.0

- Initialisation de la temporisation GATT : compilation Java débloquée.
- Fond clair dessiné explicitement sur Android 8, indépendamment du décor système.
- Noms des modes LED alignés sur les valeurs du firmware.
- Champs et mode LED conservés à la rotation ; lecture actualisée à la réponse,
  sans délai arbitraire ni remplacement du brouillon au changement d'onglet.
- Envois d'images bloqués sur les firmwares à affichage dédié ; mémoire d'images
  non confirmée protégée contre l'effacement.
- Annulation et options de dessin verrouillées pendant la préparation/transfert.
- Tests tactiles synchronisés avec le rendu et la fermeture réelle des menus.

## Compilation et validation

Les tests d’instrumentation couvrent les protocoles et transferts simulés, les menus tactiles, les images, la rotation, la LED et les états du tableau de bord. Le contrôle `compact` mesure la visibilité des actions sur un écran de 320 × 568 dp. Ces tests ne remplacent pas un essai BLE sur téléphone et étiquette réels.

Outils locaux : JDK 17 dans `E:/Qt/Tools/jdk-17-android8`, SDK Android dans
`E:/Qt/Android/Sdk`. `COMPILER.cmd` utilise actuellement le wrapper Gradle 8.3
déjà présent dans `../TemperatureESL/build/android-lite-android8/android-build`.

1. `COMPILER.cmd -PeslNfcSepare` : APK release, debug et instrumentation pour le package NFC distinct.
2. `python tests/run_android.py snapshot` : empreintes des anciennes APK, une
   seule fois (le script refuse d'écraser cet inventaire).
3. Utiliser uniquement l'émulateur dédié `esl_native_api26`, port **5580**.
   `PREPARER_EMULATEUR.cmd` et `CREER_EMULATEUR.cmd` préparent son image Android 8.
4. `python tests/run_android.py test --separe` : tests Android, dessins, protocoles,
   transferts simulés, menus, images et rotation.
5. `python tests/run_android.py compact --separe`, puis `python tests/run_android.py stress --separe` : vérification portrait/paysage puis 2 500 événements aléatoires.
6. `python publish_native.py --separe` : vérifie l'APK testée, sa signature, son manifeste,
   l'absence de Qt/JNI et les anciennes empreintes avant publication.

Les scripts de test refusent tout autre émulateur et ne ciblent jamais un
téléphone attaché. Les animations de l'émulateur sont temporairement désactivées
pour les tests de menus, puis leurs valeurs sont restaurées.
Le clavier système LatinIME de l'image API 26 a planté sur son écran de symboles
pendant un essai aléatoire. Le script conserve ces traces et peut continuer après
ce défaut extérieur à l'application ; tout plantage d'ESL Lite, tout autre plantage
ou blocage ANR fait toujours échouer la validation. La validation JSON distingue
les plantages du clavier et de l'application, ainsi que les injections refusées.

Validation 4.2.0 : compilation release, debug et instrumentation réussie avec `COMPILER.cmd -PeslNfcSepare --no-daemon --max-workers=2`. Aucun test sur téléphone ni test d’instrumentation exécuté. L’AVD dédié a pu être créé malgré l’avertissement `devices.xml`, mais son lancement a échoué faute d’espace pour la partition de données. Sa taille a été réduite à 1 Gio ; le redémarrage reste à vérifier. Les anciennes preuves ne valident pas cette interface.
Résultats techniques prévus : `build/validation/4.2.0`. Le minimum Android 5 (API 21) couvre les
appareils antérieurs à Android 8 tout en conservant les interfaces BLE et NFC natives.
La compilation emploie AGP 7.4.1 ; son avertissement sur le
SDK 34 ne bloque pas la construction, mais une migration Gradle/AGP reste possible
ultérieurement.
