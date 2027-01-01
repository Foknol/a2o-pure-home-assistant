# A2O Pure water purifier in Home Assistant

*[Version française plus bas](#version-française)*

A device file that lets Home Assistant read the **A2O Pure** reverse osmosis water purifier (Aquaporin) over the local network, using the [Tuya Local](https://github.com/make-all/tuya-local) integration.

The manufacturer, Aquaporin A/S, was [declared bankrupt in February 2026](https://news.cision.com/aquaporin-a-s/r/bankruptcy-order-issued-for-aquaporin-a-s,c4301202). The official A2O app no longer works for me, but the purifier still works with the Tuya / Smart Life app, and with Home Assistant through this file.

## What you get

| Entity | Content |
| --- | --- |
| TDS out | Purity of the filtered water, in ppm |
| PP filter, RO filter, CBPA filter | Life left in %, with the days left as an attribute |
| Water total | Filtered water, in litres |
| Status | Standby, working, washing... |
| Problem | On when the purifier reports a fault, with the fault code as an attribute |

Everything is **read-only**. The filter reset functions are left out on purpose, so that nobody resets a filter counter by mistake from Home Assistant.

## Before you start

- Tested on **one** A2O Pure only (product id `yfcnbkhejszoefwo`), with Home Assistant 2026.12 and Tuya Local 2026.12.2. Yours may behave differently.
- The purifier must already be paired with the Tuya or Smart Life app.
- On mine, "Water total" sometimes starts again from zero. Use a utility meter helper if you want daily or weekly figures.

## Installation

1. Install [Tuya Local](https://github.com/make-all/tuya-local#installation) and restart Home Assistant.
2. Copy `a2o_pure_waterpurifier.yaml` into `config/custom_components/tuya_local/devices/`.
3. Restart Home Assistant.
4. Go to **Settings > Devices & services > Add integration > Tuya Local**, sign in with your Tuya / Smart Life account and choose the purifier.
5. When asked for the device type, choose `a2o_pure_waterpurifier`.

## After each Tuya Local update

An update of Tuya Local **deletes this file**. Everything keeps working until the next restart of Home Assistant, then the entities become unavailable. Copy the file back before restarting, or copy it back and restart once more. Do not delete the device or its entities.

## Safety

Never publish your device id, IP address or local key, not even in an issue here.

This is a personal project, provided as is under the MIT license. It is not affiliated with A2O, Aquaporin, Tuya or Tuya Local.

---

## Version française

Ce fichier permet à Home Assistant de lire l'osmoseur **A2O Pure** (Aquaporin) par le réseau local, avec l'intégration [Tuya Local](https://github.com/make-all/tuya-local).

Le fabricant, Aquaporin A/S, a été [déclaré en faillite en février 2026](https://news.cision.com/aquaporin-a-s/r/bankruptcy-order-issued-for-aquaporin-a-s,c4301202). L'application officielle A2O ne fonctionne plus chez moi, mais l'osmoseur marche toujours avec l'application Tuya / Smart Life, et avec Home Assistant grâce à ce fichier.

**Ce que vous obtenez :** la pureté de l'eau filtrée (TDS, en ppm), la vie restante des trois filtres en % et en jours, le total d'eau filtrée en litres, l'état de l'appareil et ses défauts.

Tout est en **lecture seule**. Les remises à zéro des filtres ne sont volontairement pas proposées, pour éviter une fausse manœuvre.

**À savoir :** testé sur **un seul** A2O Pure (product id `yfcnbkhejszoefwo`), avec Home Assistant 2026.12 et Tuya Local 2026.12.2. Chez moi, le total d'eau repart parfois de zéro.

### Installation

1. Associez l'osmoseur à l'application Tuya ou Smart Life.
2. Installez [Tuya Local](https://github.com/make-all/tuya-local#installation) et redémarrez Home Assistant.
3. Copiez `a2o_pure_waterpurifier.yaml` dans `config/custom_components/tuya_local/devices/`.
4. Redémarrez Home Assistant.
5. Allez dans **Paramètres > Appareils et services > Ajouter une intégration > Tuya Local**, connectez-vous avec votre compte Tuya / Smart Life et choisissez l'osmoseur.
6. Quand le type d'appareil est demandé, choisissez `a2o_pure_waterpurifier`.

### Après chaque mise à jour de Tuya Local

La mise à jour **efface ce fichier**. Tout continue de marcher jusqu'au redémarrage suivant de Home Assistant, puis les entités deviennent indisponibles. Remettez le fichier avant de redémarrer, ou remettez-le puis redémarrez encore une fois. Ne supprimez ni l'appareil ni ses entités.

### Sécurité

Ne publiez jamais l'identifiant de votre appareil, son adresse IP ou sa clé locale (« local key »), même dans une question posée ici.

Projet personnel, fourni tel quel sous licence MIT, sans lien avec A2O, Aquaporin, Tuya ou Tuya Local.
