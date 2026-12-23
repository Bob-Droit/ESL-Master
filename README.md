# Guide de référence complet — Conception et développement d'un firmware ESL fiable (TLSR8258 / BLE / E-Paper / NFC)

> **Règle de maintenance (document de référence)**
> Ce `README.md` est la **source de référence technique unique** pour reconstruire et maintenir un firmware ESL sur cette base. Tout agent ou développeur doit **le relire en entier avant toute tâche** et **le mettre à jour dès qu'une correction ou évolution est apportée au code**.

---

## Périmètre, sources autorisées et divergences signalées

Ce document s'appuie **exclusivement** sur les trois sources suivantes. Toute information absente de ces trois sources est explicitement marquée **`NON DOCUMENTÉ`**.

1. **Firmware UNIV V4 (affichage et backend principal)** :
   - Code source : `SOURCES/FirmwareUniverselTemperature/Firmware/src/`
   - Métadonnées de livraison V4 : `ARCHIVES/UTILE_METADONNEES/UNIVERSEL/V4/BUILD.json` et `ARCHIVES/UTILE_METADONNEES/UNIVERSEL/V4/LISEZMOI.md`
2. **Firmware NFC V8 (partie NFC uniquement)** :
   - Code source : `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/` (configuration `STELLAR_NFC_TYPE4=1`, hors extensions `STELLAR_213RN_V9`, `ESL_NFC_V10` et `ESL_COCKPIT`)
3. **ESL Monitor (communication BLE avec les étiquettes)** :
   - Code source : `SOURCES/TemperatureESL/`

### Contradictions et divergences relevées entre les sources

Conformément aux exigences de rigueur, les divergences suivantes entre les trois sources sont **signalées explicitement** au lieu d'être masquées :

| Sujet | Divergence constatée | Fichiers sources |
|---|---|---|
| **Version exacte de la source UNIV** | Le binaire `UNIVERSEL_v4.bin` (`UNIV-all-v4`, 115 420 octets) n'a pas de copie de sources figée séparée dans l'espace de travail. L'arborescence active `SOURCES/FirmwareUniverselTemperature` a évolué en place vers `UNIV-all-v8` (`FIRMWARE_VERSION ?= UNIV-all-v8`), en conservant le backend d'affichage/température V4 (`EC v8`, `ED v4`, `SET2`) tout en ajoutant `UNIVERSAL_NFC_V8` et la fenêtre d'ouverture BLE de 4 s (`BLE_OPENING_US`). | `ARCHIVES/UTILE_METADONNEES/UNIVERSEL/V4/BUILD.json` vs `SOURCES/FirmwareUniverselTemperature/Firmware/src/project.mk` (`L9, L165`) |
| **Veille en connexion BLE (`DEEPSLEEP_RETENTION_CONN`)** | Dans **UNIV** (`ble_init` / `main_loop`), le masque de veille en connexion est `SUSPEND_CONN` (veille légère uniquement, jamais `DEEPSLEEP_RETENTION_CONN`, afin de préserver les abonnements GATT et le plan rouge hors RAM de rétention). Dans **NFC V8** (`STELLAR_NFC_TYPE4` sans `V9`), `main_loop` active `DEEPSLEEP_RETENTION_CONN` lorsque la radio NFC n'est pas en écoute (`!nfc_listening`), mais redescend à `SUSPEND_ADV \| SUSPEND_CONN` dès que `nfc_listening` est vrai. | `SOURCES/FirmwareUniverselTemperature/Firmware/src/ble/ble.c` (`L193`) & `main.c` (`L105, L157`) vs `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/main.c` (`L237, L259`) |
| **Démarrage du NFC** | Dans **NFC V8**, `nfc_type4_radio_poll()` sonde le bus I²C immédiatement dès la première itération de `main_loop()` (aucune fenêtre de garde GATT). Dans **UNIV (arbre actuel V8)**, la sonde attend la fin de la fenêtre `BLE_OPENING_US` (4 s après connexion) et est déclenchée à la demande. | `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/main.c` (`L149`) vs `SOURCES/FirmwareUniverselTemperature/Firmware/src/main.c` (`L111-L113`) |
| **Réveil sur `NFC_IRQ` (`PC4`)** | **NFC V8** arme le réveil pad uniquement si `nfc_listening && gpio_read(NFC_IRQ)` (pour éviter une boucle de réveil si `PC4` reste bloqué bas). **UNIV (arbre actuel V8)** utilise une machine d'états `nfc_type4_radio_irq_state()` (`NFC_IRQ_OFF` / `NFC_IRQ_PENDING`). | `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/main.c` (`L256`) vs `SOURCES/FirmwareUniverselTemperature/Firmware/src/main.c` (`L162-L165`) |
| **Intervalle d'advertising BLE** | **UNIV** définit `ADVERTISING_INTERVAL 1600` (1 000 ms en unités de 0,625 ms, avec max `1650`), sauf pour les variantes `STELLAR_THERMO_BUILD`/`STELLAR_TEMPERATURE_BUILD` (`3150`). | `SOURCES/FirmwareUniverselTemperature/Firmware/src/app_config.h` (`L9-L13`) |
| **Mode d'écriture GATT OTA (`WRITE_WITHOUT_RSP`)** | Le firmware déclare `CHAR_PROP_WRITE_WITHOUT_RSP` sur la caractéristique OTA `0x331F` pour signaler la compatibilité avec la commande `08`, **mais** `ESL Monitor` écrit **toujours** avec `WriteWithResponse` (le streaming sans réponse sature la pile du TLSR8258). | `SOURCES/FirmwareUniverselTemperature/Firmware/src/ble/gatt.c` (`L146-L152`) & `SOURCES/TemperatureESL/bleclient.cpp` (`L810-L811`) |
| **Protocole `E2 AB` et `EC` côté Monitor vs UNIV** | **ESL Monitor** supporte plusieurs générations de firmwares (`EC v1..v8`, `ED v1..v4`, `EE v1..v2`, `EB` adaptatif, `F1` cockpit, relais). **UNIV** n'implémente que `EC v8` (variante 3), `ED v4` (265 emplacements RAM), `EF v1`, `E0`–`EA` et `EE`. | `SOURCES/TemperatureESL/eslprotocol.h` (`L83-L109`) vs `SOURCES/FirmwareUniverselTemperature/Firmware/src/application/universal_temperature.c` (`L111-L185`) |

---

## Table des matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Glossaire pour débutant](#2-glossaire-pour-débutant)
3. [Matériel et environnement](#3-matériel-et-environnement)
4. [Architecture logicielle](#4-architecture-logicielle)
5. [Affichage et backend principal (source UNIV V4)](#5-affichage-et-backend-principal-source-univ-v4)
6. [NFC (source NFC V8)](#6-nfc-source-nfc-v8)
7. [BLE avec les étiquettes (source ESL Monitor)](#7-ble-avec-les-étiquettes-source-esl-monitor)
8. [Constantes, formats de trames, tables d'adresses et d'UUID](#8-constantes-formats-de-trames-tables-dadresses-et-duuid)
9. [Pas-à-pas de reconstruction](#9-pas-à-pas-de-reconstruction)
10. [Pièges connus, gestion d'erreurs et fiabilité](#10-pièges-connus-gestion-derreurs-et-fiabilité)
11. [Annexe : extraits de code de référence et renvois aux sources](#11-annexe--extraits-de-code-de-référence-et-renvois-aux-sources)

---

## 1. Vue d'ensemble

### 1.1 Qu'est-ce qu'une ESL ?

Une **ESL** (*Electronic Shelf Label*, étiquette électronique de gondole) est un petit boîtier autonome sur pile lithium (type CR2032/CR2450, 3 V nominal) composé de :
- un microcontrôleur radio **Telink TLSR8258** (`CHIP_TYPE_8258`, cœur 32 bits TC32, 512 Kio de mémoire flash, 64 Kio de SRAM dont 32 Kio en rétention profonde),
- un écran **e-paper (EPD)** bistable (qui conserve son image sans alimentation électrique),
- une **LED RVB** de signalisation,
- un capteur de tension pile (ADC interne) et un capteur de température intégré au contrôleur d'écran,
- optionnellement une **puce NFC** (Fudan FM11NT082C ou FM11NC08) reliée au microcontrôleur en I²C + `CS` + `IRQ`, permettant à un téléphone de lire un message NDEF (nom Bluetooth, texte UTF-8 ou URL web) par radio 13,56 MHz.

*(Sources : `SOURCES/FirmwareUniverselTemperature/Firmware/makefile` L3, `src/domain/battery.h` L4, `src/infrastructure/board.h`, `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/nfc_type4_radio.c` L21-L32).*

### 1.2 À quoi sert le firmware ?

Le firmware remplace le micrologiciel propriétaire Hanshow afin de transformer l'étiquette en afficheur programmable, autonome et pilotable en Bluetooth Low Energy (BLE) depuis **ESL Monitor** :
- **Gérer l'énergie** : dormir la quasi-totalité du temps (veille profonde avec rétention des 32 Kio bas de SRAM, ou veille légère en connexion/rafraîchissement) et bloquer tout rafraîchissement ou écriture flash si la pile est trop faible (`application/power.c`, `main.c`).
- **Piloter plusieurs familles de dalles** avec un unique binaire universel (Stellar 213F-N, Stellar 213R-N, Stellar 154R-NP carrée, Polaris 230SQ-N) sans sonder aveuglément des broches inconnues (`domain/panel.c`, `infrastructure/board.c`, `application/auto_model.c`).
- **Afficher 5 scènes** : Image fixe (`0`), Horloge (`1`), Tableau de bord (`2`), Diaporama (`3`) et Température (`4` : Graphique ou Thermomètre) (`application/screen.h`, `application/universal_temperature.c`).
- **Mesurer et historiser la température** en RAM (121 points détaillés + 72 tranches min/max de 5 min = 265 enregistrements exportables via `ED v4`) (`domain/temperature_graph.h`, `application/universal_temperature.c`).
- **Exposer un tag NFC Forum Type 4** (ISO-DEP / NDEF) dont le contenu est persistant en flash (`0x7A000`/`0x7B000`) et configurable par BLE (`EE v2`) (`SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/domain/nfc_type4.c`, `ble/nfc_service.c`).
- **Recevoir des mises à jour OTA double banque** sécurisées (écriture dans la banque libre, bascule atomique du drapeau de démarrage `0x4B`) (`ble/ota_service.c`, `domain/firmware_image.h`).

### 1.3 Schéma d'architecture globale

```text
+-------------------------------------------------------------------------+
|                       ESL MONITOR (PC Windows / Qt)                     |
|  BleClient -> BleTransport (1 req. en vol : ACK ATT + Notification)     |
|  TransferController (OTA / Images) | GraphHistoryClient | NfcClient     |
+------------------------------------+------------------------------------+
                                     | BLE (GATT WriteWithResponse + Notify)
                                     v
+-------------------------------------------------------------------------+
|                  FIRMWARE ESL (TLSR8258 — Boucle coopérative)           |
|                                                                         |
|  +---------------------------+      +-------------------------------+   |
|  |         ble/              |      |         main.c                |   |
|  |  ble.c (GAP, Adv, PM)     |      |  init_normal() / deep wake    |   |
|  |  gatt.c (Table ATT)       |      |  main_loop() + Watchdog 8 s   |   |
|  |  rxtx_commands.c (0x1F1F) |      +---------------+---------------+   |
|  |  epd_service.c   (128b)   |                      |                   |
|  |  ota_service.c   (0x331F) |                      v                   |
|  |  nfc_service.c   (0xEE)   |      +-------------------------------+   |
|  +-------------+-------------+      |         application/          |   |
|                +------------------->|  screen.c | display.c         |   |
|                                     |  universal_temperature.c      |   |
|                                     |  device_settings.c | power.c  |   |
|                                     |  auto_model.c | image_upload.c|   |
|                                     |  nfc_type4_tag.c (NFC V8)     |   |
|                                     +-------+---------------+-------+   |
|                                             |               |           |
|                      +----------------------+               |           |
|                      v                                      v           |
|  +-----------------------------------+   +--------------------------+   |
|  |             domain/               |   |     infrastructure/      |   |
|  |  (C pur, testable sur PC hôte)    |   |  board.c | wall_clock.c  |   |
|  |  epd_canvas | epd_scenes | panel  |   |  battery.c | led.c | i2c |   |
|  |  refresh_policy | settings_log    |   |  epd/ (SPI bit-bang +    |   |
|  |  temperature_graph | battery      |   |    UC8151C/SSD16xx/JD)   |   |
|  |  nfc_type4 | nfc_text | crc32     |   |  storage/ (Flash NOR)    |   |
|  +-----------------------------------+   |  nfc_type4_radio.c (V8)  |   |
|                                          +--------------------------+   |
+-------------------------------------------------------------------------+
         | SPI bit-bang (EPD)        | I2C + CS + IRQ (NFC)
         v                           v
   [Dalle E-Paper]          [Puce FM11NT082C / FM11NC08] <~~~> [Téléphone NFC]
```

*(Sources : `SOURCES/FirmwareUniverselTemperature/Firmware/src/project.mk` L10-L14, `src/main.c`, `SOURCES/TemperatureESL/bleclient.h`, `bletransport.h`).*

---

## 2. Glossaire pour débutant

| Terme | Définition simple dans le contexte ESL |
|---|---|
| **BLE (Bluetooth Low Energy)** | Protocole radio basse consommation à 2,4 GHz. L'étiquette est le **périphérique** (*slave/server*) ; ESL Monitor est le **central** (*master/client*). |
| **Advertising (Annonce)** | Paquet radio diffusé périodiquement par l'étiquette non connectée (toutes les ~1 s, `ADVERTISING_INTERVAL = 1600` × 0,625 ms) contenant sa MAC, ses données capteur (`0x181A`) et ses UUID de services (`ble/ble.c` L49-L63). |
| **Scan Response** | Paquet complémentaire renvoyé par l'étiquette lorsqu'un scanner actif l'interroge ; il transporte le nom Bluetooth complet (AD type `0x09`, max 17 octets UTF-8) (`ble/ble.c` L139-L142). |
| **GATT / ATT** | Modèle de données BLE structuré en **Services** (regroupements logiques identifiés par un UUID) contenant des **Caractéristiques** (canaux de lecture/écriture/notification) et des **Descripteurs** (ex. CCCD `0x2902` pour activer les notifications). |
| **UUID** | Identifiant unique d'un service ou d'une caractéristique (16 bits comme `0x1F10`, ou 128 bits comme `13187B10-EBA9-A3BA-044E-83D3217D9A38`). |
| **WriteWithResponse (ACK ATT)** | Écriture BLE où le périphérique renvoie un acquittement de couche ATT confirmant la réception du paquet. **ESL Monitor exige l'ACK ATT ET la notification de réponse** avant d'enchaîner (`bletransport.cpp` L94-L119). |
| **Notification** | Message asynchrone envoyé par l'étiquette vers le client sur une caractéristique où le descripteur CCCD vaut `01 00` (`bls_att_pushNotifyData`). |
| **MTU** | Taille maximale d'un paquet ATT. La charge utile utile vaut `MTU - 3` octets (minimum 20 octets pour un MTU par défaut de 23 ; le firmware accepte jusqu'à `blc_att_setRxMtuSize(250)`, Monitor plafonne à `[20, 244]` octets) (`ble/ble.c` L197, `bleclient.cpp` L541). |
| **EPD (Electronic Paper Display)** | Écran à encre électronique. Piloté par un contrôleur dédié (UC8151C, SSD16xx, JD79661) via SPI. Un rafraîchissement complet dure ~15–20 s, un partiel ~2–3 s (`display.h` L66-L67). |
| **Plan Noir / Plan Rouge** | Deux tampons binaires en RAM (`black_plane` et `red_plane`, max 5 000 octets chacun). Dans le plan noir : `1 = blanc`, `0 = noir`. Dans le plan rouge : `1 = rouge`. Sur 4 couleurs (BWRY/Polaris) : `noir=1` et `rouge=1` donne du jaune (`epd_canvas.h` L10-L11). |
| **BUSY (signal dalle)** | Broche GPIO (`PA1`) indiquant si la dalle rafraîchit. **Polarité variable** : actif à l'état **bas** (`BUSY_N`) sur UC8151C/JD79661, actif à l'état **haut** sur SSD16xx (`epd_panel.c` L22, L123-L124). |
| **Deep Retention (Veille profonde avec rétention)** | Mode sommeil du TLSR8258 qui coupe presque tout le silicium mais conserve alimentés les **32 Kio bas de SRAM** (`DEEPSLEEP_MODE_RET_SRAM_LOW32K`). Seules les variables marquées `RAM` (`_attribute_data_retention_`) survivent ; au réveil, `main()` recommence depuis le début avec `pm_is_MCU_deepRetentionWakeup() == 1` (`main.c` L177, `sections.h` L11). |
| **Light Suspend (Veille légère)** | Mode `SUSPEND_ADV` / `SUSPEND_CONN` : le CPU dort entre les événements BLE, mais **toute la SRAM (64 Kio)** et les registres restent intacts (`ota_service.c` L27). |
| **OTA Double Banque (`2BNK`)** | La flash de 512 Kio contient deux emplacements firmware de 128 Kio (`0x00000` et `0x20000`). Le nouveau firmware est écrit dans la banque inactive ; la ROM de démarrage lance la banque dont l'octet à l'offset `0x08` vaut `0x4B` (`domain/firmware_image.h`). |
| **NFC Forum Type 4 / ISO-DEP** | Protocole sans contact ISO 14443-4 échangeant des blocs **I-block / R-block / S-block** encapsulant des commandes **APDU** (`SELECT`, `READ BINARY`) pour lire le fichier **CC** (`E103`) et le fichier **NDEF** (`E104`) (`domain/nfc_type4.c`). |
| **NDEF** | Format standard de message NFC (ex. enregistrement Texte `'T'` ou URI `'U'`) interprété nativement par Android/iOS (`domain/nfc_text.c`, `domain/nfc_type4.c`). |
| **SWS (Single Wire Slave)** | Interface série 1 fil propre à Telink permettant de flasher la flash interne par câble USB/UART en cas de blocage ou de firmware d'origine (`serialflasher.cpp` L5-L23). |
| **Watchdog (`wd_*`)** | Chien de garde matériel qui réinitialise le TLSR8258 si `wd_clear()` n'est pas appelé pendant `WATCHDOG_MS = 8000` ms (`main.c` L54, L107, L185-L186). |

---

## 3. Matériel et environnement

### 3.1 Microcontrôleur et mémoires

- **Puce** : Telink **TLSR8258** (`-DCHIP_TYPE=CHIP_TYPE_8258`, bibliothèque `-llt_8258`) (`Firmware/makefile` L3, L15).
- **Horloge système** : `CLOCK_SYS_CLOCK_HZ = 24000000` (24 MHz quartz externe), horloge 32 kHz interne (`blc_pm_select_internal_32k_crystal()`) (`app_config.h` L7, `main.c` L175, L183).
- **Timer système** : 16 MHz (`CLOCK_16M_SYS_TIMER_CLK_1S`, utilisé par `clock_time()` et `wall_clock.c` L8).
- **Flash NOR interne** : **512 Kio (`0x80000` octets)**, secteurs effaçables de 4 Kio (`0x1000`), pages programmables de 256 octets (`0x100`) (`eslprotocol.h` L17, `ota_service.c` L24, `settings_flash.c`).
- **SRAM** : 64 Kio au total, dont **32 Kio (`32768` octets) en banque de rétention** (`DEEPSLEEP_MODE_RET_SRAM_LOW32K`). À titre de référence, `UNIVERSEL_v4.bin` consommait **41 633 octets de RAM totale** et **32 204 octets de RAM de rétention** (marge critique de 564 octets sous le plafond de 32 768 octets !) (`ARCHIVES/UTILE_METADONNEES/UNIVERSEL/V4/BUILD.json` L7-L9, `ble/ble.c` L196).

### 3.2 Cartes supportées et brochage GPIO exact

Le firmware universel supporte **trois câblages matériels** sélectionnés dynamiquement par `board_select_for_panel(model)` selon le profil d'écran (`infrastructure/board.c` L8-L78, `infrastructure/board.h` L46-L53) :

| Signal | Stellar (`board_stellar`) : 213FN, 213RN, 154R-NP, BW213, 213ICE, 296 | Hanshow V2 (`board_hanshow_v2`) : BWRY213 (modèle 7) | Polaris (`board_polaris230`) : Polaris 230SQ-N (modèle 9) |
|---|---|---|---|
| **`EPD_RESET`** | `GPIO_PD4` | `GPIO_PD4` | `GPIO_PD4` |
| **`EPD_DC`** | `GPIO_PD7` | `GPIO_PB7` | `GPIO_PB7` |
| **`EPD_BUSY`** | `GPIO_PA1` | `GPIO_PA1` | `GPIO_PA1` |
| **`EPD_CS`** | `GPIO_PB4` | `GPIO_PD2` | `GPIO_PD2` |
| **`EPD_CLK`** | `GPIO_PB5` | `GPIO_PD7` | `GPIO_PD7` |
| **`EPD_MOSI`** | `GPIO_PB6` | `GPIO_PB6` | `GPIO_PB6` |
| **`EPD_ENABLE`** (alim dalle, actif bas) | `GPIO_PC5` (`epd_enable_driven = 0`, laissé en entrée pull-up 1 MΩ) | `GPIO_PB5` (`epd_enable_driven = 1`, piloté en sortie) | `GPIO_PB5` (`epd_enable_driven = 1`, piloté en sortie) |
| **`LED_RED`** | `GPIO_PD2` | `GPIO_PB4` | `GPIO_PB4` |
| **`LED_GREEN`** | `GPIO_PD3` | `GPIO_PD3` | `GPIO_PD3` |
| **`LED_BLUE`** | `GPIO_PA7` | `GPIO_PA7` | `GPIO_PA7` |
| **`battery_adc`** | `GPIO_PB7` | `GPIO_PB7` *(partagé avec `EPD_DC` !)* | `GPIO_PB3` |
| **`RXD` / `TXD`** (UART) | `GPIO_PA0` / `GPIO_PB1` | `GPIO_PA0` / `GPIO_PB1` | `GPIO_PA0` / `GPIO_PB1` |
| **`NFC_SDA` / `NFC_SCL`** (I²C) | `GPIO_PC0` / `GPIO_PC1` (`I2C_GPIO_GROUP_C0C1`) | `GPIO_PC0` / `GPIO_PC1` | `GPIO_PC0` / `GPIO_PC1` |
| **`NFC_CS`** (actif bas) | `GPIO_PC6` (pull-up 10 kΩ) | `GPIO_PC6` | `GPIO_PC6` |
| **`NFC_IRQ`** (actif bas, open-drain) | `GPIO_PC4` (entrée, pull-up 10 kΩ) | `GPIO_PC4` | `GPIO_PC4` |

> **Attention matérielle critique** : Sur Stellar, `PD2` est la LED rouge et `PB4` est `EPD_CS` ; sur Polaris/Hanshow V2, ces deux broches sont **inversées** (`PD2` = `EPD_CS`, `PB4` = LED rouge). C'est pourquoi `board_select_for_panel()` **éteint le PWM LED et passe toutes les anciennes broches en entrée** avant de basculer `board` (`infrastructure/board.c` L81-L95). Tant qu'aucun profil n'est confirmé (`selected_model == PANEL_MODEL_AUTO`), `board_is_configured()` renvoie `0` et **bloque tout accès dalle, LED et ADC**.

### 3.3 Profils d'écrans supportés

*(Source : `SOURCES/FirmwareUniverselTemperature/Firmware/src/domain/panel.h` L6-L22, `domain/panel.c` L4-L25, `infrastructure/epd/epd_panel.c` L29-L48).*

| ID (`PANEL_MODEL_*`) | Nom | Résolution (`W × H`) | Octets / plan | Rouge / Jaune | Partiel | Polarité `BUSY` | Contrôleur / Pilote |
|---|---|---|---|---|---|---|---|
| `0` (`AUTO`) | `CHOISIR MODELE` | `0 × 0` | `0` | Non | Non | — | Non configuré (aucun accès GPIO) |
| `1` (`BW213`) | `BW213` | `250 × 122` | `4 000` | Non | Oui | Actif bas | UC8151 (`EPD_CLASSIC_213F_Display`) |
| `2` (`BWR213`) | `BWR213` | `250 × 122` | `4 000` | Rouge | Oui | Actif bas | UC8151C (`EPD_BWR_213_Display`) — Stellar 213R-N |
| `3` (`BWR154`) | `PRO154R-NP` | `200 × 200` | `5 000` | Rouge | **Non** | Actif haut | SSD16xx (`EPD_BWR_154_Display`) — Stellar 154R-NP |
| `4` (`BW213_ICE`) | `213ICE` | `212 × 104` | `2 756` | Non | Oui | Actif haut | SSD16xx (`EPD_BW_213_ice_Display`) |
| `5` (`BWR296`) | `BWR296` | `296 × 128` | `4 736` | Rouge | Oui | Actif haut | SSD16xx (`EPD_BWR_296_Display`) |
| `6` (`BW296`) | `BW296` | `296 × 128` | `4 736` | Non | Oui | Actif haut | SSD16xx (`EPD_BWR_296_Display`, sans plan rouge) |
| `7` (`BWRY213`) | `BWRY213` | `250 × 122` | `4 000` | Rouge + Jaune | Non | Actif bas | JD/4 couleurs (`EPD_BWRY_213_Display`, expérimental) |
| `8` (`BW213F`) | `PRO213F` | `250 × 122` | `4 000` | Non | **Non** | Actif haut | SSD16xx (`EPD_BW_213F_Display`) — Stellar 213F-N |
| `9` (`POLARIS230`) | `POLARIS230` | `250 × 122` | `4 000` | Rouge + Jaune | Fenêtre (`PMODE=1`) | Actif bas | JD79661 (`EPD_POLARIS_230_DisplayRegion`) — Polaris 230SQ-N |

Formule de taille d'un plan : `panel_plane_bytes = width * ((height + 7) / 8)` (`domain/panel.c` L34-L37). Maximum global : `PANEL_MAX_PLANE_BYTES = 5000` (200 × 200 / 8).

### 3.4 Toolchain, flags de compilation et flash

- **Compilateur cible** : `tc32-elf-gcc` (fourni dans `SOURCES/stellar-L3N-etag-213F-V2/Firmware/tc32_windows/bin/` ou `tc32_linux/bin/`) (`Firmware/makefile` L5-L13).
- **SDK Telink** : `TEL_PATH := ../../stellar-L3N-etag-213F-V2/Firmware` (`components/`, `make/`, `liblt_8258.a`).
- **Script d'édition de liens** : `static_src/boot.link` (`Firmware/makefile` L60).
- **Flags GCC communs** (`Firmware/makefile` L42-L54) :
  `-ffunction-sections -fdata-sections -Wall -O2 -fpack-struct -fshort-enums -finline-small-functions -std=gnu99 -funsigned-char -fshort-wchar -fms-extensions -Wno-unused -DCHIP_TYPE=CHIP_TYPE_8258`
  *(Note : `main.o` et `ble/rxtx_commands.o` ajoutent `-Os` pour économiser la RAM de rétention — `project.mk` L170).*
- **Macros UNIV** (`project.mk` L9) :
  `-DUNIVERSAL_CLASSIC_BUILD -DUNIVERSAL_TEMPERATURE_BUILD -DPOLARIS_CLASSIC_STABLE_V4` *(l'arbre actuel ajoute `-DSTELLAR_NFC_TYPE4 -DUNIVERSAL_NFC_V8`)*.
- **Macro NFC V8** (`stellar-L3N-etag-213R-NFC/Firmware/src/project.mk` L63-L64) :
  `STELLAR_NFC_TYPE4=1` → `-DSTELLAR_NFC_TYPE4`.
- **Tests hôtes (PC)** : GCC MinGW (`E:\Qt\Tools\mingw1310_64\bin\gcc.exe`) avec `-DHOST_BUILD`, qui neutralise `RAM` et `_attribute_ram_code_` (`sections.h` L6-L8).
- **Commandes de compilation et test** :
  - Compilation TC32 sans publication : `python SOURCES\FirmwareUniverselTemperature\tools\build.py --compile-only`
  - Tests hôtes : `python SOURCES\FirmwareUniverselTemperature\tests\run.py`
  - Compilation + validation + publication : `python SOURCES\FirmwareUniverselTemperature\tools\build.py` et `tools\verify.py`
  - Compilation NFC V8 : `SOURCES\stellar-L3N-etag-213R-NFC\COMPILER_213R_NFC.cmd` (ou `SOURCES\build_firmwares.py`)
- **Flashage** :
  - **Par BLE (OTA)** : via ESL Monitor sur le service `0x221F` / `0x331F`, taille max `0x1FF00` (130 816 octets), en-tête Telink `KNLT` à l'offset `0x08` (`0x4B 0x4E 0x4C 0x54`) et marqueur double banque `2BNK` à l'offset `0x1C` (`eslprotocol.h` L14-L15, `domain/firmware_image.h` L7-L14).
  - **Par USB/UART (SWS)** : via `SerialFlasher` dans ESL Monitor (`serialflasher.cpp`), trames SWS encodées 10 bits (`0x5A` + adresse 24 bits + `0x00` + données, bit `1 = 0x80`, bit `0 = 0xFE`), contrôle DTR/RTS requis, taille max `0x40000` (`eslprotocol.h` L16). *(Le débit par défaut côté UI n'est pas fixé dans `serialflasher.cpp`, il est passé en paramètre à `open(portName, baudRate)` ; la valeur exacte du débit par défaut dans le panneau UI est `NON DOCUMENTÉ` dans les fichiers lus).*

  - **Image UART de motif effacé** : `COMPILÉ/EXPERIMENTAL/UART_ERASE_PATTERN/UART_ERASE_PATTERN_256K.bin` fait exactement `0x40000` octets. Tous les octets valent `0xFF` sauf les champs d'en-tête `KNLT`, la longueur `0x40000` et le marqueur `2BNK` requis par le contrôle de fichier du Monitor. Le flashage UART standard efface les secteurs `0x00000`–`0x3FFFF`, puis programme ce motif : seule cette plage finit dans l'état effacé `0xFF`; les secteurs `0x40000`–`0x7FFFF` restent inchangés. Ce fichier n'est **pas un firmware amorçable** et son flashage retire le firmware présent dans les deux banques, ce qui impose un reflashage SWS pour récupérer l'étiquette. Pour effacer la flash complète, utiliser l'opération dédiée **« Effacer toute la flash »**; elle touche aussi les zones MAC/calibration à préserver et doit être considérée comme destructive.

### 3.5 Cartographie complète de la mémoire Flash (512 Kio = `0x00000`–`0x7FFFF`)

*(Sources : `domain/firmware_image.h`, `ble/ota_service.c` L22-L24, `infrastructure/storage/image_store.c` L13-L21, `infrastructure/storage/settings_flash.c` L10-L13, `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/storage/nfc_content_flash.c` L8).*

| Plage d'adresses | Taille | Contenu | Règles d'accès |
|---|---|---|---|
| `0x00000` – `0x1FFFF` | 128 Kio | **Banque Firmware 0** | Octet `0x00008` = `0x4B` (`'K'`) si active. Dernière page (`0x1FF00`) jamais écrite par OTA. |
| `0x20000` – `0x3FFFF` | 128 Kio | **Banque Firmware 1** | Banque de staging OTA si banque 0 active (et réciproquement). `2BNK` à `+0x1C` permet d'exécuter directement depuis `0x20000`. |
| `0x40000` – `0x40FFF` | 4 Kio | **En-tête Magasin d'images** | `image_store_header_t` (magic `0x534C4453` `"SLDS"`, version `1`, checksum XOR). |
| `0x41000` – `0x75FFF` | 212 Kio (`0x35000`) | **Données Images / Diaporama** | Jusqu'à 23 images (`IMAGE_STORE_MAX_COUNT`), 2 plans consécutifs par image (`black` puis `red`). Effacement paresseux par secteur de 4 Kio. |
| `0x76000` – `0x76FFF` | 4 Kio | **SDK : Adresse MAC (`CFG_ADR_MAC`)** | **NE JAMAIS EFFACER.** Vérifié à la compilation par `image_store_end_check`. |
| `0x77000` – `0x77FFF` | 4 Kio | **SDK : Calibration RF (`CUST_CAP_INFO_ADDR`)** | **NE JAMAIS EFFACER.** |
| `0x78000` – `0x780FF` | 256 o | **SDK : Préfixe appairage** | Laissé intact par `settings_flash.c` (sauf lors du recyclage du secteur `0x78000` quand les 60 slots sont pleins — voir `settings_flash.c` L94). |
| `0x78100` – `0x78FFF` | 3 840 o | **Journal Réglages (`SET2`)** | **60 emplacements de 64 octets** (`SETTINGS_SLOT_SIZE = 64`), écriture séquentielle sans effacement, CRC-32 + relecture obligatoire. |
| `0x79000` – `0x79FFF` | 4 Kio | Réservé / non utilisé | `NON DOCUMENTÉ` |
| `0x7A000` – `0x7AFFF` | 4 Kio | **NFC V8 : Secteur A (`NFC_SECTOR_A`)** | 16 pages de 256 octets. Journal atomique (`NF4\x02` + `DONE` + CRC-32). Préserve les données tierces éventuelles. |
| `0x7B000` – `0x7BFFF` | 4 Kio | **NFC V8 : Secteur B (`NFC_SECTOR_B`)** | Secteur alterné pour le recyclage sécurisé sans perte sur coupure secteur. |
| `0x7C000` – `0x7FFFF` | 16 Kio | Fin de flash (SDK / inutilisé) | `NON DOCUMENTÉ` |

---

## 4. Architecture logicielle

### 4.1 Découpage en couches strictes

Le firmware suit une architecture en couches à dépendances unidirectionnelles vers l'intérieur (`project.mk` L10-L14) :

1. **`domain/`** : règles métier pures, encodage/décodage binaire, rendu graphique sur tampon (`epd_canvas`, `epd_scenes`, `temperature_graph`), politique de rafraîchissement (`refresh_policy`), journal flash (`settings_log`), protocole ISO-DEP/APDU (`nfc_type4`, `nfc_text`), CRC-32. **Aucune dépendance au SDK Telink** : compilable et testable directement sur PC (`-DHOST_BUILD`).
2. **`application/`** : cas d'usage et machines d'états (`display`, `screen`, `universal_temperature`, `device_settings`, `auto_model`, `power`, `image_upload`, `local_time`, `status_led`, `nfc_type4_tag`). N'accède au matériel que via les interfaces `application/ports/*.h`.
3. **`infrastructure/`** : pilotes matériels et adaptateurs SDK (`board`, `wall_clock`, `battery`, `i2c`, `led`, `uart`, `epd/*`, `storage/*`, `nfc`, `nfc_type4_radio`).
4. **`ble/`** : pile GAP/GATT et traduction des écritures ATT en appels `application/` (`ble.c`, `gatt.c`, `rxtx_commands.c`, `epd_service.c`, `ota_service.c`, `nfc_service.c`).
5. **`main.c`** : racine de composition (démarrage, réveil de rétention profonde, boucle principale coopérative, politique de sommeil et watchdog).

### 4.2 Modèle d'exécution : boucle coopérative sans RTOS

Il n'y a **pas de RTOS** (`USE_FREE_RTOS` non activé). Le firmware exécute une **boucle principale infinie** (`main_loop()` en `_attribute_ram_code_`) et une unique routine d'interruption `irq_handler()` qui ne fait que deux appels (`main.c` L41-L45) :
- `irq_blt_sdk_handler()` (radio BLE Telink),
- `status_light_irq()` (PWM logiciel / temporisation LED).

**Règle d'or** : aucune opération longue et bloquante (comme attendre les 20 s de rafraîchissement d'un écran) ne doit se faire dans un callback BLE ou dans `main_loop()`. Tout est découpé en sondages (*polling*) non bloquants.

### 4.3 Séquence de démarrage et de réveil

```text
Reset / Réveil Deep Retention
        │
        ▼
  main() [ram_code]
   ├─ blc_pm_select_internal_32k_crystal()
   ├─ cpu_wakeup_init()
   ├─ deepRetWakeUp = pm_is_MCU_deepRetentionWakeup()
   ├─ rf_drv_init(RF_MODE_BLE_1M)
   ├─ gpio_init(!deepRetWakeUp)   // préserve les pull-ups analogiques au réveil
   ├─ clock_init(SYS_CLK_24M_Crystal)
   ├─ wd_set_interval_ms(8000) + wd_start()
   ├─ si !deepRetWakeUp : image_store_repair_legacy_overlap()
   ├─ blc_app_loadCustomizedParameters()
   ├─ si deepRetWakeUp && board_is_configured() : init_led()
   ├─ init_uart() ; init_i2c()
   │
   ├──[deepRetWakeUp == 1]──► init_after_deep_retention()
   │                           ├─ blc_ll_initBasicMCU()
   │                           ├─ rf_set_power_level_index(RF_POWER_P3p01dBm)
   │                           ├─ blc_ll_recoverDeepRetention()
   │                           ├─ init_nfc()
   │                           └─ bls_pm_setSuspendMask(0)
   │
   └──[deepRetWakeUp == 0]──► init_normal()
                               ├─ random_generator_init() ; wall_clock_init()
                               ├─ image_store_init()      // AVANT device_settings_load()
                               ├─ device_settings_load()  // lit journal SET2 en 0x78100
                               ├─ nfc_type4_tag_load()    // lit journal NF4 en 0x7A000/B000
                               ├─ auto_model_init()       // preuves lecture seule (sans GPIO)
                               ├─ display_init(model)     // sélectionne le câblage board_t
                               ├─ power_sample_battery()  // ADC uniquement si profil configuré
                               ├─ ble_init()              // GAP, GATT, Adv avec nom persisté
                               ├─ local_time_init() ; universal_temperature_init()
                               ├─ screen_restore_scene()
                               ├─ init_nfc()
                               └─ bls_pm_setSuspendMask(0)
        │
        ▼
   irq_enable()
        │
        ▼
   while (1) main_loop()
```

*(Source : `SOURCES/FirmwareUniverselTemperature/Firmware/src/main.c` L57-L213).*

### 4.4 Machine d'états de la boucle principale (`main_loop`) et gestion du sommeil

À chaque itération (`main.c` L102-L171) :
1. **`wd_clear()`** : réarme le watchdog 8 s.
2. **`blt_sdk_main_loop()`** : traite la pile BLE (radio, callbacks ATT `rxtx_commands_write`, `epd_service_write`, `ota_service_write`).
3. **`wall_clock_tick()`** : avance `uptime_seconds` et `utc_seconds` par pas de `16 000 000` ticks (rattrape plusieurs secondes si l'étiquette a dormi).
4. **Fenêtre d'ouverture BLE (`opening = ble_is_opening()`)** : pendant 4 s après `BLT_EV_FLAG_CONNECT` (ou jusqu'à la première commande RXTX qui appelle `ble_control_ready()`), `main_loop()` saute l'ADC, la dalle et les nouvelles sondes NFC pour laisser la découverte GATT s'achever sans latence.
5. **Service NFC** : si un échange RF NFC est actif (`nfc_exchange`), saute à `awake:` (`bls_pm_setSuspendMask(0)`).
6. **Échantillonnage température & pile** : `universal_temperature_sample(connected)` (jamais pendant un rafraîchissement, un upload d'images ou un export d'historique `ED`).
7. **Mise à jour d'écran** : `screen_update(connected, ble_device_name())`.
8. **LED de statut** : `status_led_update(connected)` (uniquement si `display_is_configured()`).
9. **Sauvegarde différée des réglages** : si `!connected && !display_is_refreshing()`, appelle `device_settings_save_if_changed()`.
10. **Sondage fin de rafraîchissement (`display_poll()`)** et choix du mode de veille :
    - **Si un rafraîchissement est en cours** : arme le réveil pad sur `EPD_BUSY` (`epd_panel_wake_on_idle(model)`) et limite la veille à `SUSPEND_ADV | SUSPEND_CONN` (veille légère).
    - **Sinon** : désarme le réveil `EPD_BUSY`. Ajoute `DEEPSLEEP_RETENTION_ADV` au masque de veille **uniquement** si la radio NFC n'est pas en écoute (`!nfc_type4_radio_listening()`) **et** si la dalle n'est pas une Polaris (`model != PANEL_MODEL_POLARIS230`).
    - **Réveil `NFC_IRQ` (`PC4`)** : combiné avec `EPD_BUSY` via `PM_WAKEUP_PAD`.
    - **Maintien éveillé (`awake:`)** si `NFC_IRQ_PENDING`, `ble_is_opening()`, `nfc_service_busy()` ou `status_light_busy()`.

---

## 5. Affichage et backend principal (source UNIV V4)

### 5.1 Initialisation, détection prudente du profil et sécurité matérielle

- **Principe fondamental** : le profil `0` (`PANEL_MODEL_AUTO`) est un état **non configuré** (`display_is_configured() == 0`). Dans cet état, `epd_panel_detect()` renvoie `PANEL_MODEL_AUTO` sans jamais toucher aux GPIO (`epd_panel.c` L75-L76). Aucun accès dalle, aucune lecture ADC (`battery.c` L11) et aucune animation LED ne sont exécutés.
- **Autodétection sans sonde GPIO** (`application/auto_model.c`, `domain/model_detection.h`) : au démarrage (`auto_model_init()`), le firmware examine uniquement des preuves en lecture seule en flash :
  1. Réglages `SET2` déjà confirmés (`MODEL_SOURCE_SAVED = 1`),
  2. Réglages hérités (`MODEL_SOURCE_LEGACY = 2`),
  3. Identité `E8` trouvée dans l'autre banque flash (`MODEL_SOURCE_PREVIOUS_FIRMWARE = 3`),
  4. Modèle du magasin d'images (`MODEL_SOURCE_PREVIOUS_IMAGES = 6`).
  En cas d'ambiguïté (ex. ancien modèle `2` sans preuve de famille), l'étiquette reste sur le modèle `0` et attend une confirmation explicite par BLE (`E0 <modèle>` ou `EF 02 <seq> <modèle>`).

### 5.2 Géométrie du canevas et plans mémoire

*(Source : `domain/epd_canvas.h` L5-L19, `application/display.c` L44-L47).*

- **Tampons statiques** :
  - `static RAM uint8_t black_plane[5000]` : placé en **RAM de rétention** (survit au `deep_retention`).
  - `static uint8_t red_plane[5000]` : placé en **SRAM ordinaire** (recalculé ou rechargé avant chaque rafraîchissement ; **ne survit pas** au `deep_retention`).
- **Organisation des pixels** : colonnes parcourues de la **droite (`x = width - 1`) vers la gauche (`x = 0`)**. Chaque colonne occupe `(height + 7) / 8` octets (16 octets pour 122 lignes, 25 octets pour 200 lignes), pixel le plus haut dans le bit de poids fort (MSB, bit 7). Les bits excédentaires en bas de colonne (lignes 122–127) restent blancs.
- **Polarité** :
  - Plan noir : `1` = blanc, `0` = noir.
  - Plan rouge : `1` = rouge, `0` = transparent/blanc.
  - Dalles 4 couleurs (Polaris / BWRY) : `(noir=1, rouge=1)` = jaune (`EPD_INK_YELLOW`).

### 5.3 Politique de rafraîchissement et prévention du ghosting

*(Source : `domain/refresh_policy.h`, `domain/refresh_policy.c`, `application/display.c` L295-L323).*

Pour les scènes redessinées périodiquement, `refresh_policy_decide()` calcule deux empreintes **FNV-1a 32 bits** (graine `2166136261u`, multiplicateur `16777619u`) sur `black_plane` et `red_plane` :
1. **`REFRESH_SKIP`** : si `!redraw && shown_valid && black_hash == prev && red_hash == prev` → aucun rafraîchissement lancé (économie maximale de pile).
2. **`REFRESH_FULL`** : si `redraw`, ou `!partial_ok`, ou `!shown_valid`, ou si le **plan rouge a changé** (un rafraîchissement partiel ne peut pas dessiner le rouge), ou si `!fast && partial_count >= 10` (`REFRESH_POLICY_FULL_INTERVAL`). Remet `partial_count = 0`.
3. **`REFRESH_PARTIAL`** : sinon ; incrémente `partial_count`.

**Cas particuliers par dalle** (`display.c` L93-L117, `panel.c` L7-L24) :
- Dalles sans rouge (`has_red == 0`, ex. 213F-N) : `red` est forcé à `NULL`.
- Dalles sans partiel (`has_partial == 0`, ex. 154R-NP, 213F-N) : `full` est toujours forcé à `1`.
- **Polaris 230SQ-N (`POLARIS_CLASSIC_STABLE_V4`)** : `full` est forcé à `0` et une région est toujours fournie (`EPD_POLARIS_230_DisplayRegion`, mode fenêtre `PMODE=1`), même pour une image complète, afin de garder le chemin asynchrone compatible BLE.

### 5.4 Cycle matériel d'un rafraîchissement EPD et timeout `BUSY`

*(Source : `infrastructure/epd/epd_panel.c` L56-L173, `epd_spi.c`, `application/display.c` L74-L131, L444-L485).*

1. **Vérification pile** (`power_refresh_allowed()`) : refusé si tension `< 2200 mV` (`BATTERY_REFRESH_MIN_MV`), repris seulement à `>= 2300 mV` (`BATTERY_REFRESH_RESUME_MV`, hystérésis de 100 mV). En cas de refus, `refresh_deferred = 1` est mémorisé pour redessiner dès que la pile remonte (`display_take_deferred_refresh()`).
2. **Alimentation & Reset matériel** (`power_up_and_reset`) :
   - `EPD_init()` + `EPD_POWER_ON()` + attente (`5 ms`, ou `200 ms` sur Polaris),
   - `EPD_RESET = 0` pendant `10 ms`, puis `EPD_RESET = 1` pendant `10 ms` (+ `200 ms` supplémentaires sur Polaris JD79661).
3. **Transfert SPI bit-bang** (`epd_spi.c` L59-L211) : `drivers[model].display(black, red, size, full)` envoie les commandes/LUT/données et renvoie la température interne du contrôleur (au 1/256 °C, convertie en dixièmes de °C par `temperature_x10_from_x256()`, sauf Polaris qui lit la température séparément).
4. **Attente de montée de `BUSY`** : boucle jusqu'à ce que la dalle signale qu'elle est occupée, bornée à `BUSY_START_TIMEOUT_US = 20 000 µs` (`100 000 µs` sur Polaris).
5. **Phase asynchrone (`refreshing = 1`)** : `main_loop()` continue de tourner et sert le BLE. `display_poll()` vérifie `epd_panel_is_idle(model)` à chaque tour :
   - Dès que la dalle est libre : enregistre la durée réelle `refresh_ms[refresh_full]` (utilisée pour le mode `clock_sync`), envoie `epd_panel_sleep(model)` (`sleep()` contrôleur + `EPD_POWER_OFF()`), remet `refreshing = 0`.
   - **Timeout `BUSY`** : si la dalle ne redevient pas libre au bout de **`DISPLAY_REFRESH_TIMEOUT = 60 s`**, `display_poll()` appelle `end_refresh()` et `refresh_policy_forget()` (la prochaine trame repartira d'un rafraîchissement complet) **sans relancer immédiatement de boucle infinie** (`display.c` L464-L479).
6. **File d'attente explicite (1 emplacement)** : si une commande brute (`epd_service` ou `B1`) arrive pendant `refreshing == 1`, elle est mise en attente dans `explicit_refresh_pending` / `explicit_refresh_size` et lancée dès la fin du cycle en cours, sans jamais couper un cycle couleur en cours (`display.c` L25-L26, L239-L250, L480-L483).

### 5.5 Les 5 scènes et le moteur Température (UNIV V4)

*(Sources : `application/screen.h`, `application/screen.c`, `application/universal_temperature.c`, `domain/universal_temperature.c`, `domain/temperature_graph.h`).*

| Scène (`E1`) | Rôle | Comportement de mise à jour |
|---|---|---|
| `0` (`IMAGE`) | Image fixe (index 0 du magasin flash) | Affiche si `image_store_take_display_pending()` ou `redraw_requested` et si `plane_size` correspond à la dalle. Toujours en rafraîchissement complet. |
| `1` (`CLOCK`) | Grande horloge (`epd_scene_draw_clock`) | Cadence `clock_interval` (1–60 min). En mode `clock_sync = 1`, anticipe le démarrage du rafraîchissement de `display_refresh_duration_ms(kind) + WAKE_MARGIN_MS (1100 ms)` pour que l'image apparaisse à la seconde pile de la minute. |
| `2` (`DASHBOARD`) | Horloge + nom + température décimale + pile | Même planification que `CLOCK`. Avant la première synchro `DD`, rafraîchit tout de même température/pile/état BLE toutes les `clock_interval` minutes (`screen.c` L267-L278). Sur `BW213F`, ajoute une marge gauche de 4 px (`BW213F_DASHBOARD_LEFT_INSET`). |
| `3` (`SLIDESHOW`) | Diaporama sur les images flash (1 à 23) | Avance toutes les `slideshow_interval` secondes (0 = 60 s). |
| `4` (`TEMPERATURE`) | **Graphique** (`display_mode = 0`) ou **Thermomètre** (`display_mode = 1`) | Géré par `universal_temperature_screen()`. Deux cadences d'écran distinctes conservées dans `SET2`. |

**Moteur Température & Historique RAM (`universal_temperature.c`, `temperature_graph.h`)** :
- **Acquisition (`universal_temperature_sample`)** :
  - Cadence en scène Température : `config.sample_seconds` (**5 s à 86 400 s / 24 h**).
  - Cadence dans les autres scènes : `TELEMETRY_CONNECTED_INTERVAL = 30 s` (connecté) ou `TELEMETRY_IDLE_INTERVAL = 300 s` (déconnecté).
  - Lit d'abord la pile (`power_sample_battery()`). Si `power_refresh_allowed()` est faux, n'alimente pas le capteur d'écran (`latest = TEMPERATURE_UNAVAILABLE`) mais publie quand même la tension pile.
  - Plage valide : `-40,0 °C` (`-400`) à `+85,0 °C` (`+850`).
  - Appelle `temperature_graph_observe(&history, now, latest, interval, config.record_on_change)`. En mode « enregistrer si changement », une valeur identique ne consomme aucun emplacement mais maintient la continuité du trait ; une mesure ratée ou tardive marque une lacune (`gap_before` / `bucket_gap_before`).
- **Structure mémoire bornée (en RAM de rétention)** :
  - `GRAPH_CAPACITY = 121` points bruts (`at[121]` + `temperature[121]`).
  - `GRAPH_BUCKET_CAPACITY = 72` tranches de 5 min (`GRAPH_BUCKET_SECONDS = 300 s`), stockant chacune un min et un max horodatés à la seconde près sur 5 octets (`extrema[72][5]`, 11 bits température + 9 bits offset seconde).
  - Total exportable via `ED v4` : `HISTORY_SLOTS = 121 + 2 * 72 = 265` enregistrements.
  - **Perdu au redémarrage / coupure de pile** (RAM uniquement, afin de préserver la zone flash d'images `0x40000`–`0x75FFF`).
- **Instantané d'export `ED v4`** : pendant qu'un client lit l'historique (`reading == 1`), les nouvelles acquisitions sont différées ; l'instantané expire automatiquement après **60 s** au total ou **5 s** sans nouvelle requête de page (`universal_temperature_history_busy()`, L49-L54).

### 5.6 Stockage persistant des réglages (`SET2`) et des images

- **Journal `SET2` (`domain/settings_log.h`, `infrastructure/storage/settings_flash.c`)** :
  - 60 emplacements de 64 octets dans `0x78100`–`0x78FFF`.
  - Format d'un emplacement (little-endian) :
    - `0..3` : Magic `0x32544553` (`"SET2"`)
    - `4..7` : Numéro de séquence `uint32_t` (incrémenté à chaque sauvegarde)
    - `8` : Longueur de charge utile (`SETTINGS_PAYLOAD_LEN = 49` octets : 10 octets v1 + 18 octets nom BT + 1 octet timing Polaris + 1 octet version profil universel + 1 octet version température + 14 octets `temperature_config` + 4 octets `temperature_other_refresh`)
    - `9..57` : Charge utile
    - `58..59` : Bourrage à `0x00`
    - `60..63` : CRC-32 des octets `0..59`
  - **Fiabilité** : écrit dans le premier emplacement vide (`0xFF`), n'efface le secteur que lorsque les 60 emplacements sont pleins, et **relit les 64 octets** (`memcmp == 0`) avant de retourner `1`. En cas d'échec de sauvegarde automatique en boucle principale, `device_settings.c` attend 30 s avant de réessayer (`ARCHIVES/UTILE_METADONNEES/UNIVERSEL/V4/LISEZMOI.md` L8).
- **Magasin d'images (`infrastructure/storage/image_store.c`)** :
  - En-tête `image_store_header_t` à `0x40000` (effacé dès `E5 00`, réécrit uniquement au commit `E5 02` après vérification du CRC-32 global sur tous les plans noirs et rouges).
  - Si la connexion BLE coupe avant `E5 02`, `ble_disconnect_callback()` appelle `image_upload_abort()` et le magasin reste proprement vide.

---

## 6. NFC (source NFC V8)

> **Source exclusive de cette section** : `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/` (mode `STELLAR_NFC_TYPE4=1`, sans `STELLAR_213RN_V9` ni `ESL_NFC_V10`).

### 6.1 Matériel, brochage et bus I²C sécurisé

- **Broches** (`infrastructure/board.h` L47-L50, `infrastructure/nfc.c` L10-L22) :
  - `NFC_SDA = GPIO_PC0`, `NFC_SCL = GPIO_PC1` (`I2C_GPIO_GROUP_C0C1`),
  - `NFC_CS = GPIO_PC6` : actif bas, sortie + entrée activées, pull-up 10 kΩ, maintenu à `1` (relâché) entre chaque transaction I²C pour laisser la puce écouter/émettre en RF,
  - `NFC_IRQ = GPIO_PC4` : actif bas (open-drain), entrée avec pull-up 10 kΩ.
- **Bus I²C borné (`infrastructure/i2c.c`)** :
  - Les routines SDK standard ne vérifient ni le NACK ni le blocage `BUSY`. `i2c.c` implémente un transfert manuel octet par octet (`memory_transfer`, L100-L133) avec :
    - timeout `BUSY` strict de **2 000 µs** (`wait_i2c`, L41),
    - détection `FLD_I2C_NAK` sur chaque phase (`I2C_PHASE_WRITE_ID`, `ADDRESS_HIGH`, `ADDRESS_LOW`, `READ_ID`, `DATA`, `STOP`),
    - réinitialisation matérielle du contrôleur I²C (`reg_rst0 |= FLD_RST0_I2C`) en cas de timeout (`stop_i2c`, L78-L83),
    - vitesses supportées : **100 kHz** (`fast = 0`) et **400 kHz** (`fast = 1`), diviseur `CLOCK_SYS_CLOCK_HZ / (4 * freq)`.
  - **Adresses I²C testées** (format 8 bits SDK = adresse 7 bits `<< 1`) : `DEVICE_ID = 0xAE` (7 bits `0x57`), puis repli `ALTERNATE_DEVICE_ID = 0xA0` (7 bits `0x50`) si aucun ACK (`nfc_type4_radio.c` L22, L314-L320).

### 6.2 Détection de la puce et initialisation du canal Type 4

*(Source : `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/nfc_type4_radio.c` L19-L324).*

**Important** : sur `FM11NT082C`, après la descente de `NFC_CS = 0`, il faut attendre au moins **250 µs** (50 µs sur `FM11NC08`, 500 µs puis 5 000 µs lors de la première sonde) avant d'envoyer le START I²C, puis `10 µs` après `NFC_CS = 1` (`read_contact` L53-L71, `read_bytes` L86, `recognize_profile` L149-L150).

**Étapes d'initialisation (`enable_radio`)** :
1. **Reconnaissance du profil (`recognize_profile`, L137-L165)** — en lecture seule à 100 kHz :
   - Lit 4 octets en `0x03A0` (ATQA/SAK) et 2 octets en `0x03B0` (ATS : `ats[0]` entre 2 et 20, `(ats[1] & 0x0F) <= 8`).
   - **Profil `PROFILE_NC08` (`1`)** : `type4_identifiers(id)` vrai (`(id[0..1] == 0x44,0x00 || 0x00,0x44)` et `id[3] == 0x20`) **et** `id[2] == 0x04`.
   - **Profil `PROFILE_NT082C` (`2`)** : lit 4 octets en `0x03BC` vérifiant `type4_identifiers(id)` **et** 4 octets de config usine en `0x0390` vérifiant `(cfg[0] & 1) && !(cfg[1] & 0x0C) && ((cfg[0]^cfg[1]^cfg[2]^cfg[3]) == 0xFF)`. Sauvegarde `factory_cfg0` et `factory_cfg1`.
2. **Armement du canal (`arm_channel`, L281-L301)** — essaie d'abord à **400 kHz** (`fast = 1`), puis repli à **100 kHz** (`fast = 0`) :
   - **Pour `FM11NT082C` (`arm_nt082c`, L195-L256)** :
     1. `INIT_LIVE_CONFIG` (`1`) : lit `CHIP_STATUS` (`0xFFE7`, bit 0 doit être `0`), `USER_CFG0` (`0xFFE0`, bits `0xE1` == `factory_cfg0`), `USER_CFG1` (`0xFFE1`, bits `0xFC` == `factory_cfg1`), `USER_CFG2` (`0xFFE2`).
     2. `INIT_FIFO_COUNT` (`2`) : lit `FIFO_COUNT` (`0xFFF2`), vérifie `(fifo & 0x3F) <= 32`.
     3. `INIT_POWER_IRQ` (`3`) & `INIT_IRQ_MASKS` (`4`) : écrit puis **relit et vérifie** les 5 registres :
        - `USER_CFG0` (`0xFFE0`) : masque `0x10` → `0x10` (maintient les registres volatils alimentés après remontée de `CSN`),
        - `USER_CFG2` (`0xFFE2`) : masque `0x3F` → `0x10 | max(8, sleep)` (arbitrage FCFS + IRQ open-drain actif bas sur `PC4`),
        - `MAIN_IRQ_MASK` (`0xFFFA`) : masque `0x3F` → `0x3F & ~0x10` (`0x2F`, démasque **uniquement** `IRQ_RX_DONE`),
        - `FIFO_IRQ_MASK` (`0xFFFB`) : masque `0x0F` → `0x0F` (tous masqués),
        - `AUX_IRQ_MASK` (`0xFFFC`) : masque `0x3F` → `0x3F` (tous masqués).
     4. `INIT_CLEAR_FIFO` (`5`) : lit les 3 registres `MAIN_IRQ` (`0xFFF7`–`0xFFF9`, clear-on-read), écrit `0xFF` dans `FIFO_CLEAR` (`0xFFF1`).
     5. `INIT_ENABLE_RF` (`6`) : écrit `RF_ENABLE = 0xCC` dans `RF_CONTROL` (`0xFFE6`), relit et vérifie `(val & 1) == 0`.
     6. **Rollback atomique** : en cas d'échec à n'importe quelle étape, restaure les registres déjà modifiés dans l'ordre inverse (`restore:`, L248-L255).
   - **Pour `FM11NC08` (`arm_nc08`, L258-L279)** : vérifie l'absence d'aliasing mémoire (`reg & 0x03FF`), écrit `MAIN_IRQ_MASK = {0xEF, 0xFF, 0xFF}`, relit, vide `MAIN_IRQ` et `FIFO_CLEAR`, puis active `RF_CONTROL = 0xCC`.
3. **Reprise automatique** : en cas d'état `NO_CONTACT` ou `CHANNEL_ERROR` (avec `last_io != 0`), `nfc_type4_radio_poll()` réessaie `enable_radio()` toutes les **1 000 ms** (`L367-L368`).

### 6.3 Traitement d'une trame RF (ISO-DEP + APDU Type 4)

*(Sources : `nfc_type4_radio.c` L326-L355, `domain/nfc_type4.c` L10-L270, `domain/nfc_text.c`).*

Lorsque `NFC_IRQ` (`PC4`) passe à `0` (`!gpio_read(NFC_IRQ)`), `service_irq()` exécute :
1. Lit les 3 octets `MAIN_IRQ`, `FIFO_IRQ`, `AUX_IRQ` en un seul transfert depuis `0xFFF7` (clear-on-read).
2. Si `IRQ_ACTIVE` (`0x40`) est levé ou si plus de **700 ms** se sont écoulées depuis la dernière trame, appelle `nfc_type4_reset(&tag)`.
3. Si `IRQ_RX_DONE` (`0x10`) est absent, retourne `1`.
4. Lit `FIFO_COUNT` (`0xFFF2`, masqué par `0x3F` sur NT082C). En cas d'overflow FIFO (`irq[1] & 0x04`), d'erreur RX auxiliaire (`irq[2] & 0x38`), ou de taille `< 3` ou `> 32`, incrémente `discarded` et vide le FIFO (`FIFO_CLEAR = 0xFF`).
5. Lit `count` octets depuis `FIFO` (`0xFFF0`) et vérifie le **CRC-A ISO 14443-3** (polynôme initial `0x6363`, `nfc_type4_has_crc()`, L258-L270).
6. Lit le registre `RATS` (`0xFFF6`), extrait `FSDI = rats >> 4` → taille de trame lecteur : `0 → 16`, `1 → 24`, sinon `32` octets.
7. Appelle **`nfc_type4_exchange()`** avec `count - 2` octets (sans CRC).
8. Si une réponse de longueur `reply > 0` est produite, écrit `tag.frame` dans `FIFO` (`0xFFF0`) puis déclenche l'émission RF en écrivant **`0x55` dans `TX_ENABLE` (`0xFFF4`)** (la puce ajoute le CRC RF matériellement).
9. `nfc_type4_radio_poll()` renvoie `1` pendant **120 ms** après chaque trame valide (`now - last_frame_at < 120`) afin d'empêcher la mise en veille pendant l'échange avec le téléphone (`L377`).

**Couche ISO-DEP (`nfc_type4_exchange`, `domain/nfc_type4.c` L206-L256)** :
- Taille maximale du bloc sans CRC : `NFC_TYPE4_BLOCK_SIZE = 30` octets (`32 - 2`).
- Supporte **CID** (bit `0x08` du PCB, rejette CID `0x0F`), **chaînage** (bit `0x10`), **S(DESELECT)** (`(pcb & 0xF7) == 0xC2`), **R(ACK/NAK)** (`(pcb & 0xE6) == 0xA2`, retransmission du dernier bloc ou envoi du bloc suivant), **I-block** (`(pcb & 0xE6) == 0x02`, y compris I-block vide de présence).

**Couche APDU NFC Forum Type 4 v2.0 (`process_apdu`, L80-L173)** :
- Classe `CLA = 0x00` uniquement (sinon `SW = 0x6E00`).
- **`SELECT` (`INS = 0xA4`)** :
  - Par AID (`P1 = 0x04`, `P2 = 0x00` ou `0x0C`, `Lc = 7`) : accepte l'AID NDEF `D2 76 00 00 85 01 01` (ou `...00`). Capture un **instantané atomique** du message NDEF (`snapshot_message`) afin qu'une écriture BLE concurrente ne corrompe pas la lecture en cours. Retourne `90 00` (sinon `6A 82`).
  - Par File ID (`P1 = 0x00`, `Lc = 2`) : `E1 03` sélectionne le **Capability Container (CC)**, `E1 04` sélectionne le **fichier NDEF**. Retourne `90 00` (ou `69 85` si aucune application sélectionnée, `6A 82` si fichier inconnu).
- **`READ BINARY` (`INS = 0xB0`)** :
  - `Le` doit être dans `1..18` (`NFC_TYPE4_READ_SIZE = 18`, sinon `6C 12`).
  - Si `offset >= length` → `6B 00`. Si aucun fichier sélectionné → `69 86`.
  - **Contenu du fichier CC (`E1 03`, 15 octets)** :
    `00 0F 20 00 12 00 18 04 06 E1 04 00 86 00 FF`
    (`CCLEN=15`, `Mapping v2.0`, `MLe=18`, `MLc=24`, TLV NDEF `04 06`, FID `E1 04`, `MaxSize=134 (2+132)`, lecture libre `0x00`, **écriture RF interdite `0xFF`**).
  - **Contenu du fichier NDEF (`E1 04`, max 134 octets)** : 2 octets `NLEN` big-endian + enregistrement NDEF :
    - Mode Texte (`NFC_TEXT_NAME = 0` ou `NFC_TEXT_CUSTOM = 1`) : `D9 01 <len+3> 04 'T' 'E' 'S' 'L' <mode> 02 'f' 'r' <UTF-8>` (`nfc_text_encode`, `nfc_text.c` L32-L41).
    - Mode URL (`NFC_TEXT_WEB_URL = 4`) : `D1 01 <len+1> 'U' 00 <URL ASCII http(s)://...>` (`nfc_type4.c` L69-L76).
- **`UPDATE BINARY` (`INS = 0xD6`)** : toujours refusé en V8 avec `SW = 0x6982` (sécurité / lecture seule côté RF).

### 6.4 Stockage flash atomique NFC (`0x7A000` / `0x7B000`)

*(Source : `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/storage/nfc_content_flash.c`).*

- Utilise les deux secteurs `NFC_SECTOR_A = 0x7A000` et `NFC_SECTOR_B = 0x7B000`, découpés en pages de 256 octets.
- **Format d'un enregistrement (`RECORD_BYTES = 140` octets)** :
  - `0..3` : Magic propriétaire `{'N', 'F', '4', 2}` (relit aussi `{'N', 'F', '4', 1}` en début de secteur pour compatibilité V7)
  - `4..7` : Marqueur de validation `{'D', 'O', 'N', 'E'}` (**programmé en tout dernier !**)
  - `8..11` : `sequence` (`uint32_t` LE)
  - `12` : `mode` (`0` = nom BT, `1` = texte, `4` = URL)
  - `13` : `length` (0 pour nom BT, 1..120 sinon)
  - `14..15` : `0x00 0x00`
  - `16..135` : `text[120]`
  - `136..139` : CRC-32 sur les octets `8..135`
- **Écriture en 3 passes avec relecture byte-à-byte** (`nfc_content_storage_save`, L164-L175) :
  1. Programme `NF4\x02` (`0..3`) et relit.
  2. Programme `sequence..CRC` (`8..139`) et relit.
  3. Programme `DONE` (`4..7`) et relit l'ensemble.
  En cas de coupure de courant à n'importe quelle étape, l'enregistrement précédent reste intact et valide. Un secteur n'est effacé que s'il ne contient **aucune donnée étrangère** (`owned_or_erased == 1`) et ne contient **pas** le dernier enregistrement valide.

### 6.5 Protocole BLE `EE v2` (écriture asynchrone et diagnostics)

*(Sources : `ble/nfc_service.c`, `application/nfc_type4_tag.c`, `application/nfc_tag.h`).*

- `EE 00 <seq>` : interroge les capacités et crée un `snapshot_token = seq`. Répond 20 octets (`reply[4] = 2` pour Type 4, `features = 3` lecture+écriture, `maximum = 120`, `uid = 7×0x00`, `CRC-32` du texte).
- `EE 01 <seq> <token> <offset> <count>` : lit `1..14` octets du snapshot en RAM.
- `EE 02 <seq> <token> <mode> <len> <crc32:4 LE>` : ouvre une transaction (`transaction_token = seq`). Pour `mode = 0` (nom BT), vérifie le CRC contre `ble_device_name()` sans transfert de morceaux.
- `EE 03 <seq> <tx_token> <offset> <data (1..15 o)>` : transfère les octets séquentiellement (`offset == received`).
- `EE 04 <seq> <tx_token>` : valide le CRC et planifie l'écriture flash dans `nfc_tag_poll()` (appelé depuis `main_loop()`, **jamais** depuis le callback ATT). `nfc_service_poll()` retente la notification de résultat jusqu'à succès ou timeout **5 000 ms** (`nfc_service.c` L207).
- `EE 05 <seq> <tx_token>` : annule la transaction en préparation.
- `EE 08 <seq>` : renvoie les 16 octets de diagnostic radio (`nfc_type4_radio_status` : état `0..4`, profil `0..2`, `last_io`, `last_phase`, vitesse `1`/`4`, niveaux GPIO, `last_irq`, compteurs `received`/`answered`/`discarded`/`io_errors`).
- `EE 09 <seq>` : renvoie les 13 octets du rapport d'initialisation (`nfc_type4_radio_init_status` : étape `0..7`, vitesse testée, `CHIP_STATUS`, `USER_CFG0..2`, `FIFO_COUNT`, registre/observé/attendu/masque).

---

## 7. BLE avec les étiquettes (source ESL Monitor)

> **Source exclusive de cette section** : `SOURCES/TemperatureESL/` (`esladvertisement.cpp`, `bletransport.cpp`, `bleclient.cpp`, `eslprotocol.cpp`, `transfercontroller.cpp`, `nfcclient.cpp`, `graphhistoryclient.cpp`, `ledprotocol.cpp`).

### 7.1 Découverte (Scan) et filtrage des annonces

*(Sources : `bleclient.cpp` L41-L81, L287-L371, `esladvertisement.cpp` L9-L73).*

1. **Durée du scan** : `m_discovery->setLowEnergyDiscoveryTimeout(12000)` (**12 secondes**), méthode `LowEnergyMethod`.
   Dans l'onglet Connexions, **Actualiser les ESL** démarre une recherche fraîche : les résultats précédents sont retirés, et seules les annonces satisfaisant `Esl::eslAdvertisement()` sont ajoutées à la liste. Une colonne de sélection dédiée et à largeur fixe expose les cases à cocher pour ouvrir plusieurs appareils. Une ESL non revue pendant cette recherche n'est donc pas présentée comme détectée ; les onglets déjà ouverts restent indépendants de cette liste.
   Le style commun du Monitor dessine explicitement les indicateurs de cases à cocher et de boutons radio (contour contrasté, fond sélectionné et coche SVG), y compris en thème sombre, au lieu de dépendre de l'indicateur natif parfois invisible sous le thème Qt.
2. **Fusion des annonces** : `Esl::mergeAdvertisement()` fusionne les champs d'advertising et de scan response reçus séparément (nom, RSSI, UUIDs de services, service data, manufacturer data).
3. **Filtre « ESL uniquement » (`Esl::eslAdvertisement`)** — vrai si l'une des conditions suivantes est remplie :
   - Le nom correspond à `^(THX_|RNrelay_|Stellar(\b|_)|Polaris(\b|_)|213[FR]N(\b|_)|ESL[_ -]|ADAPT-)` (insensible à la casse), **OU**
   - Un des UUID de service annoncés est `0x1F10`, `0x221F`, `13187b10-eba9-a3ba-044e-83d3217d9a38` ou `RELAY_SERVICE_UUID`, **OU**
   - Le Service Data `0x181A` fait exactement **13 octets** et commence par les **6 octets de l'adresse MAC** de l'appareil (`eslServiceData`).
4. **Détection d'étiquette universelle (`Esl::universalAdvertisement`)** : Service Data `0x1F10` de **6 octets** : `55 4E 01 <model:0..9> <source:0..6> <flags:0..7>` (avec cohérence bit 0 = configuré, bit 2 = non configuré).
5. **Télémétrie passive en advertising (`Esl::advertisedBattery`)** : depuis les 13 octets de `0x181A` : octets `0..5` = MAC, `6..7` = température (int16 BE ×10, `0x8000` = inconnue), `8` = humidité (`0`), `9` = batterie %, `10..11` = batterie mV (uint16 BE), `12` = compteur.

**Identification du relais dans l'interface** : le nom `RNrelay_`, l'UUID de service Relay et les associations mémorisées ne sont que des indices de découverte. Ils ne donnent ni l'icône Relais ni le panneau Relais. `DeviceWorkspace` ne confirme le rôle qu'après la réponse GATT `E8` identifiant un firmware reconnu par `DeviceInfo::relayFirmware()` (`UNIV-relay-v4` ou `PRO213R-relay-*`). Une version E8 classique enlève l'icône et détruit le panneau Relais précédemment créé ; la mémoire des associations n'est pas supprimée.

### 7.2 Séquence de connexion, découverte GATT et reprises

*(Source : `bleclient.cpp` L82-L99, L384-L740).*

```text
connectDevice()
  ├─ Arrête le scan. Sur Windows, si un scan était actif : pause 150 ms (WinRT HCI)
  ├─ Crée QLowEnergyController::createCentral()
  ├─ Arme m_connectionTimeout = 60 000 ms
  ├─ connectToDevice()
  │    └─ En cas d'erreur ConnectionError / UnknownError AVANT découverte GATT :
  │       reprise automatique (max 2 fois) avec backoff 800 ms puis 1 800 ms
  ├─ [connected] : réarme m_connectionTimeout = 60 000 ms -> discoverServices()
  ├─ [discoveryFinished] : arrête m_connectionTimeout -> sélectionne les services présents
  │    Ordre : Control (0x1F10), Ota (0x221F), Display (13187B10-...), Temp (0x181A), Batt (0x180F)
  └─ Pour chaque service (séquentiellement, timeout m_setupTimeout = 30 s Windows / 10 s autre) :
       1. discoverDetails(SkipValueDiscovery)
       2. writeDescriptor(CCCD 0x2902, 01 00 pour Notify ou 02 00 pour Indicate)
       3. Si Temperature ou Battery et Read supporté : readCharacteristic()
  └─ [setupFinished] : passe à State::Listening -> lance queryInformation() (+ synchronizeTime() si activé)
```

### 7.3 Moteur de transport GATT (`BleTransport`)

*(Sources : `bletransport.h`, `bletransport.cpp`).*

C'est la pièce maîtresse de la fiabilité BLE :
- **Une seule requête en vol** (`m_current`), file d'attente FIFO de **64 requêtes max** (`m_queue.size() >= 64` → erreur).
- **Double confirmation obligatoire** : lorsqu'une commande attend une réponse (`!replyPrefix.isEmpty() || replyLength > 0`), `BleTransport` attend **à la fois** :
  1. l'acquittement ATT (`characteristicWritten` → `written()`, mettant `acknowledged = true`), **ET**
  2. la notification correspondante (`characteristicChanged` → `notification()`, vérifiant `startsWith(replyPrefix)` et `replyLength == 0 || size == replyLength`).
  **Peu importe l'ordre d'arrivée** : sur Windows/BLE, la notification arrive fréquemment *avant* le callback `characteristicWritten`.
- **Mode d'écriture** : toujours `QLowEnergyService::WriteWithResponse` (`bleclient.cpp` L811).
- **Taille utile max (`payloadLimit`)** : `std::clamp(mtu - 3, 20, 244)` (`bleclient.cpp` L541).
- **Timeouts et reprises** (`bletransport.h` L16-L19, `bletransport.cpp` L7-L25, L121-L138) :
  - `writeTimeoutMs` : **10 000 ms** par défaut (`20 000 ms` pour `E5 00` et OTA `06`, `50 000 ms` pour OTA `07`/`00`). Si expiré avant `acknowledged` : **pas de retry** (une écriture peut rester bloquée dans la pile Windows), appelle `resetRequests()` et émet `writeStalled()` (déconnexion forcée).
  - `replyTimeoutMs` : **15 000 ms** par défaut (`1 500 ms` pour les requêtes d'info initiales et `EE 00`, `2 500 ms` pour `ED`, `5 000 ms` pour `EE 01..05` et `EB`).
  - `writeError` (refus explicite ATT avant ACK) : si `retryable == true` (uniquement les écritures idempotentes à offset explicite : OTA `08`, OTA `01`, `E5 01`, `EB`), retente jusqu'à **3 fois** après **200 ms**.
  - `replayReplyTimeout` (`EB` adaptatif uniquement) : si ACK reçu mais notification perdue, rejoue jusqu'à **2 fois** avec le même numéro de séquence.

### 7.4 Séquence d'interrogation initiale (`queryInformation`)

Dès la connexion établie (`bleclient.cpp` L814-L850), ESL Monitor envoie dans l'ordre sur le canal **Control (`0x1F1F`)** (toutes avec `optionalReply = true`, `replyTimeoutMs = 1500 ms`) :
1. `E8` (version firmware — déclenche ensuite `EC AA <seq>` et `EF 00 <seq>` si `UNIV-all-*`)
2. `E2 AA` (température, réponse 2 octets sans préfixe)
3. `E2 AB` (modèle, largeur, hauteur, modèle sélectionné)
4. `E6 AA` (rafraîchissement rapide)
5. `E7 AA` (cadence horloge + sync)
6. `E1 AA` (scène active + mode d'affichage température)
7. `E3 AA` (LED automatique)
8. `E9 AA` (nombre d'images stockées + intervalle diaporama)
9. `EA AA` (limite et nom Bluetooth courant)
10. Puis `EC AA <seq>` (capacités/réglages température), `EF 00 <seq>` (capacités universelles), `E4 AA <seq>` (réglages LED RVB).
11. **Note** : le NFC (`EE 00`) n'est **jamais** sondé automatiquement à la connexion ; c'est une action explicite de l'utilisateur (`queryNfc()`).

### 7.5 Séquences des transferts complexes

- **OTA Moderne (`08`, lorsque `WRITE_WITHOUT_RSP` est annoncé dans les propriétés)** (`transfercontroller.cpp` L195-L337) :
  1. Vérification locale du `.bin` (`checkFirmware` : taille `<= 0x1FF00`, `KNLT`, `2BNK`, somme de banque `bankChecksum != 0`).
  2. Envoi des blocs `08 <offset:3 BE> <data>` (max `min(236, payloadLimit - 4)` octets, `retryable = true`).
  3. Vérification `06` → attend `07 <crc:2 BE>` (`writeTimeout = 20 s`, `replyTimeout = 15 s`).
  4. Installation `07 C0 01 CE ED <crc:2 BE>` → arme `m_rebootTimeout = 45 s`, attend la déconnexion distante (`linkClosed(remote == true)`). Si l'étiquette renvoie `07 02` (pile faible), `07 00 <crc>` (CRC erroné) ou `07 00` (invalide), annule avec erreur.
- **OTA Historique (`01`/`03`/`02`)** : efface les 32 secteurs (`01 <addr:4 BE>` de `0x20000` à `0x3F000`), remplit chaque page de 256 octets par `03 <data>` (**non retryable**), programme par `02 <addr:4 BE>`, puis `06` et `07`.
- **Upload d'images (`E5`)** (`transfercontroller.cpp` L360-L460) :
  1. `E5 00 <model> <count> <interval:2 LE>` → attend `E5 00 01` (ou `E5 00 00 01` si pile faible).
  2. Pour chaque image, plan `0` (noir) puis plan `1` (rouge) : envoie `E5 01 <imgIdx> <plane> <offset:2 LE> <data>` (`retryable = true`, les blocs entièrement `0xFF` peuvent être omis car la flash effacée vaut `0xFF`). Réponse `E5 01 00` uniquement en cas d'erreur.
  3. `E5 02 <crc32:4 LE>` → attend `E5 02 01` (ou `E5 02 00 02` si CRC incorrect).
- **Import historique Température (`ED v4`)** (`graphhistoryclient.cpp`, `graphhistory.cpp`) :
  1. `ED AA <seq>` → reçoit l'instantané 20 octets (`boot_id`, `snapshot_at`, `utc`, `slotCount = 265`).
  2. Boucle `ED 01 <seq> <cursor:2 LE> <snapshot_at:4 LE>` (jusqu'à `next == 0xFFFF`). Chaque page renvoie 0 à 2 mesures de 6 octets (`uptime:4 LE` + `temp_x10:2 LE`). Les lectures directes `ED 02 <seq>` peuvent s'intercaler entre les pages.
  3. À la fin d'un import complet réussi, trie les points par date et enregistre le checkpoint `(boot_id, max_uptime, version)`.
- **Lecture / Écriture NFC (`EE`)** (`nfcclient.cpp`) :
  - Lecture : `EE 00 <seq>` → boucle `EE 01` par tranches de 14 octets → vérification CRC-32 + UTF-8/URL.
  - Écriture : nouveau snapshot `EE 00` → `EE 02` (ouverture + CRC-32) → boucle `EE 03` par tranches de 15 octets (sautée si mode `BluetoothName`) → `EE 04` (commit flash) → pour Type 4, **relecture complète obligatoire (`EE 00` + `EE 01`)** comparée octet par octet avant confirmation.

---

## 8. Constantes, formats de trames, tables d'adresses et d'UUID

### 8.1 Table des Services et Caractéristiques GATT

*(Sources : `ble/gatt.c` L66-L213, `app_config.h` L23-L81, `bleclient.cpp` L551-L560).*

| Service | UUID Service | Caractéristique | UUID Caractéristique | Propriétés | Rôle |
|---|---|---|---|---|---|
| **GAP** | `0x1800` | Device Name | `0x2A00` | Read, Notify | Nom Bluetooth (1..17 o UTF-8) |
| **GATT** | `0x1801` | Service Changed | `0x2A05` | Indicate | Changement de table ATT |
| **Battery** | `0x180F` | Battery Level | `0x2A19` | Read, Notify | Niveau pile `0..100` % (`0xFF` = inconnu) |
| **Env. Sensing** | `0x181A` | Temperature | `0x2A1F` | Read, Notify | `int16` LE en 0,1 °C (`0x8000` = inconnu) |
| **OTA** | `0x221F` | OTA Control/Data | `0x331F` | Write, WriteNoRsp*, Notify | Mise à jour firmware double banque |
| **RxTx (Control)** | `0x1F10` | RxTx Command | `0x1F1F` | Write, Notify | Commandes de contrôle `B1`, `DD`–`EF` |
| **EPD_BLE (Display)** | `13187B10-EBA9-A3BA-044E-83D3217D9A38` | EPD Raw Data | `4B646063-6264-F3A7-8941-E65356EA82FE` | Write, Notify | Transfert d'image brute en RAM |

*\*`WriteNoRsp` sur `0x331F` sert uniquement d'indicateur de support de la commande `08` ; toujours écrire avec `WriteWithResponse`.*

### 8.2 Paquet d'Advertising (31 octets exacts, `ble/ble.c` L49-L64)

| Octets | Valeur / Champ | Description |
|---|---|---|
| `0..3` | `10 16 1A 18` | AD len=16, Service Data (`0x16`), UUID `0x181A` |
| `4..9` | `MAC[5..0]` | Adresse MAC publique en ordre inversé (MSB en premier) |
| `10..11` | `temp_x10` (int16 **BE**) | Température ×10 (`0x8000` = inconnue) |
| `12` | `0x00` | Humidité (non utilisée) |
| `13` | `batt_pct` | Pile `0..100` % (`0xFF` = inconnue) |
| `14..15` | `batt_mv` (uint16 **BE**) | Tension pile en mV (`0x0000` = inconnue) |
| `16` | `counter` | Compteur incrémenté à chaque publication |
| `17..20` | `03 03 10 1F` | AD len=3, Complete 16-bit UUIDs (`0x03`), `0x1F10` |
| `21..30` | `09 16 10 1F 55 4E 01 <model> <src> <flags>` | AD len=9, Service Data `0x1F10`, `'U','N'`, proto `1`, modèle, source, drapeaux (`bit0`=configuré, `bit1`=banque préc. valide, `bit2`=à configurer) |

### 8.3 Référence complète des commandes BLE

#### Canal Control (`0x1F1F`) — `rxtx_commands.c`

| Opcode | Requête (octets) | Réponse (Notification sur `0x1F1F`) | Détails / Statuts |
|---|---|---|---|
| **`B1`** | `B1 <pattern>` | *(aucune)* | Remplit le plan noir avec `<pattern>` et rafraîchit. |
| **`DD`** | `DD <legacy:9> <utc:4 LE> <ms:2 LE> <offMin:2 LE> <cnt:1> [<at:4 LE><off:2 LE>]×cnt` | *(aucune)* | Synchro heure UTC + fuseau horaire (min 19 octets, `ms <= 999`). |
| **`DE`** | `DE` | *(aucune)* | Réinitialise les réglages par défaut (refusé si occupé ou pile faible). |
| **`DF`** | `DF` | *(aucune)* | Sauvegarde immédiate en flash `SET2`. |
| **`E0`** | `E0 <model:0..9>` | `E0 <model> <status>` | `00` = autodétection sûre, `01..09` = sélection explicite. Statut : `1`=OK, `0`=invalide, `2`=occupé, `3`=pile faible, `4`=échec flash, `5`=ambigu. |
| **`E1`** | `E1 AA` | `E1 AA <scene> <tempMode>` | Interroge la scène (`0..4`) et le mode température (`0`=graph, `1`=thermo). |
| **`E1`** | `E1 <scene> [<tempMode>]` | `E1 <scene> <status> <tempMode>` | Change et persiste la scène. Statut : `1`=OK, `0`=invalide, `2`=occupé/non config, `3`=pile faible, `4`=échec flash. |
| **`E2`** | `E2 AA` | `<temp_x10:2 LE>` | Température actuelle (sans préfixe !). |
| **`E2`** | `E2 AB` | `E2 AB <model> <W:2 LE> <H:2 LE> <selModel>` | Géométrie et modèle actif/sélectionné. |
| **`E2`** | `E2 <autre>` | *(aucune)* | Force un redessin complet de la scène. |
| **`E3`** | `E3 AA` / `E3 <00\|01>` | `E3 AA <en>` (pour `AA`) | Interroge ou active/désactive le clignotement automatique LED. |
| **`E4`** | `E4 <00\|01>` | *(aucune)* | Arrête / démarre l'arc-en-ciel hérité. |
| **`E4`** | `E4 AA <seq>` / `E4 02 <seq> 01 <mode> <R> <G> <B> <lum> <onMs:2> <offMs:2> <cycMs:2> <durMs:4>` | `E4 <op> <seq> 01 01 <mode> <R> <G> <B> <lum> <on:2> <off:2> <cyc:2> <dur:4>` (20 o) | Protocole LED RVB v1 (`ledprotocol.cpp`). Modes : `0`=Off, `1`=Solid, `2`=Blink, `3`=Rainbow, `4`=RainbowBlink, `5`=Auto. |
| **`E5`** | `E5 00 <model> <cnt> <intv:2 LE>` | `E5 00 01` (ou `E5 00 00 [01]`) | Débute upload images (`01` en octet 3 = pile faible). Passe intervalle BLE à `6` (7,5 ms). |
| **`E5`** | `E5 01 <imgIdx> <plane> <off:2 LE> <data>` | `E5 01 00` *(uniquement si erreur)* | Écrit un bloc d'image (`plane`: `0`=noir, `1`=rouge). |
| **`E5`** | `E5 02 [<crc32:4 LE>]` | `E5 02 01` (ou `E5 02 00 [02]`) | Commit images (`02` en octet 3 = CRC incorrect). Remet intervalle BLE à `200` (250 ms). |
| **`E5`** | `E5 03` | `E5 03 01` | Efface toutes les images et revient au Dashboard. |
| **`E6`** | `E6 AA` / `E6 <00\|01>` | `E6 <enabled> <supported>` | Active/interroge le rafraîchissement rapide (sans nettoyage complet tous les 10 partiels). |
| **`E7`** | `E7 AA` / `E7 <min:1..60> <sync:0..1>` | `E7 <min> <sync>` | Règle/interroge la cadence d'horloge et l'anticipation `clock_sync`. |
| **`E8`** | `E8` | `E8 <ASCII max 19 car.>` | Version du firmware (ex. `UNIV-all-v4`, `UNIV-all-v8`, `PRO213R-nfc-t4-v8`). |
| **`E9`** | `E9 AA` / `E9 01 <intv:2 LE>` | `E9 AA <count> <intv:2 LE>` | Interroge le nombre d'images / change l'intervalle de diaporama (en secondes, `0` = 60 s). |
| **`EA`** | `EA AA` / `EA 00` / `EA 01 <UTF-8>` | `EA AA <17> <name>` / `EA <sub:0..1> 01 <name>` | Lit, réinitialise ou écrit le nom Bluetooth. Erreurs (3 o) : `00`=invalide, `02`=pile faible, `03`=échec flash. |
| **`EC`** | `EC AA <seq>` | `EC AA <seq> 08 FF <cfg:14> <var\|(clock<<7)>` (20 o) | Capacités/réglages Température `EC v8` (`variant = 3`). Voir détail des 14 octets ci-dessous. |
| **`EC`** | `EC 01 <seq> 08 <cfg:14>` (18 o) | `EC 01 <seq> 01 08 <cfg:14>` (19 o) | Enregistre les réglages Température. Erreurs (4 o) : `0`=invalide, `2`=pile faible, `3`=flash, `4`=proto, `5`=occupé. |
| **`ED`** | `ED AA <seq>` | `ED AA <seq> 04 <boot:4><snap:4><utc:4><265:2> 00 01` (20 o) | Ouvre un instantané historique `ED v4`. Erreur 4 o : `ED AA <seq> 04`. |
| **`ED`** | `ED 01 <seq> <cur:2 LE> <snap:4 LE>` | `ED 01 <seq> <cur:2><next:2><cnt:1>[<up:4><t:2>]×cnt` | Lit une page (`cnt` = 0..2, `next = 0xFFFF` à la fin). |
| **`ED`** | `ED 02 <seq>` | `ED 02 <seq> 04 <boot:4><up:4><utc:4><t:2><age:2>` (20 o) | Dernière mesure en direct. |
| **`EE`** | `EE 00..05`, `EE 08`, `EE 09` | Voir Section 6.5 | Commandes NFC Type 4 (`EE v2`). Statuts : `0`=invalide, `1`=OK, `2`=absent, `3`=non supporté, `4`=verrouillé, `5`=pile faible, `6`=erreur I²C/radio, `7`=vérif, `8`=occupé, `9`=transaction. |
| **`EF`** | `EF <00\|01> <seq>` / `EF 02 <seq> <model>` | 20 o (`EF <op><seq><st> 01 1F <mod><src><W:2><H:2><cand><fam><rsn> 01 09 <orig><flg> 00`) | Capacités universelles (`00`), relance autodétection (`01`), indice Monitor (`02`). |

**Encodage des 14 octets `universal_temperature_config_t` (`domain/universal_temperature.c` L28-L39)** :
- Octet `0` (drapeaux) : `bit0`=`display_mode` (`0` graph, `1` thermo), `bit1`=`display_enabled`, `bit2`=`graph.axis` (`0` relatif, `1` heure), `bit3`=`graph.smooth`, `bit4`=`refresh_on_change`, `bit5`=`record_on_change`, `bits 6..7`=`retention_mode` (`0` jamais, `1` périodique, `2` glissante).
- Octet `1` : index de fenêtre `0..6` → `{15, 30, 60, 120, 360, 720, 1440}` min.
- Octets `2..5` : `sample_seconds` (`uint32` LE, `5..86400`).
- Octets `6..9` : cadence écran active (`uint32` LE : `thermometer_refresh_seconds` `60..86400` ou `graph.refresh_seconds` dans `{30, 60, 120, 300, 600}`).
- Octets `10..11` : `graph.full_seconds` (`uint16` LE dans `{300, 600, 900, 1800, 3600}`).
- Octets `12..13` : `graph.retention_minutes` (`uint16` LE, `0` si jamais, sinon `1..43200`).

#### Canal Display (`4B646063-...`) — `epd_service.c`

| Opcode | Requête | Réponse | Effet |
|---|---|---|---|
| `00` | `00 <fill>` | *(aucune)* | Fige la scène (`screen_hold_frame`), remplit les 2 plans avec `<fill>`, passe intervalle BLE à `40` (50 ms). |
| `01` | `01 [<full:0\|1>]` | *(aucune)* | Remet intervalle BLE à `200` (250 ms) et rafraîchit (`full` par défaut = `1`). |
| `03` | `03 <plane:FF=noir> <off:2 BE> <data>` | `<len:2 BE>` (ou `00 00`) | Écrit dans `black_plane` (`0xFF`) ou `red_plane` (autre) à l'offset big-endian. |

#### Canal OTA (`0x331F`) — `ota_service.c`

| Opcode | Requête | Réponse | Effet |
|---|---|---|---|
| `00` | `00` | *(reboot)* | Redémarrage logiciel immédiat (`REG_ADDR8(0x6F) = 0x20`). |
| `01` | `01 <addr:4 BE>` | Écho de la requête | Efface le secteur 4 Kio dans la banque libre (`addr` dans `0x20000..0x3FEFF`). |
| `02` | `02 <addr:4 BE>` | *(aucune)* | Programme le tampon 256 o (retient l'octet `0x08` = `image_flag`). |
| `03` | `03 <data>` | *(aucune)* | Ajoute au tampon 256 o (non idempotent). |
| `04` / `05` | `04 <addr:4 BE>` / `05 <off:4 BE>` | 20 octets | Relit 20 octets de flash / du tampon page. |
| `06` | `06` | `07 <sum:2 BE>` | Efface les secteurs non atteints et renvoie la somme 16 bits de la banque libre. |
| `07` | `07 C0 01 CE ED <sum:2 BE>` | *(reboot)* ou `07 00`/`07 02`/`07 00 <sum:2>` | Vérifie pile + somme, écrit `0x4B` sur la nouvelle banque, efface `0x4B` sur l'ancienne, redémarre. |
| `08` | `08 <off:3 BE> <data>` | *(aucune)* | Efface paresseusement les secteurs touchés et programme directement à `<off>` (gère le découpage de page 256 o et retient `image_flag`). |

### 8.4 Table des registres NFC Fudan (`FM11NT082C` / `FM11NC08`)

*(Source : `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/nfc_type4_radio.c` L21-L30, L143-L163).*

| Adresse I²C (16 bits) | Nom | Rôle |
|---|---|---|
| `0x0390..0x0393` | EEPROM Config usine (NT082C) | `cfg[0..3]`, checksum XOR = `0xFF`, `(cfg[0]&1)==1`, `(cfg[1]&0x0C)==0` |
| `0x03A0..0x03A3` | ATQA / SAK (NC08) | `id[0..1]` = `44 00` ou `00 44`, `id[2]` = `04`, `id[3]` = `20` |
| `0x03B0..0x03B1` | ATS (TL, T0) | `2 <= ats[0] <= 20`, `(ats[1] & 0x0F) <= 8` |
| `0x03BC..0x03BF` | ATQA / SAK (NT082C) | `id[0..1]` = `44 00` ou `00 44`, `id[3]` = `20` |
| `0xFFE0` | `USER_CFG0` | Bit `0x10` = maintien registres volatils après `CSN=1` |
| `0xFFE1` | `USER_CFG1` | Configuration live (comparé à `factory_cfg1 & 0xFC`) |
| `0xFFE2` | `USER_CFG2` | Bits `0..3` = sleep (`>= 8`), bit `0x10` = arbitrage FCFS + IRQ open-drain |
| `0xFFE6` | `RF_CONTROL` | Écrire `0xCC` (`RF_ENABLE`) pour activer la radio RF |
| `0xFFE7` | `CHIP_STATUS` | Bit 0 = erreur checksum usine (doit être `0`) |
| `0xFFF0` | `FIFO` | Tampon RX/TX de 32 octets (`NFC_TYPE4_FIFO_SIZE`) |
| `0xFFF1` | `FIFO_CLEAR` | Écrire `0xFF` pour vider le FIFO |
| `0xFFF2` | `FIFO_COUNT` | Nombre d'octets reçus (masquer `& 0x3F` sur NT082C) |
| `0xFFF4` | `TX_ENABLE` | Écrire `0x55` pour déclencher l'émission RF |
| `0xFFF6` | `RATS` | Bits `7..4` = FSDI lecteur (`0→16`, `1→24`, sinon `32`) |
| `0xFFF7..0xFFF9` | `MAIN_IRQ`, `FIFO_IRQ`, `AUX_IRQ` | **Clear-on-read** (lire les 3 ensemble). `IRQ_RX_DONE=0x10`, `IRQ_ACTIVE=0x40`, `IRQ_FIFO=0x02`, `IRQ_AUX=0x01`, `FIFO_OVERFLOW=0x04`, `AUX_RX_ERRORS=0x38`. |
| `0xFFFA..0xFFFC` | `MAIN_IRQ_MASK`, `FIFO_IRQ_MASK`, `AUX_IRQ_MASK` | `0` = démasqué, `1` = masqué. Seul `IRQ_RX_DONE` est à `0`. |

---

## 9. Pas-à-pas de reconstruction

Pour coder un firmware ESL fiable de zéro, suivez **strictement cet ordre incrémental** en validant chaque étape avant de passer à la suivante :

### Étape 1 — Squelette de démarrage, horloge et watchdog
- **À coder** : `sections.h`, `app_config.h`, `infrastructure/wall_clock.c`, `infrastructure/uart.c`, `main.c` minimal (`cpu_wakeup_init`, 24 MHz, watchdog 8 s, `while(1) { wd_clear(); wall_clock_tick(); }`).
- **Test** : compiler en TC32 (`--compile-only`), vérifier l'en-tête `KNLT` à `+0x08` et `2BNK` à `+0x1C`, flasher par SWS, observer `--- Booting normal---` sur UART `PB1`.
- **Critère de réussite** : aucun reboot watchdog pendant > 30 s ; `uptime_seconds` s'incrémente à 1 Hz exact.

### Étape 2 — Pile BLE minimale, table GATT et OTA double banque
- **À coder** : `domain/firmware_image.c`, `domain/device_name.c`, `ble/gatt.c`, `ble/ble.c`, `ble/ota_service.c`, `ble/rxtx_commands.c` (uniquement `E8` au début).
- **Test** : scanner depuis ESL Monitor ; vérifier la détection par `eslAdvertisement()`, se connecter, vérifier `E8`, effectuer un premier OTA de bout en bout (banque 0 → banque 1 → banque 0).
- **Critère de réussite** : connexion sans timeout, version `E8` affichée, bascule OTA validée sans câble USB.

### Étape 3 — Câblage multi-cartes, sécurité pile et stockage `SET2`
- **À coder** : `domain/battery.c`, `domain/crc32.c`, `domain/settings_log.c`, `domain/panel.c`, `domain/model_detection.c`, `infrastructure/board.c`, `infrastructure/battery.c`, `infrastructure/storage/settings_flash.c`, `application/power.c`, `application/device_settings.c`, `application/auto_model.c`.
- **Test** : tests hôtes (`-DHOST_BUILD`) sur `settings_log` (60 slots + wrap + coupure simulée), `battery` (hystérésis 2200/2300 mV, seuil flash 2400 mV) et `model_detection`. Sur étiquette : tester `E0`, `EF`, `EA` et vérifier la persistance après coupure de pile.
- **Critère de réussite** : en modèle `0`, aucun GPIO dalle/LED/ADC n'est piloté ; les réglages survivent au redémarrage.

### Étape 4 — Pilotes EPD, canevas, politique de rafraîchissement et scènes classiques
- **À coder** : `domain/epd_canvas.c`, `domain/epd_scenes.c`, `domain/refresh_policy.c`, `domain/calendar.c`, `domain/time_zone.c`, `domain/clock_schedule.c`, `domain/slideshow.c`, `infrastructure/epd/*`, `infrastructure/storage/image_store.c`, `application/display.c`, `application/screen.c`, `application/image_upload.c`, `ble/epd_service.c`.
- **Test** : tests hôtes avec génération d'aperçus PBM (`EPD_CANVAS_COUNT_CLIPPED` = 0 pixel hors cadre) sur les 4 géométries. Sur étiquette : tester `DD`, `E1`, `E2`, `E5` (upload + CRC-32), `epd_service` (`00/03/01`) et vérifier le retour en veille après `BUSY`.
- **Critère de réussite** : aucun blocage si `BUSY` ne tombe jamais (timeout 60 s), aucune coupure BLE pendant un rafraîchissement, `retained_bytes <= 32768`.

### Étape 5 — Moteur Température (`EC v8`) et Historique RAM (`ED v4`)
- **À coder** : `domain/graph_config.c`, `domain/graph_retention.c`, `domain/temperature_graph.c`, `domain/universal_temperature.c`, `application/universal_temperature.c`.
- **Test** : tests hôtes (courbe continue > 1 h, lacunes sur échec capteur, `record_on_change`, export paginé `ED v4` de 265 emplacements, expiration 5 s / 60 s). Sur étiquette : lire l'historique depuis ESL Monitor.
- **Critère de réussite** : tracé continu sans artefact, export `ED v4` complet vérifié par `graphhistory.cpp`, consommation RAM de rétention toujours `< 32 768` octets.

### Étape 6 — Module NFC Type 4 (source NFC V8)
- **À coder** : `infrastructure/i2c.c`, `infrastructure/nfc.c`, `infrastructure/nfc_type4_radio.c`, `infrastructure/storage/nfc_content_flash.c`, `domain/nfc_text.c`, `domain/nfc_type4.c`, `application/nfc_type4_tag.c`, `ble/nfc_service.c`.
- **Test** : tests hôtes ISO-DEP (I-block, chaînage, R-ACK, S-DESELECT, CRC-A, APDU `SELECT`/`READ BINARY`) et journal flash 3 passes. Sur étiquette 213R-N : vérifier `EE 08` (`state = 4 LISTENING`), `EE 09` (`stage = 7 INIT_READY`), lire le tag avec un smartphone Android, puis écrire un texte et une URL via `EE v2` depuis ESL Monitor.
- **Critère de réussite** : lecture smartphone fiable sans réveil BLE préalable, écriture BLE confirmée par relecture, aucun blocage si la puce NFC est absente.

---

## 10. Pièges connus, gestion d'erreurs et fiabilité

1. **Dépassement de la RAM de rétention (32 Kio stricts)** :
   - Toute variable globale marquée `RAM` va dans les 32 Kio retenus. `UNIVERSEL_v4.bin` est déjà à **32 204 / 32 768 octets** !
   - **Règle** : ne jamais mettre `red_plane` (5 Kio) ou les tampons OTA (`ramd_to_flash_temp_buffer`) en `RAM` ; compiler `main.o` et `rxtx_commands.o` avec `-Os` ; vérifier systématiquement la taille de rétention après chaque build.
2. **Perte des abonnements GATT et du plan rouge en `DEEPSLEEP_RETENTION_CONN`** :
   - Les CCCD GATT et `red_plane` ne sont pas en RAM de rétention. En connexion BLE, **ne jamais activer `DEEPSLEEP_RETENTION_CONN`** dans le firmware universel (`ble.c` L192-L193).
3. **Conflit GPIO LED / `EPD_CS` entre Stellar et Polaris** :
   - `PD2` et `PB4` sont inversés entre `board_stellar` et `board_polaris230`. Toujours appeler `status_light_off()` et désactiver les sorties avant de changer `board` (`board.c` L81-L94).
4. **Sonde aveugle sur carte inconnue ou `PB7` partagé (ADC / `EPD_DC`)** :
   - Ne jamais lire l'ADC pendant un rafraîchissement (`power.c` L14-L18) ni avant que le profil soit confirmé (`board_is_configured()`).
5. **Écriture flash sur pile faible ou pendant un échange RF NFC** :
   - Toujours vérifier `power_flash_write_allowed()` (`>= 2400 mV`) et `!nfc_service_rf_busy()` avant toute écriture flash. Une coupure en cours d'effacement corrompt le secteur.
6. **Écriture flash dans un callback ATT** :
   - Pour NFC (`EE 04`), ne pas bloquer le callback ATT : passer par `nfc_tag_poll()` dans `main_loop()`. Pour OTA (`08`), le découpage de page 256 octets est obligatoire car un `flash_write_page` qui franchit une frontière `0x100` **boucle au début de la même page** (`ota_service.c` L144-L154).
7. **Timeout `BUSY` de l'écran et boucle infinie de redessin** :
   - Après 60 s sans `BUSY` idle, mettre la dalle en sommeil et oublier l'état `refresh_policy`, **mais ne pas relancer immédiatement un redraw** (`display.c` L470-L478).
8. **Course entre Notification BLE et ACK ATT (Windows / Qt)** :
   - Côté client, une notification arrive souvent *avant* `characteristicWritten`. `BleTransport` doit attendre les deux événements indépendamment. En cas de timeout d'écriture (`writeTimeoutMs`), ne **jamais** rejouer sur la même connexion : déconnecter et repartir sur un lien neuf (`bletransport.cpp` L10-L15).
9. **Timing I²C NFC et `NFC_CS` (`PC6`)** :
   - Toujours relâcher `NFC_CS = 1` après chaque transaction I²C (sinon la puce ne répond plus en RF). Respecter le délai de stabilisation `>= 250 µs` sur FM11NT082C après `NFC_CS = 0`, et ne jamais utiliser les fonctions I²C bloquantes du SDK (`i2c.c` L34-L42).
10. **Watchdog 8 s (`WATCHDOG_MS = 8000`)** :
    - `wd_clear()` est appelé à chaque tour de `main_loop()`. Les effacements flash du SDK (`flash.c`) rafraîchissent le watchdog, et `copy_to_bank_0_and_reboot()` l'arrête explicitement (`wd_stop()`, `ota_service.c` L300) avant d'écraser la banque 0.
11. **Bug de génération de tables de saut (`switch`) de `tc32-elf-gcc` sous `-Os`** :
    - Sous `-Os`, `tc32-elf-gcc` émet des tables de saut compressées (1 ou 2 octets par entrée en `.text`) pour les `switch` denses, tout en conservant un dispatch 32 bits (`tshftls r3, r3, #2; tloadr r3, [r2, r3]; tmov pc, r3`) : le moindre appel plante immédiatement le CPU et coupe le BLE.
    - **Règle** : compiler avec **`-O2`** (et `-fno-jump-tables` pour les firmwares critiques) ; ne jamais appliquer `-Os` à un fichier contenant un `switch` dense, et auditer les `tmov pc,` dans le `.lst`.

---

## 11. Annexe : extraits de code de référence et renvois aux sources

### 11.1 Boucle principale et choix du mode de veille (UNIV)

*Source : `SOURCES/FirmwareUniverselTemperature/Firmware/src/main.c`, fonction `main_loop()` (L102-L171).*

```c
_attribute_ram_code_ static void main_loop(void)
{
    uint8_t connected, opening;
    uint8_t nfc_exchange, irq_state, suspend_mask = SUSPEND_ADV | SUSPEND_CONN;

    wd_clear();                     // Réarme le watchdog 8 s
    blt_sdk_main_loop();            // Pile BLE Telink + callbacks ATT
    wall_clock_tick();              // Avance uptime_seconds et utc_seconds

    opening = ble_is_opening();     // Fenêtre 4 s post-connexion pour découverte GATT
    nfc_exchange = nfc_service_poll(opening);
    if (opening) return;
    if (nfc_exchange || nfc_type2_tag_busy()) goto awake;

    connected = ble_is_connected();
    universal_temperature_sample(connected);
    if (nfc_service_rf_busy() || ble_is_opening()) goto awake;
    screen_update(connected, ble_device_name());
    if (display_is_configured()) status_led_update(connected);
    if (!connected && !display_is_refreshing())
        device_settings_save_if_changed();

    if (display_poll()) {           // Rafraîchissement en cours : veille légère + réveil BUSY
        uint8_t model = display_panel()->model;
        if (busy_wakeup_model != model) {
            epd_panel_wake_on_idle(model);
            busy_wakeup_model = model;
        }
    } else {
        if (busy_wakeup_model != PANEL_MODEL_AUTO) {
            epd_panel_wake_on_idle_off();
            busy_wakeup_model = PANEL_MODEL_AUTO;
        }
        if (!nfc_type4_radio_listening() && display_panel()->model != PANEL_MODEL_POLARIS230)
            suspend_mask |= DEEPSLEEP_RETENTION_ADV;
    }
    bls_pm_setSuspendMask(suspend_mask);
    return;
awake:
    bls_pm_setSuspendMask(0);
}
```

### 11.2 Transaction I²C bornée et service IRQ NFC Type 4 (NFC V8)

*Source : `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/nfc_type4_radio.c`, fonction `service_irq()` (L326-L355).*

```c
static uint8_t service_irq(const char *name, const nfc_type4_content_t *content, uint32_t now)
{
    uint8_t irq[3], count, rats, reply, frame[NFC_TYPE4_FIFO_SIZE];
    // Lecture groupée des 3 registres IRQ (clear-on-read)
    if (!read_bytes(MAIN_IRQ, irq, sizeof(irq))) return 0;
    last_irq = irq[0];
    if ((irq[0] & IRQ_ACTIVE) || (saw_frame && (uint32_t)(now - last_frame_at) > 700))
        nfc_type4_reset(&tag);
    if (!(irq[0] & IRQ_RX_DONE)) return 1;
    if (!read_bytes(FIFO_COUNT, &count, 1)) return 0;
    if (profile == PROFILE_NT082C) count &= FIFO_COUNT_BITS;
    if (((irq[0] & IRQ_FIFO) && (irq[1] & FIFO_OVERFLOW)) ||
        ((irq[0] & IRQ_AUX) && (irq[2] & AUX_RX_ERRORS)) || count < 3 || count > sizeof(frame)) {
        ++discarded;
        return write_channel(FIFO_CLEAR, 0xff);
    }
    if (!read_bytes(FIFO, frame, count)) return 0;
    if (!nfc_type4_has_crc(frame, count)) { ++discarded; return 1; }
    ++received; saw_frame = 1; last_frame_at = now;
    if (!read_bytes(RATS, &rats, 1)) return 0;
    rats >>= 4;
    reply = nfc_type4_exchange(&tag, name, content, frame, count - 2,
                               rats == 0 ? 16 : rats == 1 ? 24 : 32);
    if (!reply) return 1;
    if (!write_bytes(FIFO, tag.frame, reply) || !write_channel(TX_ENABLE, 0x55)) return 0;
    ++answered;
    return 1;
}
```

### 11.3 Synchronisation ACK ATT + Notification (ESL Monitor)

*Source : `SOURCES/TemperatureESL/bletransport.cpp`, fonctions `written()` et `notification()` (L94-L119).*

```cpp
void BleTransport::written(Esl::Channel channel, const QByteArray &data)
{
    if (!m_current || m_current->request.channel != channel || m_current->request.data != data
        || m_current->acknowledged)
        return;
    m_current->acknowledged = true;
    if (!expectsReply() || m_current->reply)
        complete();
    else
        m_timeout.start(m_current->request.replyTimeoutMs);
}

void BleTransport::notification(Esl::Channel channel, const QByteArray &data)
{
    if (m_current && m_current->request.channel == channel && expectsReply()) {
        const auto &request = m_current->request;
        if (data.startsWith(request.replyPrefix)
            && (request.replyLength == 0 || data.size() == request.replyLength)) {
            m_current->reply = data;
            if (m_current->acknowledged)
                complete();
        }
    }
    emit received(channel, data);
}
```

### 11.4 Index des fichiers sources et fonctions clés

| Domaine | Fichier source | Fonctions / Symboles clés |
|---|---|---|
| **Boot & Boucle (UNIV)** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/main.c` | `main()`, `init_normal()`, `init_after_deep_retention()`, `main_loop()`, `irq_handler()` |
| **Brochage & Cartes** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/infrastructure/board.c` | `board_stellar`, `board_hanshow_v2`, `board_polaris230`, `board_select_for_panel()`, `board_is_configured()` |
| **Affichage & Dalles** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/application/display.c` | `display_init()`, `display_refresh_if_changed()`, `display_poll()`, `display_read_temperature()` |
| **Pilotes EPD & SPI** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/infrastructure/epd/epd_panel.c`, `epd_spi.c` | `epd_panel_refresh()`, `epd_panel_is_idle()`, `epd_panel_sleep()`, `EPD_SPI_Write()`, `EPD_ReadTemperature()` |
| **Scènes & Canevas** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/application/screen.c`, `domain/epd_canvas.h`, `domain/refresh_policy.c` | `screen_update()`, `update_clock_scene()`, `refresh_policy_decide()` |
| **Température & `ED v4`** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/application/universal_temperature.c`, `domain/universal_temperature.c`, `domain/temperature_graph.h` | `universal_temperature_sample()`, `universal_temperature_screen()`, `universal_temperature_command()`, `universal_temperature_history_command()` |
| **Stockage Flash** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/infrastructure/storage/settings_flash.c`, `image_store.c` | `settings_storage_load()`, `settings_storage_save()`, `image_store_init()` |
| **Pile BLE & OTA (UNIV)** | `SOURCES/FirmwareUniverselTemperature/Firmware/src/ble/ble.c`, `gatt.c`, `rxtx_commands.c`, `epd_service.c`, `ota_service.c` | `ble_init()`, `rxtx_commands_write()`, `epd_service_write()`, `ota_service_write()`, `switch_bank_and_reboot()` |
| **NFC Radio & I²C (V8)** | `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/i2c.c`, `nfc.c`, `nfc_type4_radio.c` | `i2c_memory_read_trace()`, `recognize_profile()`, `arm_nt082c()`, `arm_nc08()`, `service_irq()`, `nfc_type4_radio_poll()` |
| **NFC ISO-DEP / NDEF (V8)** | `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/domain/nfc_type4.c`, `nfc_text.c` | `nfc_type4_exchange()`, `process_apdu()`, `nfc_type4_has_crc()`, `nfc_text_encode()` |
| **NFC Flash & `EE` (V8)** | `SOURCES/stellar-L3N-etag-213R-NFC/Firmware/src/infrastructure/storage/nfc_content_flash.c`, `application/nfc_type4_tag.c`, `ble/nfc_service.c` | `nfc_content_storage_save()`, `nfc_tag_poll()`, `nfc_service_write()`, `nfc_service_poll()` |
| **BLE Client (Monitor)** | `SOURCES/TemperatureESL/esladvertisement.cpp`, `bleclient.cpp`, `bletransport.cpp` | `Esl::eslAdvertisement()`, `BleClient::startControllerConnect()`, `BleClient::queryInformation()`, `BleTransport::send()`, `written()`, `notification()` |
| **Protocoles (Monitor)** | `SOURCES/TemperatureESL/eslprotocol.cpp`, `transfercontroller.cpp`, `nfcclient.cpp`, `graphhistoryclient.cpp`, `ledprotocol.cpp`, `serialflasher.cpp` | `applyControlReply()`, `startFirmware()`, `startImages()`, `configureNfc()`, `queryGraphHistory()`, `encodeSws()` |

## 12. Variante BLE-only (`SOURCES/FirmwareBleOnly`)

Variante minimale pour les 4 familles : **uniquement BLE (GATT de contrôle + OTA)**, sans dalle, NFC, LED, température, I²C, UART ni ADC.

- **Source** : `SOURCES/FirmwareBleOnly/Firmware/` (`main.c`, `ble/ble.c`, `ble/gatt.c`, `ble/rxtx_commands.c`, `ble/ota_service.c`, `domain/device_name.*`, `domain/firmware_image.*`). Version `UNIV-all-v9` (préfixe `UNIV-all-` donc le Monitor envoie `EC AA`/`EF 00`).
- **Effacement au démarrage** : `erase_previous_flash()` dans `main.c` efface l'ancienne banque firmware (celle qui n'est **pas** active : `0x20000–0x3FFFF` si la banque 0 porte `0x4B` à `+0x08`, sinon `0x00000–0x1FFFF`), le stockage d'images `0x40000–0x75FFF` et les secteurs de données `0x78000–0x7FFFF` (appairage, SET2, réservé, NFC). Les secteurs MAC `0x76000` et calibration RF `0x77000` ainsi que la banque firmware active ne sont **jamais** effacés. L'effacement n'a lieu qu'au démarrage à froid (pas au réveil deep-retention).
- **GATT** : GAP, GATT, batterie (`0xFF`), température `0x181A` (`0x8000` inconnu), OTA `0x221F`/`0x331F`, contrôle `0x1F10`/`0x1F1F`. Pas de service EPD. Advertising : `model=0`, `source=0`, `flags=4` (BLE-only). Nom par défaut `THX_<3 derniers octets MAC>` ; `EA 01` renomme en RAM uniquement.
- **Réponses de contrôle** : `E8` version, `EC AA` config par défaut `EC v8` (variante 3, 20 octets), `ED` refus court `ED AA seq 04`, `EF 00` rapport 20 octets statut 1 / flags 4, `E4 AA` instantané LED 20 octets (jamais piloté), `E4 02` mémorisé en RAM, `E5` en échec, `E6`/`E7`/`E1`/`E3` valeurs par défaut, `E0` refus, `DE`/`DF`/`DD`/`B1` sans effet.
- **OTA** : même protocole double banque que UNIV (`ota_service.c`), sans contrôle de batterie ni d'affichage.
- **Compilation** : `python SOURCES\FirmwareBleOnly\tools\build.py` (sans tests ni publication) produit `SOURCES/FirmwareBleOnly/Firmware/BLEONLY_v9.bin` (vérifie CRC, `KNLT` et `2BNK`).

## 13. ESL Monitor Lite native — Android

- **Version 4.5.0** (`versionCode = 40500`) : lit les capacités et la configuration `EC v8` comme Monitor Desktop, reconnaît Graphique/Thermomètre uniquement sur la variante universelle température confirmée (V8, capacités `0xff`, variante 3 et géométrie connue), puis confirme le choix `E1`. Le panneau latéral **Graphique / Thermomètre** permet de régler la fenêtre visible (15 min à 24 h), la cadence d’écran (30 s à 10 min) et la cadence de mesure (5 s à 24 h), avec écriture et confirmation BLE `EC 01`. Les scènes classiques restent indépendantes d’une géométrie `E2 AB` complète. Compilation release/debug/instrumentation et tests instrumentés à effectuer ; aucune validation matérielle revendiquée.

- **Source** : `SOURCES/ESLMonitorNative/` (`MainActivity.java`, `BleLink.java`, `Transfer.java`, `Protocol.java`, `NfcScannerActivity.java`). Cette application Android native partage les protocoles ESL Monitor documentés dans la section 7, sans Qt ni JNI. L’archive distribuée avec la 4.5.0 contient les sources Java et tests Android.
- **Version 4.5.0** (`versionCode = 40500`) : première publication native des scènes Graphique/Thermomètre et de leurs réglages `EC 01`. Elle conserve `applicationId = fr.esl.monitor.lite.nfc.v4` et la signature historique. La version source actuelle est 4.5.1 (voir ci-dessous).
- **Version source actuelle** : 4.6.0 (`versionCode = 40600`), ajoutant un panneau **Détection / Ping** (`ProximityFinder.java`) avec sa propre icône radar dans la barre latérale : suivi RSSI rapide (lecture `readRemoteRssi()` ~5/s en mode connecté ou scan BLE faible latence hors connexion), jauge radar animée avec onde de ping, affichage en direct en dBm et estimation de distance calibrée pour le contact autour de `−15 dBm` (`< 10 cm` au contact, `~1,0 m` à `−59 dBm`), ainsi qu’un bip sonore synthétisé dont la fréquence (`440 Hz` → `1760 Hz`) et la cadence (`45 BPM` → `320 BPM`) augmentent à l’approche, avec pic signal, bouton muet et sélecteur d’étiquette. Conserve toutes les évolutions 4.5.2 (synchronisation heure `DD` UTC + fuseau + DST, rafraîchissement graphique étendu jusqu’à 24 h), `applicationId = fr.esl.monitor.lite.nfc.v4` et la signature des versions précédentes. Guide racine : `LISEZ.md`.
- **Compatibilité Android** : `minSdkVersion = 21` (Android 5.0), `targetSdkVersion = 34`. La base API 21 couvre Android 5, 6 et 7, Android 8 (API 26) et les versions ultérieures. Les permissions BLE sont adaptées par version : localisation fine jusqu’à Android 11, `BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT` à partir d’Android 12. BLE et NFC restent optionnels selon le matériel du téléphone.
- **Compilateur** : `SOURCES/ESLMonitorNative/COMPILER.cmd` emprunte le wrapper Gradle du build Qt Android 8, avec JDK 17 et SDK Android sous `E:/Qt`. Le nom historique du wrapper ne définit pas le minimum Android de l’APK.
- **Guide et validation** : `SOURCES/ESLMonitorNative/LISEZMOI.md`. Les scripts d’instrumentation livrés ciblent l’émulateur API 26 dédié `esl_native_api26` (port 5580) ; cette couverture n’est pas une validation sur API 21 ni sur un téléphone réel.

## 15. UNIV V5-Cockpit isolé (état au 21 décembre 2026)

La variante de travail est `SOURCES/FirmwareUniverselV5Cockpit`, copiée de la branche classique
`SOURCES/FirmwareUniversel`; ni l'arbre V8 ni V5 r4 ne servent de base. Elle reste un jalon de
développement, pas une livraison matérielle. Le moteur température a été ajouté avec uniquement les
fichiers dont les empreintes correspondent au manifeste V4; les sources V4 manquantes n'ont pas été
remplacées par des fichiers divergents de V8. La composition et les accès matériels de ce portage
restent à valider.

- Ne modifier ni utiliser comme base `SOURCES/FirmwareUniverselTemperature` (arbre actuel V8), ni
  `stellar-L3N-etag-main ORIGINAL NE PAS TOUCHER/`.
- Le V5 r4 archivé (`ARCHIVES/UTILE_METADONNEES/UNIVERSEL/V5_R4`) est jugé trop bogué par l'utilisateur.
  Il sert uniquement de référence documentaire/comparative; son binaire n'est pas une preuve de
  comportement correct ni une base de portage.
- Le point de départ candidat est `SOURCES/FirmwareUniversel`, branche classique isolée. Il fournit
  les fonctions BLE universelles, modèles, scènes classiques, OTA et NFC Type 2/4, mais ne contient
  pas le moteur universel `EC v8` / `ED v4` Graphique-Thermomètre de V4. Le moteur température V4
  devra être réintégré depuis des sources dont la provenance et les empreintes sont établies, ou
  reconstruit à partir d'autres sources confirmées; ne pas prétendre que l'arbre classique seul
  reproduit V4.
- Le binaire V4 est la référence BLE, accompagné de ses métadonnées et de son listing/ELF; il n'est
  pas recompilable fidèlement à partir des sources confirmées disponibles. Tout détail non démontré
  par Monitor, les métadonnées ou les artefacts binaires reste explicitement une hypothèse.
- **Premier relevé de rétro-ingénierie V4** : les artefacts `out_universel_temperature_v4/UNIVERSEL_v4.elf`
  et `.lst` conservent les symboles et le désassemblage TC32. Le dispatcher RXTX V4 parcourt 19
  entrées de six octets et ne comporte pas F1; l'ajouter exige donc de modifier le dispatch, pas
  seulement d'ajouter une réponse BLE. Le binaire V4 fait 115 420 octets (marge théorique de 15 396
  octets sous la limite OTA de 130 816), et sa rétention documentée est de 32 204/32 768 octets
  (564 octets libres). Ces marges ne prouvent pas qu'un patch Cockpit soit sûr : démarrage, filtre
  des commandes, journal SET2, réveil BLE et OTA de récupération doivent tous être préservés et
  vérifiés. Aucun binaire V4.1 rétro-ingéniéré ni essai matériel n'est encore validé.
- Le Cockpit est implémenté dans `Firmware/src/application/cockpit.c` autour de la commande Monitor `F1`: lecture `F1 00 <seq>` et
  changement `F1 01 <seq> <feature> <on>`, réponse 7 octets `F1 <op> <seq> <status> <mask-lo>
  <mask-hi> <sleep>`. Le masque persistant utilise les deux octets précédemment libres (58–59) des
  enregistrements SET2; les anciens enregistrements restent décodables. Les commandes d'écran,
  température, LED, NFC, images, renommage, éditeur et transfert brut EPD sont filtrées; le canal OTA
  reste toujours activable comme voie de récupération BLE, même en veille maître et après désactivation
  des circuits Cockpit; le BLE et F1 restent
  accessibles en veille maître. Les refus codés sont `2` occupé, `3` pile insuffisante, `4` écriture
  flash échouée. Cette intégration n'est pas équivalente à une validation matérielle; refus, cycles
  veille/réveil et persistance doivent encore être testés sur cible.
- Avant une livraison, vérifier la capacité matérielle réelle de désactiver chaque fonction. En
  particulier, désactiver la pile BLE ne doit pas couper l'unique voie de réveil/récupération; le
  mode Veille doit garder F1 accessible et documenter une récupération sûre. NFC absent, timeout,
  retrait de tag et I²C bloqué doivent laisser le BLE et l'affichage progressifs et non bloquants.
- Travailler dans un dossier V5 distinct sous `SOURCES/`, compiler et exécuter des tests hôtes à
  chaque étape, sans publication automatique. Les tests logiciels ne remplacent pas les essais
  physiques. La livraison devra inclure sources complètes, binaire, notice de flash/retour V4,
  protocole de tests matériels et distinction explicite entre vérifié et non vérifié.

### État de travail

- Le dossier isolé `SOURCES/FirmwareUniverselV5Cockpit` existe. La base classique passait initialement
  26 suites / 586 883 assertions hôtes et compilait avant le portage température; après ajout des
  fichiers V4 exacts, cette ancienne preuve ne couvre pas encore l'intégration actuelle.
- `EC v8` / `ED v4` est activé dans la variante. La version BLE est `UNIV-all-v5-cockpit`.
  Le binaire actuel `UNIVERSEL_v5_cockpit_dev.bin` fait **128 720 octets**, SHA-256
  `8be42ffd75179fcd83eda256026d9c1e5510137ddcc05db4500e5e3071d5d443`, CRC-32 `2218d920`,
  avec RAM `42 485` et rétention `32 724 / 32 768` octets (**marge : 44 octets**, très faible). Toute
  évolution doit refaire l'audit mémoire.
- Suite complète après corrections : **28 suites, 1 381 944 assertions, 0 échec**. Elle couvre les
  cinq modèles BLE, EC/ED réel, F1, SET2, OTA sur flash simulée, autodétection, NFC Type 2/4,
  radio NFC, rendus, pilotes EPD, stockage image, carte/ADC, LED et routing. Aucun test matériel,
  test Monitor bout-à-bout ou flash n'est déclaré effectué.
- ESL Monitor passe également ses **24 suites CTest sur 24** après la reconnaissance du V5-Cockpit
  et l'ajout de la vérification F1 préalable au transfert OTA. La suite firmware `firmware` inclut
  les scénarios OTA déjà simulés, pas un lien BLE réel.
- Correction de relecture : la configuration et ses indicateurs différés restent en RAM retenue
  (une relecture SET2 au réveil perdait les réglages non sauvés sur pile faible). L'initialisation
  à froid est placée en flash pour libérer de la rétention sans sacrifier cet état. Les charges
  SET2 température V4 de 49 octets sont décodées indépendamment de l'extension Cockpit à 51 octets.
- La veille profonde en connexion est interdite, pour conserver les CCCD GATT et les plans couleur;
  Polaris reste également en veille légère hors connexion. Le moteur universel remplace, sans
  double acquisition, l'ancienne télémétrie. Les leviers sont appliqués aux scènes déjà actives;
  la veille maître éteint la LED et ne laisse EF qu'en lecture.
- Le protocole E1 a été rétabli au format V4 (lecture et résultat sur 4 octets, sous-mode graphique /
  thermomètre et persistance avec refus occupé/pile/flash). Les tests BLE compilent le vrai moteur
  température plutôt qu'un substitut vide; la suite complète est passée après ces changements.
- Le contenu NFC Type 4 engagé reste lui aussi en rétention (pas de balayage flash à chaque annonce).
  Le tampon temporaire OTA de 256 octets, au contraire, passe en RAM ordinaire : aucune connexion
  n'utilise plus la veille profonde. L'initialisation à froid est `noinline` afin qu'elle ne soit pas
  réintégrée par le compilateur dans `main` en RAM.
- L'identité E8 devient `UNIV-all-v5-cockpit` (19 caractères) pour activer les chemins EC/ED et EF
  existants du Monitor; le précédent nom `UNIV-v5-cockpit-dev` ne déclenchait pas ces capacités.

- La variante isolée `SOURCES/FirmwareUniverselTemperatureCockpit` conserve le NFC V8 Type 4 à
  l'octet près et ajoute uniquement le Cockpit F1 persistant (fonctionnalités désactivables, veille
  avec BLE/F1 et OTA de récupération) ainsi que le rendu monochrome noir/blanc inversé. Son identité
  E8 est `UNIV-all-v8-cockpit`; le Monitor la reconnaît comme Cockpit. Les plans rouge et le
  protocole NFC Type 4 ne sont pas modifiés.
- Le levier F1 appelle maintenant aussi l'arrêt RF Type 4 lorsqu'il désactive NFC; la garde flash refuse une écriture si l'IRQ NFC RX est en attente ou pendant les 120 ms suivant
  une trame. Limite explicite du levier NFC : il suspend le service logiciel et ses commandes BLE,
  mais ne garantit pas l'extinction RF physique (notamment d'un Type 2 passif). Une radio Type 4 déjà
  armée impose encore la veille légère pour conserver sa session; aucune économie NFC chiffrée
  n'est donc revendiquée. La coupure matérielle NFC reste non validée.
- Le circuit `CP_OTA` est volontairement **toujours actif** : F1 refuse sa désactivation et le canal
  OTA reste utilisable lorsque `CP_SLEEP` est actif. Les protections physiques restent applicables :
  une écriture est refusée si la pile est insuffisante ou si une trame NFC Type 4 est en cours, afin
  d'éviter de corrompre la flash. Il s'agit d'une protection d'alimentation/radio, pas d'un verrou
  Cockpit; la reprise BLE doit attendre la fin de cette fenêtre sûre.
- Dans la variante Cockpit V8, les scènes classiques réutilisent la télémétrie batterie périodique,
  indépendamment du levier de mesure température. Les garde-fous de seuil restent appliqués
  aux écritures flash et aux rafraîchissements ; les transferts de trame en RAM ne sont pas bloqués
  par la garde flash.
- ESL Monitor reconnaît explicitement `UNIV-all-v5-cockpit` comme firmware Cockpit pour afficher F1
  et contrôler l'autorisation OTA avant un transfert. Lorsque l'étiquette confirme l'état veille (`F1`),
  un bandeau rouge global (`sleepWarningBar`, visible sur tous les panneaux de l'étiquette :
  `ATTENTION : ÉTIQUETTE EN VEILLE · BLE ACTIF POUR LE RÉVEIL`) s'affiche avec un bouton
  **Cliquer ici pour désactiver** (`sleepWakeButton`) qui réveille directement l'étiquette via `F1 01`.
  Les commandes BLE refusent les opérations
  non-OTA pendant une session OTA; le démarrage OTA annule les écritures NFC en attente, désarme
  Type 4 et abandonne un upload d'images incomplet. Les commandes OTA rejettent les lectures flash
  hors limites et V5 n'installe que les images double banque `2BNK` (pas de copie destructive vers
  la banque active).
- Le Monitor signale aussi un refus OTA par batterie/RF au lieu de continuer silencieusement un
  transfert sans que le bloc ait été écrit. Les écritures refusées renvoient `07 02`.
- La garde OTA reste indépendante du profil EPD : une étiquette en autodétection `AUTO` peut recevoir
  un firmware sans toucher à un ADC de câblage inconnu. Si le modèle est configuré, les seuils pile
  habituels restent appliqués; une trame Type 4 active retarde les écritures flash.
- `COMPILÉ/UTILE/UNIVERSEL/UNIV v5.1.bin` repart du binaire/source de V5 : polarité écran et toutes
  les fonctions restent identiques. Seule la couche LED `multi/led_off.c` est recompilée avec
  `-Os`; ses validations et réponses restent couvertes par le test `test_led_off`. **Aucun objet BLE,
  NFC, écran ou autre n'est recompilé avec des changements de code**. Taille **130 084 octets**, soit
  **732 octets de marge** sous la limite OTA de 130 816 octets. SHA-256
  `2b2ce8466d3fcbd47149eb2437a06b9ed553231154b5d48e120a51c24793e985`. Tests hôtes passés ; aucun
  essai matériel ni transfert OTA réel déclaré. `UNIV v5.bin` reste l'ancienne livraison de 130 892
   octets.
- `COMPILÉ/UTILE/UNIVERSEL/UNIV v5.2.bin` repart de V5.1 en ne modifiant **que** l'affichage
  213F-N (`SOURCES/PortageV9/src/infrastructure/epd/epd_213fn.c` et `SOURCES/PortageV9/multi/hw/panel.c`,
  activé via `--fix-213fn-offset` / `-DESL_213FN_BWR296_OFFSET_FIX` dans `SOURCES/PortageV9/multi/build.py`)
  afin de corriger le décalage vers la gauche et vers le haut observé sur 213F-N et d'activer le
  rafraîchissement partiel/instantané. Il reprend la géométrie et la LUT partielle SSD16xx éprouvées
  des firmwares 213F-N dédiés (`213FN_graph_V7`, `213FN_temperature_v1`, `213FN_renommable_v4`) :
  `driver_output = {0x28, 0x01, 0x01}` (296 gates), `ram_y = {0x27, 0x01, 0x00, 0x00}` et
  `cursor_y = {0x27, 0x01}` (départ à la gate 295 pour aligner les 250 colonnes visibles sans décalage
  à gauche), `has_analog_digital_block = 1`, `has_display_update_ctl = 1` (`0x21 0x00 0x80` pour le
  mode source S8..S167 sans décalage vers le haut), trame `0x24` complétée à 4 736 octets (`0xFF`),
  `0x26` effacée à 4 736 octets (`0x00`), `has_partial = 1` (rend la case « Rafraîchissement rapide »
  `E6` cochable dans ESL Monitor Desktop et active par défaut le rafraîchissement instantané partiel
  entre nettoyages) et chargement de la LUT partielle 153 octets (`0x32`) quand `!full` (fonctions
  `epd_213fn_*` placées en flash hors `_attribute_ram_code_` pour libérer la RAM de rétention). Taille
  **130 416 octets** (marge OTA **400 octets**), rétention **32 252 / 32 768 octets** (516 octets de
  marge), CRC-32 `f7df9843`, somme de banque `0x0e38`, SHA-256
  `f8abedade776f55bd97837a00529004d5dba670e76d006eafe7075b14cb6e7b1`. Tous les autres pilotes écran,
  BLE, NFC, LED et Cockpit sont strictement inchangés ; tests hôtes et contrôle SPI (complet + partiel)
  passés, validation sur dalle 213F-N physique à confirmer.
- **Correction LED « Éteindre »** : la commande `E4 02` avec le mode `LED_OFF` force maintenant
  l'arrêt du timer et remet aussi RVB, luminosité et durée à zéro dans le programme LED retenu.
  Cela évite qu'une valeur PWM/RVB précédemment retenue maintienne une sortie active sur certaines
  cartes. Le changement est appliqué aux sources universelles `FirmwareUniverselTemperature` et
  `FirmwareUniverselTemperatureCockpit`, avec un test hôte qui vérifie les trois sorties à l'état
  éteint. Le binaire V4 archivé n'est pas remplacé automatiquement : sa reconstruction exacte reste
  distincte de cette correction source et aucun essai matériel n'est déclaré. Les tests hôtes des
  deux arbres passent (34 suites, 678 142 vérifications chacun). Le contrôle TC32 `--compile-only`
  reste bloqué par une empreinte déjà divergente de `application/nfc_type4_tag.c`, sans lien avec
  cette correction LED.
- Limites restantes de l'audit : marge de rétention de **44 octets** seulement; aucun transfert OTA
  réel ni test matériel; BLE OTA sans authentification et checksum de banque additive 16 bits (pas
  une preuve cryptographique). Ne pas considérer ce canal sûr face à un central BLE non fiable.
- F1 refuse désormais les changements pendant une session OTA; effacement, écriture et calcul de
  somme OTA (qui efface les secteurs non atteints) passent tous par la garde pile/RF NFC, pas
  seulement l'installation finale. Un test exécute le vrai service sur une flash NOR simulée,
  y compris les frontières de pages et la préservation des zones hors banque inactive.
- L'autodétection refuse également l'indication Monitor lorsqu'un enregistrement SET2 porte une
  version de profil inconnue (>1); il faut alors une sélection explicite E0, comme pour toute preuve
  matérielle contradictoire.

### Inventaire initial confirmé

- V4 archivé : `UNIV-all-v4`, 115 420 octets, SHA-256
  `df3baa530680f1abe9b4cc52017c9a5c08f60c6d491e1c68509c5c1d15804cf1`; `hardware_tested=false`.
- Sources V4 disponibles par empreinte : 168/179 fichiers au maximum en combinant l'archive
  examinée et les arbres classiques/actuels. 11 fichiers exacts restent absents, dont `main.c`,
  `ble.c`, `rxtx_commands.c`, `project.mk`, les tests et outils de build.
- V5 r4 archivé : SHA-256 `24709fa305a8f72550fd6d90daf68e48269f5dae0166d09963ad2481573205d2`,
  669 820 assertions hôtes rapportées, `hardware_tested=false`. Le `UNIVERSEL_v5.bin` actuellement
  présent dans l'arbre source a un SHA-256 différent (`69bb4f3956c09b14ca0d04d71c9938313ba841ba7c86d135ae66a63205509300`).
- Documentation NFC constructeur trouvée : FM11NC08 (Fudan) et FM11NT082C (copie publique de
  datasheet). Les capacités à annoncer devront rester limitées à ce que les datasheets et les
  tests du protocole démontrent.

## 14. Firmware minimal BLE de récupération flash (`SOURCES/FirmwareBleRecovery`) et bouton ESL Monitor

Variante minimale **strictement non destructive** pour les 4 familles TLSR8258 : active **uniquement le BLE** (aucun accès dalle EPD, NFC, LED, I²C, UART ni ADC) afin de télécharger en lecture physique directe les **512 Kio** de flash (`0x00000`–`0x7FFFF`) sans abîmer le firmware précédent ni les données restantes.

- **Sources et binaire** :
  - Code source : `SOURCES/FirmwareBleRecovery/Firmware/src/` (`main.c`, `ble/ble.c`, `ble/gatt.c`, `ble/rxtx_commands.c`, `ble/ota_service.c`, `domain/flash_recovery.*`, `domain/crc32.*`, `domain/device_name.*`, `domain/firmware_image.*`).
  - Version `E8` : `BLE-recover-v2` ; nom annoncé : `ESL_REC_<3 derniers octets MAC>` (reconnu automatiquement par `Esl::eslName()`, flags AD `02 01 06` et UUIDs `0x1F10`/`0x221F`).
  - Binaire livré : `COMPILÉ/EXPERIMENTAL/BLE_RECOVERY/BLE_RECOVERY_v2.bin` (**56 716 octets**, 14 secteurs = 56 Kio, marqueur `2BNK`, compilation `-O2 -fno-jump-tables`, disposition éprouvée `__RAM_RETENTION_SIZE = 32 Kio`, **16 372 / 32 768 o** retenus).
- **Fiabilité BLE et garantie zéro écriture flash** :
  - Aucun effacement au démarrage (contrairement à `FirmwareBleOnly`) et lecture MAC purement en lecture seule (`read_mac_readonly()` dans `ble/ble.c` : `blc_initMacAddress()` du SDK est exclu du binaire).
  - Reprend les correctifs BLE V12.5 : drapeaux `02 01 06`, annonce rapide 100 ms (`160`) pendant 15 s au démarrage/déconnexion puis 500 ms (`800`), `ble_ensure_advertising()` dans `main_loop()`, fenêtre `opening` de 45 s, paramètres de connexion Windows (`12..24` / plafonnés `<= 24`, timeout `1000`), `gatt_reset_cccds()` à la déconnexion, reprise en boucle principale (`rxtx_commands_poll()`, `ota_service_poll()`), et **aucun `DEEPSLEEP_RETENTION`** (CPU éveillé tant que connecté/rapide, veille légère `SUSPEND_ADV` au repos).
  - Aucune table de saut (`-O2 -fno-jump-tables` + chaînes `if/else` dans `rxtx_commands.c` et `ota_service.c`, vérifié dans le `.lst` par `audit_jump_tables()`).
  - L'OTA standard (`0x00`–`0x08`) reste disponible pour réinstaller ensuite un firmware par BLE avec déconnexion propre `bls_ll_terminateConnection(0x13)`.
- **Protocole de récupération physique sur le canal OTA (`0x221F` / `0x331F`)** :
  - **`09`** (`READ_INFO`, 1 o) → réponse **16 o** : `09 01 <flash_size:4 BE> <running_bank:4 BE> <running_size:4 BE> <max_chunk:2 BE>` (`max_chunk = 180` o, 7 trames LL sur 14 créneaux TX FIFO).
  - **`0A <addr:4 BE> <len:1>`** (`READ_RAW`, 6 o) → lecture **physique directe** de `1..180` octets dans `0x00000`–`0x7FFFF` (sans aucune redirection `0x20000 → spare_bank`). Réponse `5 + len` o : `0A <addr:3 BE> <len:1> <data>` (ou `0A 00` hors limites), avec reprise en `ota_service_poll()` si FIFO TX plein.
  - **`0B <addr:4 BE> <len:4 BE>`** (`CRC32`, 9 o) → calcul **incrémental non bloquant** (tranches de 1 Kio par itération de `main_loop()`, `wd_clear()`) du CRC-32 IEEE 802.3 sur la zone physique. Réponse **6 o** : `0B 01 <crc32:4 BE>` (ou `0B 00`).
- **ESL Monitor (`SOURCES/TemperatureESL`)** :
  - Onglet **Firmware** (Bluetooth) : bouton **`Récupérer le firmware…`** (`recoverFirmwareButton`) → lance `TransferController::recoverFlash()` (`0x09` → boucle `0x0A` idempotente avec `replayReplyTimeout` → vérification matérielle `0x0B` optionnelle avec repli 4 s sur CRC-32 PC si `0x0B` ne répond pas, tout en rejetant un CRC-32 matériel incohérent ; repli optionnel `0x04` sur anciens firmwares), enregistre atomiquement l'image physique complète de 512 Kio (`<nom>.bin`), extrait automatiquement `<nom>_firmware_precedent.bin` depuis l'autre banque (en restaurant l'octet d'amorçage `+0x08` de `0x00` vers `0x4B` lorsqu'il a été désactivé par la bascule OTA/SWS, avec vérification CRC-32) et génère `<nom>_rapport.txt`.
  - Atelier **Firmware / USB** (UART SWS) : bouton **`Écrire en banque 1 (préserver banque 0)`** (`SerialFlasher::Operation::FlashBank1`) qui programme une image double banque `2BNK` à `0x20000` (drapeau `0x20008 = 0x4B` écrit en dernier) puis met à `0x00` le **seul octet `0x00008`** sans effacer aucun secteur de la banque 0 (`0x00000`–`0x1FFFF`).
- **Compilation et tests** : `python SOURCES\FirmwareBleRecovery\tools\build.py` (lance `tests/run.py` hôte vérifiant RXTX + OTA + 0 écriture/0 effacement sur 512 Kio en banque 0 et banque 1, compile TC32, vérifie `KNLT`, `2BNK`, CRC-32, l'absence de `blc_initMacAddress`, `audit_jump_tables()` et `audit_gatt_table()`, puis publie vers `COMPILÉ/EXPERIMENTAL/BLE_RECOVERY/`). Côté Monitor : suite `tst_firmware` (`flashRecovery*`).
