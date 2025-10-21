# lsc-smartconnect-3211133-libretiny
Reverse engineering et configuration multiprise Action LSC (ref.3211133) basée sur une carte Tuya CBU 

# LSC Smart Connect Multiprise (Ref. 3211133)

Ce dépôt documente le reverse engineering et la configuration ESPHome/LibreTiny pour la multiprise LSC Smart Connect vendue chez Action [(référence 3211133)](https://www.action.com/fr-fr/p/3211133/multiprise-connectee-lsc-smart-connect/).


## 🔧 Caractéristiques
- Module WiFi : Tuya CBU (BK7231N)
- 3 relais indépendants
- Puce de mesure d’énergie : BL0937
- Bouton physique unique
- 3 LEDs d’état (rouges)
- Compatible avec ESPHome via LibreTiny

## 🧠 Schéma de câblage (GPIO)
| Fonction | GPIO | Description |
|-----------|-------|-------------|
| Relais 1 | P7 | Sortie |
| Relais 2 | P6 | Sortie |
| Relais 3 | P24 | Sortie |
| LED Status | P16 | Verte |
| LED Relais 1 | P26 | Rouge |
| LED Relais 2 | P8 | Rouge |
| LED Relais 3 | P23 | Rouge |
| Bouton | P15 | Entrée |
| BL0937 CF | P17 | Puissance active |
| BL0937 CF1 | P9 | Courant/Tension |
| BL0937 SEL | P14 | Sélection CF1 |

## 🧰 Firmware
Basé sur [LibreTiny](https://github.com/libretiny-eu/libretiny) (BK7231N).

Fichier ESPHome : [multiprise_lsc3211133.yaml](multiprise_lsc3211133.yaml)

## ⚡ Flashage
Connexion UART :
- TX → RX adaptateur USB–Série
- RX → TX adaptateur USB–Série
- GND commun
- 3.3 V uniquement
- BOOT (P7) à GND au démarrage pour mode flash (facultatif)

PS : Flash réalisé en UART avec un FTDI232 avec le logiciel [ltchiptool](https://github.com/libretiny-eu/ltchiptool) une fois le fichier .yaml compilé au format .uf2

## 🧪 Crédit
Reverse engineering et configuration réalisés par [anthonylinuxtech](https://github.com/anthonylinuxtech) .

---
