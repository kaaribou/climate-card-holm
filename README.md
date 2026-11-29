# 🌡️ HOLM Climate Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/climate-card-holm)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)

🇫🇷 Français · [🇬🇧 English](README.en.md)

**Une carte clim / chauffage compacte et vivante : on voit tout de suite si ça chauffe, si ça refroidit, et on règle la consigne d'un geste.**

HOLM Climate Card remplace la carte thermostat pour vos entités `climate` (climatiseurs, pompes à chaleur, radiateurs connectés…). Elle tient à **deux côte à côte sur un téléphone**, s'étale joliment en **pleine largeur**, et son ambiance change selon ce que fait l'appareil : **braises** qui montent quand il chauffe, **flocons** quand il refroidit, brume grise qui respire quand il est éteint.

> ✨ **Zéro YAML.** On l'ajoute depuis le sélecteur de cartes, on choisit son appareil : c'est prêt.

### En bref

- 🔥❄️ **Ambiance selon l'usage** : lueur chaude et braises en chauffage, lueur froide et flocons en clim, animations **seulement quand l'appareil chauffe ou refroidit réellement** (sinon lueur apaisée).
- 🎯 **Roue de consigne 270°** : on fait glisser le curseur, ou on ajuste au demi-degré avec − / +. La température actuelle est repérée sur la roue.
- 🔘 **Modes en pastilles** : Éteint / Chauffage / Clim / **Ventilation** (si l'appareil sait ventiler), et le mode en cours s'il est différent (chaud / froid, déshumidification).
- 🌬️ **Mode ventilation** : couleur vert d'eau, filets d'air qui traversent la carte ; sans consigne de température, la roue et les boutons − / + règlent la **vitesse de ventilation**.
- 🌀 **Ventilation, préréglage, oscillation** verticale et horizontale : des puces compactes qui ouvrent un volet de choix. Seules les options que l'appareil connaît sont proposées.
- ⚡ **Réponse immédiate** : l'écran change tout de suite, sans attendre l'appareil (idéal avec les clims pilotées par le cloud, souvent lentes à répondre).
- 📱 **Deux tailles** : compacte (2 cartes par ligne sur mobile) ou large (roue à gauche, commandes à droite), automatiquement selon la place disponible.
- 📏 **Vue compacte** (`layout: compact`) : sans la roue et très basse — la consigne − / + est au niveau du nom, les modes et options juste dessous ; en pleine largeur tout tient sur **une seule ligne**. S'adapte à la place disponible (options en icônes sur les cartes très étroites).
- 🌡️ **Sonde au choix** et **graphique** : la température peut venir d'un autre capteur ; un toucher dessus ouvre l'historique (24 h par défaut, 6 h / 48 h / 7 j) avec la consigne et les périodes de chauffe / clim.
- 🔒 **Consignes mini / maxi** : bornez la roue et les boutons (ex. 18 à 23 °C).
- 🏷️ **Pastilles d'état** (`badges`) : jusqu'à 4 entités affichées sous le nom (fenêtre, présence, humidité…), pour n'importe quel thermostat.
- 🧠 **Option Versatile Thermostat** (`vtherm: true`) : fenêtre ouverte (bypass au toucher), présence, mouvement, délestage, sécurité, défaut de chauffe, **inhibition**, **auto-start/stop**, verrou, raison de l'arrêt, **minuteur de préréglage** avec décompte, taux de chauffe et température extérieure (au choix). Désactivée par défaut : la carte reste simple.
- 🔐 **Verrouillage** : le verrou de Versatile Thermostat est respecté (commandes grisées, cadenas pour déverrouiller, code si besoin), et une option **anti-erreur** verrouille les commandes de n'importe quel thermostat contre les changements involontaires en faisant défiler la page.
- 🌍 **8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, selon la langue de votre profil Home Assistant (anglais pour les autres langues), ou imposée avec l'option `language`.
- 👆 Un toucher sur le nom ouvre la fiche de l'appareil dans Home Assistant ; un toucher sur la température ouvre son historique.

| Deux côte à côte (chauffage / clim) | Pleine largeur |
|---|---|
| ![Deux côte à côte](docs/images/cote-a-cote.png) | ![Pleine largeur](docs/images/pleine-largeur.png) |

**Vue compacte** (`layout: compact`)

![Vue compacte](docs/images/compacte.png)

**Mode ventilation** (la roue règle la vitesse)

![Mode ventilation](docs/images/ventilation.png)

| Volet de choix (ventilation) | Historique de la température |
|---|---|
| ![Volet de choix](docs/images/choix.png) | ![Historique](docs/images/graphique.png) |

### 🆕 Nouveautés de la 1.9.0

- 📏 **Le nom ne disparaît plus en vue compacte** ([#15](https://github.com/kaaribou/climate-card-holm/issues/15)) : sur une carte large mais pas assez pour tout aligner (vers 760 à 1000 px), le nom du thermostat était écrasé par le cadenas, la température, les modes et les options. La carte passe maintenant sur **une seule ligne** seulement à partir de 1000 px de large, avec les **modes en icônes** jusqu'à 1200 px, puis avec leurs libellés en entier (plus de « Cha… »). Voir [La vue compacte selon la largeur](#la-vue-compacte-selon-la-largeur).
- ✨ **Animations désactivables** : nouvelle option `animations` (aussi dans l'éditeur). À `false`, plus de braises, flocons ni lueur qui respire : la carte garde ses couleurs mais ne bouge plus. Voir [Animations](#animations).

![La vue compacte selon la largeur](docs/images/largeurs.png)

### Nouveautés de la 1.8.1

- 🔒 **Sécurité** : les noms et valeurs venant des entités (pastilles, volet « Pourquoi cet état ? », ventilation, préréglages, oscillation, préréglage minuté) sont maintenant échappés avant l'affichage. Un nom ou un attribut contenant `<` ou `"` s'affiche tel quel et ne peut plus exécuter de code.

### Nouveautés de la 1.8.0

- 🌡️ **La température mesurée en grand** ([#14](https://github.com/kaaribou/climate-card-holm/issues/14)) : nouvelle option `main_value: current`. Au centre de la roue, la température de la pièce en grand et la consigne en dessous (🎯). Pendant un réglage, la consigne repasse en grand quelques secondes. Voir [La valeur au centre de la roue](#la-valeur-au-centre-de-la-roue).
- 🔁 **Mode à l'arrêt automatique** ([#13](https://github.com/kaaribou/climate-card-holm/issues/13), Versatile Thermostat) : à côté de la pastille auto-start/stop, une pastille « → Éteint », « → Ventil. »… montre le mode dans lequel le VTherm passe quand l'auto-start/stop l'arrête ; un toucher ouvre le choix.

| Consigne (par défaut) et température mesurée au centre | Mode à l'arrêt automatique |
|---|---|
| ![La valeur au centre de la roue](docs/images/temperature-au-centre.png) | ![Mode à l'arrêt automatique](docs/images/arret-auto-mode.png) |

### Nouveautés de la 1.7.0

- 🌗 **Thème clair** ([#12](https://github.com/kaaribou/climate-card-holm/issues/12)) : la carte suit le mode clair ou sombre de Home Assistant (option `theme` : `auto`, `dark` ou `light`), fenêtres et graphique compris.
- 🙈 **Préréglages masqués** ([#10](https://github.com/kaaribou/climate-card-holm/issues/10)) : option `hidden_presets`, par exemple `none` pour ne plus proposer le mode **Normal**. Si le thermostat y passe tout seul, la carte l'affiche quand même.
- 💤 **« En veille » au lieu de « Éteint »** ([#11](https://github.com/kaaribou/climate-card-holm/issues/11)) quand le thermostat est en chauffe mais ne chauffe pas (consigne atteinte).

![Thème clair](docs/images/theme-clair.png)

### Nouveautés de la 1.6.0

- 🌍 **La carte parle 8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, éditeur compris. Elle suit la langue de votre profil Home Assistant (anglais si votre langue n'est pas traduite) ; l'option `language` permet d'en imposer une. Nouveau : espagnol, italien, néerlandais, portugais et polonais, en plus du français, de l'allemand et de l'anglais.
- Pour une langue non traduite, la carte s'affiche maintenant en anglais (auparavant en français).

### Nouveautés de la 1.5.0

**Verrouillage** : thermostat verrouillé par Versatile Thermostat, saisie du code, verrou anti-erreur de la carte et déverrouillé

![Verrouillage](docs/images/verrouillage.png)

- 🔐 **Verrou de Versatile Thermostat** ([#7](https://github.com/kaaribou/climate-card-holm/issues/7)) : quand le VTherm est verrouillé, la roue, les boutons, les modes et les préréglages sont grisés ; le cadenas déverrouille (avec le code s'il y en a un) et reverrouille.
- 🛡️ **Verrou anti-erreur** (`lock: true`) pour tout thermostat : un toucher sur le cadenas débloque les commandes quelques secondes (`lock_delay`, 30 s par défaut). Verrouillée, la roue laisse défiler la page.
- 🌍 **Traductions allemand et anglais** ([#8](https://github.com/kaaribou/climate-card-holm/pull/8), merci à [@hco](https://github.com/hco)) : la carte suit la langue de Home Assistant, le français reste la langue par défaut.
- 🐛 La carte fonctionne dans **expander-card / Streamline** ([#9](https://github.com/kaaribou/climate-card-holm/issues/9)).

### Nouveautés de la 1.4.0

**Pourquoi cet état ?** (Versatile Thermostat) et volets qui tiennent toujours dans la carte, même en demi-largeur sur mobile

![Pourquoi cet état et volet minuteur](docs/images/pourquoi.png)

### Nouveautés de la 1.3.0

**Versatile Thermostat** : arrêt manuel, inhibition, auto-start/stop (pastilles actives au toucher) et, en pleine largeur, pastilles à droite du nom

![Versatile Thermostat 1.3](docs/images/vtherm-1.3.png)

### Nouveautés de la 1.2.0

**Option Versatile Thermostat** : état normal, fenêtre ouverte, minuteur de préréglage

![Versatile Thermostat](docs/images/vtherm.png)

**Pastilles d'état**, ici en vue compacte (VTherm en haut, thermostat classique avec une fenêtre et l'humidité en bas)

![Pastilles d'état](docs/images/pastilles.png)

---

## Installation

### Avec HACS (recommandé)

1. Ouvrez **HACS** et recherchez **HOLM Climate Card**.
2. Ouvrez la carte → **Télécharger**.
3. Rechargez la page (Ctrl + F5).

> Si la carte n'apparaît pas encore dans la recherche : HACS → menu ⋮ → **Dépôts personnalisés**, ajoutez `https://github.com/kaaribou/climate-card-holm`, catégorie **Tableau de bord** (*Dashboard / Plugin*), puis reprenez à l'étape 1.

### Manuellement

1. Copiez `dist/holm-climate-card.js` dans `config/www/community/holm-climate-card/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter** : `/local/community/holm-climate-card/holm-climate-card.js`, type **Module JavaScript**.
3. Rechargez la page.

---

## Utilisation

Ajoutez la carte **HOLM Climate** depuis le sélecteur de cartes et choisissez votre appareil.

```yaml
type: custom:holm-climate-card
entity: climate.salon
```

Dans un tableau de bord en sections, la carte prend par défaut une demi-largeur : **deux cartes par ligne**. Élargissez-la (12 colonnes) pour la présentation pleine largeur.

---

## Options

| Option | Description | Par défaut |
|---|---|---|
| `language` | Langue : `fr`, `en`, `de`, `es`, `it`, `nl`, `pt`, `pl` | celle du profil |
| `entity` | Entité `climate` (**obligatoire**) | — |
| `name` | Nom affiché | nom de l'appareil |
| `icon` | Icône quand l'appareil est éteint | `mdi:air-conditioner` |
| `show_fan` | Puce **Ventilation** | `true` |
| `show_preset` | Puce **Préréglage** (boost, absence, éco…) | `true` |
| `show_swing` | Puces **Oscillation** verticale et horizontale | `true` |
| `layout` | `full` (avec la roue) ou `compact` (en largeur, sans la roue) | `full` |
| `main_value` | Grande valeur au centre de la roue : `target` (consigne, la mesure en dessous) ou `current` (température mesurée, la consigne en dessous) | `target` |
| `theme` | `auto` (suit le mode clair / sombre de Home Assistant), `dark` ou `light` | `auto` |
| `hidden_presets` | Préréglages à ne plus proposer, ex. `[none]` pour masquer **Normal** | — |
| `min_temp` / `max_temp` | Consigne minimum / maximum autorisée (dans les limites de l'appareil) | limites de l'appareil |
| `temperature_sensor` | Sonde de température affichée (sinon celle de l'appareil) | — |
| `graph_hours` | Durée du graphique à l'ouverture (heures) | `24` |
| `badges` | Liste d'entités affichées en pastilles (4 au maximum) | — |
| `lock` | Verrou anti-erreur : commandes bloquées tant qu'on n'a pas touché le cadenas | `false` |
| `lock_delay` | Durée du déverrouillage (secondes) | `30` |
| `animations` | Animations d'ambiance (braises, flocons, lueur qui respire, icônes qui tournent) ; `false` pour une carte immobile | `true` |
| `vtherm` | Fonctions Versatile Thermostat (proposé dans l'éditeur seulement pour une entité VTherm) | `false` |
| `vtherm_info` | Informations sous les commandes : `heat` (taux de chauffe), `power` (puissance moyenne), `ext` (température extérieure), `bar` (barre de chauffe) | toutes |
| `vtherm_inhibition_bypass` | Interrupteur de bypass de l'inhibition (fourni par votre plugin d'inhibition) | — |
| `vtherm_auto_start_stop` | Interrupteur « Enable auto start/stop » du VTherm | trouvé automatiquement |
| `vtherm_auto_start_stop_mode` | Liste « mode à l'arrêt » de l'auto-start/stop du VTherm (`select.…_auto_start_stop_…`) | trouvée automatiquement |

```yaml
type: custom:holm-climate-card
entity: climate.chambre
name: Chambre
show_swing: false
```

Vue compacte avec une sonde et une plage de consigne :

```yaml
type: custom:holm-climate-card
entity: climate.bureau
layout: compact
temperature_sensor: sensor.bureau_temperature
min_temp: 18
max_temp: 24
```

Un toucher sur la **température actuelle** ouvre l'historique : température (ou sonde), consigne en pointillés, périodes de chauffe et de clim, minimum / maximum / moyenne et durée de fonctionnement.

### La valeur au centre de la roue

Par défaut (`main_value: target`), le grand chiffre au centre est la **consigne** et la température mesurée est en petit en dessous (🏠 19,4°, un toucher ouvre l'historique).

Avec `main_value: current` (éditeur : **Grande valeur au centre de la roue** → *Température mesurée*) :

- le grand chiffre est la **température de la pièce**, sous l'intitulé « Température » ;
- la consigne est en dessous, avec l'icône 🎯 (un toucher ouvre toujours l'historique) ;
- **pendant un réglage**, en faisant glisser la roue ou avec + et −, la consigne repasse en grand pour voir la valeur choisie, puis la mesure revient 2 à 3 secondes après ;
- le point sur la roue reste la température mesurée, la pastille ronde la consigne ;
- en mode ventilation seule, ou si l'appareil n'a pas de consigne ou de mesure, la carte garde l'affichage habituel.

La vue compacte affiche déjà les deux côte à côte : l'option ne la change pas.

```yaml
type: custom:holm-climate-card
entity: climate.salon
main_value: current
```

### Verrouillage

```yaml
type: custom:holm-climate-card
entity: climate.chambre
lock: true
lock_delay: 20
```

Le cadenas apparaît dans l'entête. Verrouillée, la carte reste lisible mais ses commandes sont grisées ; un toucher sur une commande fait trembler le cadenas. Un toucher sur le cadenas débloque la carte pendant `lock_delay` secondes (décompte affiché), un second toucher la reverrouille tout de suite.

Avec un VTherm dont le verrouillage est configuré, le cadenas suit **le verrou de Versatile Thermostat** (voir plus bas), même sans l'option `lock`.

### La vue compacte selon la largeur

![La vue compacte selon la largeur](docs/images/largeurs.png)

- **Moins de 1000 px** (en haut) : deux lignes. En haut le nom, le cadenas, la température et la consigne − / + ; en dessous les modes (avec leurs libellés dès 520 px) et les options.
- **De 1000 à 1200 px** (au milieu) : tout sur une ligne, les modes en **icônes seules** pour laisser la place au nom.
- **Plus de 1200 px** (en bas) : tout sur une ligne, les modes avec leurs libellés en entier.
- Le nom garde toujours au moins 240 px : il n'est jamais écrasé par les commandes.
- Très étroit (moins de 360 px) : les options passent sur leur propre ligne et la température est masquée.

### Animations

Par défaut, la carte vit selon l'usage : braises qui montent en chauffage, flocons qui tombent en clim, lueur qui respire, icône du mode qui scintille ou tourne, point d'état qui pulse, puce de ventilation qui tourne, pastille d'alerte qui clignote. Seulement quand l'appareil chauffe ou refroidit réellement.

```yaml
animations: false
```

Avec `animations: false` (« Animations » dans l'éditeur), tout cela s'arrête : la lueur reste fixe, aux couleurs du mode, et les particules disparaissent. Les animations s'arrêtent aussi d'elles-mêmes si votre appareil demande de réduire les animations.

### Pastilles d'état

```yaml
type: custom:holm-climate-card
entity: climate.salon
badges:
  - binary_sensor.fenetre_salon
  - sensor.salon_humidite
```

Une valeur numérique s'affiche avec son unité (bleu) ; un capteur actif (fenêtre ouverte, présence…) s'affiche en orange avec son nom ; inactif, seule l'icône reste. Un toucher ouvre la fiche de l'entité.

---

## Versatile Thermostat

Pour les thermostats créés avec [Versatile Thermostat](https://github.com/jmcollin78/versatile_thermostat) (VTherm), cochez **Fonctions Versatile Thermostat** dans l'éditeur (`vtherm: true`). L'option n'apparaît que si l'entité choisie est un VTherm ; sans elle, la carte reste exactement la même.

```yaml
type: custom:holm-climate-card
entity: climate.salon_vtherm
vtherm: true
```

| Ce que montre la carte | Détail |
|---|---|
| 🪟 **Fenêtre** | Pastille fenêtre : **un toucher active ou désactive le bypass** de la détection d'ouverture (« Fenêtre ouverte » → « Fenêtre ignorée »). |
| ⏸️ **Inhibition** | « Inhibé » quand un plugin d'inhibition suspend la commande des appareils. Si l'interrupteur de bypass est indiqué (`vtherm_inhibition_bypass`), un toucher sur la pastille active ou désactive le bypass. |
| 🔁 **Auto-start/stop** | Pastille « Arrêt auto » quand le VTherm est arrêté par l'auto-start/stop ; un toucher active ou désactive la fonction. |
| ➡️ **Mode à l'arrêt automatique** | Quand l'auto-start/stop est actif, la pastille voisine « → Éteint », « → Ventil. »… indique le mode dans lequel le VTherm passe à l'arrêt automatique (réglé dans VTherm : éteint par défaut, ou ventilation seule, ou un autre mode de l'appareil). Un toucher ouvre le volet de choix, avec le mode actuel en surbrillance ; elle passe en orange quand le VTherm est justement arrêté. La liste est trouvée automatiquement sur l'appareil du thermostat (`vtherm_auto_start_stop_mode` pour l'indiquer à la main) ; sans elle, rien ne s'affiche. |
| 🏠 **Présence / mouvement** | « Absent » quand la consigne d'absence s'applique, mouvement détecté dans la pièce. |
| ⚡ **Délestage** | Pastille rouge et bordure de la carte rouge quand le chauffage est délesté. |
| 🛡️ **Sécurité** | Sonde muette : chauffe de sécurité, signalée en rouge. |
| 🩺 **Défaut de chauffe** | Défaut de chauffage ou de refroidissement détecté, signalé en rouge. |
| 🔒 **Verrou** | Quand le verrouillage du VTherm bloque les utilisateurs, les commandes sont grisées. Le cadenas de l'entête déverrouille (`versatile_thermostat.unlock`, avec le **code** s'il est configuré) ou reverrouille. Le reverrouillage automatique de VTherm est respecté. |
| 💬 **Raison** | Sous le nom, dans votre langue : pourquoi le thermostat est arrêté (fenêtre, auto-start/stop, inhibition, mode central…), ou le décompte du minuteur. |
| ℹ️ **Pourquoi cet état ?** | Un toucher sur la ligne d'état (icône ⓘ) ouvre la liste complète des messages du VTherm, traduits : raison de l'arrêt, consigne appliquée (fenêtre, délestage, absence, mode central…), appareil indisponible, initialisation, bypass, défauts. |
| ⏱️ **Minuteur** | Puce **Minuteur** : choisissez un préréglage (boost, confort…) et une durée (30 min à 4 h) ; le décompte s'affiche et le préréglage précédent revient tout seul. **Annuler** à tout moment. |
| 🔥 **Chauffe** | Taux de chauffe du cycle en cours, puissance moyenne, température extérieure et barre de chauffe — chacun à afficher ou non (`vtherm_info`). |

En pleine largeur, les pastilles se placent à droite du nom pour gagner de la hauteur. Seuls les éléments configurés dans votre VTherm sont affichés. Les préréglages Hors-gel, Délestage et Sécurité de VTherm ont leur icône et leur nom traduit.

> Ces fonctions ont été développées à partir de la documentation de Versatile Thermostat et testées avec des états simulés. Un retour d'utilisateur VTherm est le bienvenu dans les [issues](https://github.com/kaaribou/climate-card-holm/issues).

---

## FAQ / dépannage

| Problème | Solution |
|---|---|
| Une puce n'apparaît pas | L'appareil ne propose pas cette option à Home Assistant (ex. pas de modes de ventilation sur un radiateur). |
| Les animations ne se lancent pas | Elles ne tournent que quand l'appareil **chauffe ou refroidit réellement** (`hvac_action`). En veille, la lueur reste apaisée. Elles sont aussi coupées si votre système demande de réduire les animations. |
| La consigne revient en arrière | L'appareil n'a pas accepté la valeur (hors plage min / max) : la carte réaffiche la valeur réelle au bout d'une vingtaine de secondes. |
| L'option Versatile Thermostat n'apparaît pas | L'entité n'est pas reconnue comme un VTherm (attributs `is_window_configured`, `specific_states`… absents). Vous pouvez quand même ajouter `vtherm: true` en YAML. |
| La carte reste sur « Loading… » dans expander-card | Corrigé en 1.5.0 : mettez la carte à jour. |
| La carte n'est pas dans ma langue | Elle suit la langue de votre profil Home Assistant (8 langues, anglais pour les autres) ; l'option `language` permet d'en imposer une. Ouvrez une issue pour proposer une traduction. |
| La nouvelle version ne s'affiche pas | Videz le cache (Ctrl + F5, ou « Recharger les ressources » dans l'application mobile). |

---

## Un petit merci ?

La carte vous plaît ? Vous pouvez m'offrir une bière 🍺

[![Offrez-moi une bière](https://img.shields.io/badge/Offrez--moi_une_bi%C3%A8re-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/kaaribou)

---

## Licence

Code : licence **MIT** — © kaaribou. Voir le [CHANGELOG](CHANGELOG.md).

Fait partie de **HOLM — Home Orchestration & Living Management** : la gestion et l'orchestration intelligente de la maison.

Les autres projets : [Volets HOLM](https://github.com/kaaribou/volets-holm) · [Climat HOLM](https://github.com/kaaribou/climat-holm) · [Carburant HOLM](https://github.com/kaaribou/carburant-holm) · [Commandes à la maison HOLM](https://github.com/kaaribou/commandes-holm) · [HOLM LaMetric](https://github.com/kaaribou/lametric-holm) · [HOLM My Menu](https://github.com/kaaribou/holm-mymenu) · [HOLM Lektrico](https://github.com/kaaribou/lektrico-holm) · [HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card) · [HOLM Music Card](https://github.com/kaaribou/holm-music-card) · [HOLM Sentinel Card](https://github.com/kaaribou/holm-sentinel-card) · [HOLM Security Card](https://github.com/kaaribou/holm-security-card) · [HOLM Recordings Card](https://github.com/kaaribou/holm-recordings-card) · [HOLM Covers Card](https://github.com/kaaribou/holm-covers-card) · [HOLM Runtime Card](https://github.com/kaaribou/holm-runtime-card) · [HOLM Power Flow Card](https://github.com/kaaribou/holm-power-flow-card) · [HOLM Energy Cards](https://github.com/kaaribou/holm-energy-cards) · [HOLM Radiator Card](https://github.com/kaaribou/holm-radiator-card) · [HOLM Floor Card](https://github.com/kaaribou/holm-floor-card) · [HOLM Ecojoko Card](https://github.com/kaaribou/holm-ecojoko-card) · [HOLM Smoke Card](https://github.com/kaaribou/holm-smoke-card) · [HOLM BG Card](https://github.com/kaaribou/holm-bg-card) · [HOLM Cars](https://github.com/kaaribou/holm-cars).
