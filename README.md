# CORVID F405 — Contrôleur de vol

<p align="center">
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20140248.png" width="45%" alt="Vue 3D face supérieure"/>
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20141505.png" width="45%" alt="Vue 3D face inférieure"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/KiCad-PCB-314CB0?logo=kicad&logoColor=white"/>
  <img src="https://img.shields.io/badge/MCU-STM32F405RGT6-03234B"/>
  <img src="https://img.shields.io/badge/PCB-4_couches-2E7D32"/>
  <img src="https://img.shields.io/badge/fixation-30.5x30.5_mm-555"/>
  <img src="https://img.shields.io/badge/version-v1.0-orange"/>
</p>

Contrôleur de vol 4 couches basé sur un **STM32F405RGT6**, sur une carte de 36 × 36 mm avec fixation 30,5 × 30,5 mm, avec bus **CAN** destiné à un réseau DroneCAN. Conçu sous **KiCad**, du schéma jusqu'au modèle 3D.

---

## Caractéristiques

| Fonction | Composant | Interface |
|---|---|---|
| MCU | STM32F405RGT6, LQFP64, 168 MHz | — |
| IMU | ICM-20602 | SPI1 |
| Baromètre | DPS310 | I2C1 |
| Blackbox | Flash W25Q128JVS (128 Mbit) | SPI3 |
| Sorties moteur | 4 × DShot600 | TIM8 CH1-CH4 + DMA |
| Bus terrain | Transceiver SN65HVD230 + terminaison 120 Ω par jumper | CAN1 |
| Liaisons série | Connecteurs JST-SH : CRSF, UART, GPS | USART / UART |
| Mesure batterie | Tension et courant | ADC1 IN0 / IN1 |
| USB | Micro-USB, protection ESD USBLC6-2SC6 | USB OTG FS |
| Debug | Pastilles SWD (3V3, SWDIO, SWCLK, NRST, GND) | SWD |
| Divers | Bouton BOOT, LEDs d'état, sortie buzzer | GPIO |

### Alimentation

| Étage | Composant | Rôle |
|---|---|---|
| Protection entrée | Polyfuse, TVS SMBJ30A, P-MOS anti-inversion | Batterie |
| Régulateur 5 V | Buck TPS54360DDA, inductance 8,2 µH, diode B560C | Récepteur, GPS, périphériques |
| Régulateur 3,3 V | LDO AP2112K-3.3 + filtrage ferrite (3V3A) | MCU, capteurs |

Horloge : quartz HSE 8 MHz → SYSCLK 168 MHz, 48 MHz exacts pour l'USB.

---

## Schéma

Le schéma est hiérarchique et découpé en feuilles :

| Feuille | Contenu |
|---|---|
| [`fc-f405.kicad_sch`](hardware/fc-f405/fc-f405.kicad_sch) | Feuille racine |
| [`power.kicad_sch`](hardware/fc-f405/power.kicad_sch) | Protection d'entrée, buck 5 V, LDO 3,3 V |
| [`mcu.kicad_sch`](hardware/fc-f405/mcu.kicad_sch) | STM32F405, quartz, découplage, SWD, BOOT, USB |
| [`sensors.kicad_sch`](hardware/fc-f405/sensors.kicad_sch) | IMU ICM-20602, baromètre DPS310, flash blackbox |
| [`io.kicad_sch`](hardware/fc-f405/io.kicad_sch) | Connecteurs moteurs/ESC, UART, CRSF, GPS, CAN, buzzer |

### Feuille racine

<p align="center">
  <img src="image/schema/fc-f405.svg" width="90%" alt="Schéma, feuille racine"/>
</p>

### Alimentation

<p align="center">
  <img src="image/schema/fc-f405-power.svg" width="90%" alt="Schéma, alimentation"/>
</p>

### MCU

<p align="center">
  <img src="image/schema/fc-f405-mcu.svg" width="90%" alt="Schéma, MCU"/>
</p>

### Capteurs

<p align="center">
  <img src="image/schema/fc-f405-sensors.svg" width="90%" alt="Schéma, capteurs"/>
</p>

### Entrées / sorties

<p align="center">
  <img src="image/schema/fc-f405-io.svg" width="90%" alt="Schéma, entrées/sorties"/>
</p>

---

## Routage PCB

Empilement 4 couches : signal / plan interne / plan interne / signal (épaisseur 1,6 mm).

<p align="center">
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20140017.png" width="48%" alt="Routage, toutes couches"/>
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20140140.png" width="48%" alt="Couche inférieure B.Cu"/>
</p>
<p align="center"><em>Gauche : vue toutes couches (F.Cu au premier plan) — Droite : couche inférieure B.Cu</em></p>

<p align="center">
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20140041.png" width="48%" alt="Plan interne"/>
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20140058.png" width="48%" alt="Plan interne"/>
</p>
<p align="center"><em>Plans internes (In1.Cu / In2.Cu)</em></p>

---

## Vues 3D

<p align="center">
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20140248.png" width="48%" alt="Vue 3D face supérieure"/>
  <img src="image/Capture%20d'%C3%A9cran%202026-09-23%20141505.png" width="48%" alt="Vue 3D face inférieure"/>
</p>
<p align="center"><em>Face supérieure : MCU, buck 5 V, USB, UART, GPS — Face inférieure : IMU, baromètre, flash, CAN, SWD, CRSF, connecteur moteurs</em></p>

---

## Fabrication

Les fichiers de fabrication sont générés depuis KiCad 8 :

| Fichier | Contenu |
|---|---|
| [`fc-f405-gerbers.zip`](hardware/fc-f405/fc-f405-gerbers.zip) | Archive prête à envoyer au fabricant |
| [`gerbers/`](hardware/fc-f405/gerbers/) | Gerbers séparés : cuivre (F.Cu, GND, PWR, B.Cu), masque, pâte, sérigraphie, contour, perçage Excellon |

Pour les régénérer :

```
kicad-cli pcb export gerbers -o hardware/fc-f405/gerbers/ -l "F.Cu,In1.Cu,In2.Cu,B.Cu,F.Paste,B.Paste,F.Silkscreen,B.Silkscreen,F.Mask,B.Mask,Edge.Cuts" --subtract-soldermask hardware/fc-f405/fc-f405.kicad_pcb
kicad-cli pcb export drill -o hardware/fc-f405/gerbers/ --format excellon --excellon-units mm --generate-map --map-format gerberx2 hardware/fc-f405/fc-f405.kicad_pcb
```

DRC : aucun élément non connecté. Les seules erreurs restantes sont des ponts de masque de soudure entre les pastilles à pas fin de l'IMU (U4, QFN 3 × 3 mm) et du baromètre (U5). Ce cas est courant sur ces boîtiers et accepté par les fabricants.

---

## Structure du dépôt

```
fc-f405/
├── hardware/fc-f405/   projet KiCad (schéma, PCB, bibliothèques, modèles 3D)
│   └── gerbers/        fichiers de fabrication
├── firmware/           projet STM32CubeIDE et fichier .ioc
├── docs/               datasheets, rapport CubeMX, rapport DRC
├── image/              captures du routage, du rendu 3D et du schéma (image/schema/)
└── README.md
```

---

## État d'avancement

- [x] Spécification et allocation des broches (CubeMX)
- [x] Schéma KiCad et ERC
- [x] Assignation des empreintes et placement
- [x] Routage 4 couches
- [x] Modèle 3D
- [x] Vérification DRC (connectivité complète)
- [x] Fichiers Gerber et perçage

---

## Licence

Voir [LICENSE](LICENSE).
