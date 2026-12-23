# ESL Monitor Lite NFC — guide

Ce guide racine concerne la version **4.6.1** (Android 5.0 minimum), paquet
`fr.esl.monitor.lite.nfc.v4`.

Pour les instructions détaillées d’installation, de connexion BLE, d’écriture
NFC par BLE et de compatibilité, consulter
[`SOURCES/ESLMonitorNative/LISEZMOI.md`](SOURCES/ESLMonitorNative/LISEZMOI.md).
L’archive des sources natives et des tests correspondant à l’APK est
[`COMPILÉ/APK/ESL_Monitor_Lite_NFC_4.6.1_source.zip`](COMPILÉ/APK/ESL_Monitor_Lite_NFC_4.6.1_source.zip).

Le panneau **Détection / Ping** (icône radar dans la barre latérale) aide à retrouver physiquement une étiquette par signal BLE RSSI : radar moderne animé avec valeur en **dBm**, estimation de distance calibrée sur `−15 dBm` au contact, **pic signal**, et bip sonore évolutif dont la fréquence (`440` à `1760 Hz`) et la cadence (`45` à `320 BPM`) augmentent à mesure qu’on s’approche. Il fonctionne en mode connecté (~5 mesures/s) ou hors connexion en écoutant les annonces BLE.

L’application met automatiquement l’étiquette à l’heure du téléphone (commande `DD` avec UTC, fuseau horaire et prochains changements d’heure, comme ESL Monitor Desktop) dès la connexion, et propose un bouton **Synchroniser l’heure** dans **Étiquette**, **Affichage** et **Graphique / Thermomètre** pour mettre à l’heure le tableau de bord, l’horloge et l’axe du graphique.

Le sélecteur de scènes suit la liste Monitor Desktop : Image, Horloge, Tableau de bord et Diaporama, plus Graphique / Thermomètre quand une réponse `EC v8` valide confirme la variante 3 et qu’une dalle compatible est connue. Les scènes classiques reposent sur une réponse `E1 AA` valide, sans exiger une géométrie `E2 AB` parfois absente.

Le panneau latéral **Graphique / Thermomètre**, identifié par une icône de courbe, explique l’effet de chaque réglage : fenêtre du graphique (15 min à 24 h), cadence de rafraîchissement de dalle (30 s à 24 h : 30 s, 1, 2, 5, 10, 15, 30 min, 1, 2, 6, 12, 24 h ; les firmwares UNIV V4–V8 actuels plafonnent le graphique à 10 min et renvoient un refus explicite au-delà) et intervalle des mesures (5 s à 24 h). L’application lit les capacités `EC`, écrit par `EC 01` et n’affiche la réussite qu’après confirmation de l’étiquette. Ces réglages sont indisponibles sur les firmwares qui n’annoncent pas la capacité compatible.

Dans LED, les curseurs colorés Rouge, Vert et Bleu ainsi que la luminosité ont une piste dégradée et un pouce assorti, avec valeur numérique modifiable à droite. La pile du tableau de bord est relue à la demande après les autres commandes BLE et son heure de lecture est affichée; aucune valeur périmée n’est conservée si l’étiquette ne la fournit pas. Après un refus « Bloc d’écran refusé », le transfert s’arrête sans rejouer de bloc et la Lite tente de reconnecter l’étiquette connue (quatre essais maximum sur 20 s). Après l’envoi réussi d’une image, la même surveillance de liaison s’applique. Quand un firmware Cockpit connecté confirme l’état veille, un bandeau rouge compact reste visible quel que soit le panneau ouvert ; le BLE reste actif pour le réveil.

L’écriture NFC par BLE prend en charge un texte, une URL HTTP(S) (Type 4) ou le
nom Bluetooth actuel de l’étiquette. Elle ne modifie pas l’adresse MAC BLE.
La mise en veille maître est disponible uniquement avec un firmware ESL
compatible Cockpit ; le BLE reste actif pour permettre le réveil.
