# ESL Monitor Lite NFC — guide

Ce guide racine concerne la version **4.5.0** (Android 5.0 minimum), paquet
`fr.esl.monitor.lite.nfc.v4`.

Pour les instructions détaillées d’installation, de connexion BLE, d’écriture
NFC par BLE et de compatibilité, consulter
[`SOURCES/ESLMonitorNative/LISEZMOI.md`](SOURCES/ESLMonitorNative/LISEZMOI.md).
L’archive des sources natives et des tests correspondant à l’APK est
[`COMPILÉ/APK/ESL_Monitor_Lite_NFC_4.5.0_source.zip`](COMPILÉ/APK/ESL_Monitor_Lite_NFC_4.5.0_source.zip).

Le sélecteur de scènes suit la liste Monitor Desktop : Image, Horloge, Tableau de bord et Diaporama, plus Graphique / Thermomètre quand une réponse `EC v8` valide confirme la variante 3 et qu’une dalle compatible est connue. Les scènes classiques reposent sur une réponse `E1 AA` valide, sans exiger une géométrie `E2 AB` parfois absente.

Le panneau latéral **Graphique / Thermomètre** règle la fenêtre du graphique (15 min à 24 h), sa cadence de rafraîchissement de dalle (30 s à 10 min) et l’intervalle des mesures (5 s à 24 h). L’application lit les capacités `EC`, écrit par `EC 01` et n’affiche la réussite qu’après confirmation de l’étiquette. Ces réglages sont indisponibles sur les firmwares qui n’annoncent pas la capacité compatible.

Dans LED, les curseurs colorés Rouge, Vert et Bleu ainsi que la luminosité ont chacun une petite valeur numérique modifiable à droite, comme dans Monitor Desktop. Après l’envoi d’une image et la demande de rafraîchissement, l’application surveille la liaison pendant 20 s et reconnecte automatiquement l’étiquette connue si elle s’interrompt (quatre essais maximum). Quand un firmware Cockpit connecté confirme l’état veille, un bandeau rouge compact reste visible quel que soit le panneau ouvert ; le BLE reste actif pour le réveil.

L’écriture NFC par BLE prend en charge un texte, une URL HTTP(S) (Type 4) ou le
nom Bluetooth actuel de l’étiquette. Elle ne modifie pas l’adresse MAC BLE.
La mise en veille maître est disponible uniquement avec un firmware ESL
compatible Cockpit ; le BLE reste actif pour permettre le réveil.
