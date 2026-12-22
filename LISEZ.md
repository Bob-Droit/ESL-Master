# ESL Monitor Lite NFC — guide

Ce guide racine concerne la version **4.4.1** (Android 5.0 minimum), paquet
`fr.esl.monitor.lite.nfc.v4`.

Pour les instructions détaillées d’installation, de connexion BLE, d’écriture
NFC par BLE et de compatibilité, consulter
[`SOURCES/ESLMonitorNative/LISEZMOI.md`](SOURCES/ESLMonitorNative/LISEZMOI.md).

Le sélecteur de scènes suit la liste Monitor Desktop : Image, Horloge, Tableau de bord et Diaporama, plus Graphique / Thermomètre si le firmware confirme ces modes. L’éligibilité des scènes classiques se base sur la réponse `E1 AA` ; elle ne dépend plus de la géométrie `E2 AB`, qui n’est pas renvoyée par certains firmwares compatibles. Image et Diaporama restent sélectionnables même si le stockage d’images est vide ; il faut importer des images pour obtenir un affichage de contenu.

Dans LED, les curseurs colorés Rouge, Vert et Bleu ainsi que la luminosité ont chacun une petite valeur numérique modifiable à droite, comme dans Monitor Desktop. Après l’envoi d’une image et la demande de rafraîchissement, l’application surveille la liaison pendant 20 s et reconnecte automatiquement l’étiquette connue si elle s’interrompt (quatre essais maximum). Quand un firmware Cockpit connecté confirme l’état veille, un bandeau rouge compact reste visible quel que soit le panneau ouvert ; le BLE reste actif pour le réveil.

L’écriture NFC par BLE prend en charge un texte, une URL HTTP(S) (Type 4) ou le
nom Bluetooth actuel de l’étiquette. Elle ne modifie pas l’adresse MAC BLE.
La mise en veille maître est disponible uniquement avec un firmware ESL
compatible Cockpit ; le BLE reste actif pour permettre le réveil.
