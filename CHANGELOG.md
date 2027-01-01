# Changelog

## 1.12.0
- **Bouton Marche / Arrêt** ([#21](https://github.com/kaaribou/climate-card-holm/issues/21)) : option `power_button`, un bouton rond dans l'entête (sur la même ligne en vue compacte), allumé à la couleur du mode quand le thermostat est en marche. Trois actions au choix (`power_mode`) :
  - `hvac` (par défaut) : mode Arrêt, puis retour au dernier mode utilisé ;
  - `setpoint` : installations multizones à centrale commune (gainables Aldes T.One…) : à l'arrêt, la consigne est mémorisée puis remplacée par la consigne d'arrêt (`off_setpoint`, 0 °C par défaut) ; à la mise en marche, la consigne mémorisée est remise. Mémoire dans une entrée `input_number` (`memory_entity`, partagée entre appareils, créée en un clic depuis l'éditeur), sinon dans le navigateur, sinon `default_setpoint` ;
  - `actions` : deux actions Home Assistant libres (`power_off_action`, `power_on_action`).
- **État « éteint » personnalisé** : `off_entity` / `off_attribute` / `off_value` (ex. attribut `temperature` à `0`). La pièce éteinte s'affiche comme un thermostat à l'arrêt (icône, « Éteint », pas d'animation) avec la dernière consigne mémorisée grisée ; − / + et la roue sont désactivés.
- **Plages de consigne selon une centrale** : `range_entity` (entité `climate` de la centrale) avec `heat_min` / `heat_max` et `cool_min` / `cool_max`, appliquées selon son mode (chauffage ou clim) ; `step` impose le pas de réglage.
- Éditeur : sections repliables « Marche / Arrêt » et « Plages de consigne selon une centrale ». Traductions dans les 8 langues. Sans ces options, rien ne change.

## 1.11.0
- **Masquer les modes** ([#20](https://github.com/kaaribou/climate-card-holm/issues/20)) : option `show_modes` (« Modes (chauffage, arrêt…) » dans l'éditeur, avec Ventilation / Préréglage / Oscillation). À `false`, la rangée des modes est retirée entièrement, mode en cours compris (contrairement à `hidden_modes`).
- **Affichage optimiste du mode** ([#19](https://github.com/kaaribou/climate-card-holm/issues/19)) : la valeur affichée avant la réponse du thermostat est abandonnée tout de suite si l'appel de service échoue (message d'erreur affiché) ou si le thermostat passe à une valeur autre que celle de départ ; 2 s après la fin du service si le thermostat ne l'a pas prise ; et au plus après 10 s (au lieu de 20).
- Traductions dans les 8 langues.

## 1.10.0
- **Arrêt programmé** : option `timer_entity` (entité `timer`) et `timer_durations` (minutes, `[15, 30, 60, 120, 240, 480]` par défaut). Bouton chronomètre dans l'entête avec décompte à la seconde (couleur du mode ; gris et icône pause en pause) ; volet : durées, **Démarrer** avec l'heure d'arrêt, puis grand décompte, **+15 min**, **Pause / Reprendre**, **Annuler**. Le décompte tourne dans Home Assistant (`timer.start` / `pause` / `cancel`). À 0, une automatisation (`holm_climate_off_<minuteur>_<thermostat>`, déclencheur `timer.finished`) appelle `climate.turn_off`. Éditeur : bouton **Créer le minuteur et l'arrêt automatique** (administrateurs : `timer/create` avec `restore`, puis l'automatisation) ; bandeau et bouton **Installer** si l'automatisation manque.
- **Vue compacte sous 560 px** ([#16](https://github.com/kaaribou/climate-card-holm/issues/16)) : l'entête (nom, cadenas, minuteur, température) prend toute la première ligne ; modes et consigne en deuxième ligne, options en troisième. La température n'est plus masquée sous 360 px.
- **Modes masqués** ([#16](https://github.com/kaaribou/climate-card-holm/issues/16)) : option `hidden_modes`, aussi dans l'éditeur (cases à cocher des modes du thermostat). Le mode en cours reste affiché.
- **Performances** ([#17](https://github.com/kaaribou/climate-card-holm/issues/17), proposé par @toxity) : `set hass` ne redessine que si l'état d'une entité suivie (thermostat, sonde, pastilles, minuteur, automatisation d'arrêt, aides VTherm), le thème, la langue ou le registre des entités a changé, ou tant qu'une valeur optimiste est en attente. Un dessin au retour à l'écran (`connectedCallback`).
- Préréglage temporaire de Versatile Thermostat : icône sablier (`mdi:timer-sand`) sur sa puce **Minuteur**.
- Traductions dans les 8 langues.

## 1.9.0
- **Vue compacte : le nom ne disparaît plus** ([#15](https://github.com/kaaribou/climate-card-holm/issues/15)) : la présentation sur une seule ligne ne s'applique plus qu'à partir de 1000 px de large (au lieu de 760 px) et le nom garde au moins 240 px (au lieu de 170 px, entièrement pris par le cadenas et la température). De 1000 à 1200 px, modes en icônes seules ; au-delà, boutons de mode à la taille de leur libellé (plus de libellés tronqués).
- **Animations désactivables** : nouvelle option `animations` (`true` par défaut), aussi dans l'éditeur. À `false` : particules masquées, lueur fixe, icônes, point d'état, puce de ventilation et pastilles d'alerte immobiles.
- Traductions dans les 8 langues.

## 1.8.1
- **Sécurité** : un helper d'échappement `esc` au niveau du module, utilisé par la carte et par le graphique (qui reprend l'ancien `_esc`, désormais aussi pour `'`). Sont échappés : pastilles (`friendly_name`, icône, valeur et unité des entités `badges`), pastilles VTherm, volet « Pourquoi cet état ? » (noms des entités `not_initialized_entities` / `unavailable_underlying_entities`, messages inconnus de `specific_states.messages`), puces et volets d'options (`fan_mode`, `preset_mode`, `swing_mode`, `swing_horizontal_mode`, liste du mode à l'arrêt automatique), boutons de mode et volet du préréglage minuté (`data-p` des `preset_modes`).
- README : l'installation commence par la recherche directe dans HACS.

## 1.8.0
- **Température mesurée au centre** ([#14](https://github.com/kaaribou/climate-card-holm/issues/14)) : nouvelle option `main_value` (`target` par défaut, ou `current`), aussi dans l'éditeur. En `current`, la température de la pièce est en grand au centre de la roue et la consigne en dessous (🎯) ; pendant un réglage (roue, + / −), la consigne repasse en grand quelques secondes.
- **Mode à l'arrêt automatique** ([#13](https://github.com/kaaribou/climate-card-holm/issues/13), Versatile Thermostat) : quand l'auto-start/stop est actif, une pastille « → Éteint », « → Ventil. »… affiche le mode choisi dans la liste `select.…_auto_start_stop_…` du VTherm ; un toucher ouvre le volet de choix. Liste trouvée automatiquement sur l'appareil du thermostat, ou nouvelle option `vtherm_auto_start_stop_mode`.

## 1.7.0
- **Thème clair** ([#12](https://github.com/kaaribou/climate-card-holm/issues/12)) : nouvelle option `theme` (`auto` par défaut, `dark`, `light`), aussi dans l'éditeur. En `auto`, la carte suit le mode clair ou sombre de Home Assistant ; volets, fenêtres et graphique de l'historique suivent aussi. Pour garder la carte toujours sombre : `theme: dark`.
- **Préréglages masqués** ([#10](https://github.com/kaaribou/climate-card-holm/issues/10)) : nouvelle option `hidden_presets` (choix dans l'éditeur parmi les préréglages du thermostat), par exemple `none` pour ne plus proposer **Normal**. Un préréglage masqué reste affiché s'il est actif (le thermostat y est passé tout seul) ; il n'est plus proposé non plus dans le minuteur Versatile Thermostat.
- **« En veille » au lieu de « Éteint »** ([#11](https://github.com/kaaribou/climate-card-holm/issues/11)) dans l'entête quand le thermostat est en chauffe (ou clim) mais ne chauffe pas : Versatile Thermostat signale alors l'activité « off ».

## 1.6.0
- **8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, pour la carte, son éditeur visuel et le graphique : espagnol, italien, néerlandais, portugais et polonais ajoutés. Elle suit la langue du profil Home Assistant ; pour une langue non traduite, elle s'affiche en anglais (auparavant en français). Nouvelle option `language`, aussi réglable dans l'éditeur.
- README en anglais (`README.en.md`).

## 1.5.0
- **Verrou de Versatile Thermostat** ([#7](https://github.com/kaaribou/climate-card-holm/issues/7)) : lu dans `lock_manager` (VTherm récent). Verrouillé pour les utilisateurs, la roue, les boutons, les modes, les préréglages et les pastilles actives sont grisés et bloqués ; le cadenas de l'entête appelle `versatile_thermostat.unlock` / `lock`, avec saisie du **code** quand VTherm en demande un (« Code refusé » si erroné).
- **Verrou anti-erreur** (`lock: true`, `lock_delay`) pour n'importe quel thermostat : commandes bloquées jusqu'à un toucher sur le cadenas, puis débloquées quelques secondes avec décompte. Verrouillée, la roue laisse défiler la page sur mobile.
- **Traductions** ([#8](https://github.com/kaaribou/climate-card-holm/pull/8), merci à [@hco](https://github.com/hco)) : carte, éditeur et graphique en français, allemand et anglais selon la langue de Home Assistant ; séparateur décimal et dates selon la langue ; valeurs inconnues de la carte traduites par Home Assistant. Le français reste la langue par défaut.
- **Correctif** ([#9](https://github.com/kaaribou/climate-card-holm/issues/9)) : la carte ne plante plus quand une carte conteneur (expander-card, Streamline…) lui transmet d'abord un `hass` vide.

## 1.4.0
- **Pourquoi cet état ?** (Versatile Thermostat, [#4](https://github.com/kaaribou/climate-card-holm/issues/4)) : un toucher sur la ligne d'état (icône ⓘ, colorée quand il y a un message) ouvre la liste des messages du VTherm traduits — raison de l'arrêt, consigne appliquée, délestage, sécurité, appareil piloté indisponible (avec son nom), initialisation, bypass, défauts, verrou.
- **Volets toujours entiers** ([#5](https://github.com/kaaribou/climate-card-holm/issues/5)) : le volet Minuteur (et les autres) ne dépasse plus de la carte ; l'entête et le bouton de fermeture restent visibles, le contenu défile si besoin. Volets plus compacts en demi-largeur (boutons moins hauts, durées sur 2 colonnes).
- **Rebond du défilement sur iPhone** ([#5](https://github.com/kaaribou/climate-card-holm/issues/5)) : la carte ne force plus sa hauteur à 100 % quand Home Assistant la dimensionne en « auto » (seulement avec une hauteur fixe `grid_options.rows`), et la roue a une taille explicite au lieu d'un rapport largeur / hauteur.

## 1.3.0
Retours d'utilisateurs Versatile Thermostat ([#4](https://github.com/kaaribou/climate-card-holm/issues/4)) :
- **Raisons d'arrêt traduites** (`hvac_off_inhibition`, `hvac_off_auto_start_stop`, `hvac_off_window_detection`…) ; l'arrêt manuel affiche simplement « Éteint ».
- **Icône à l'arrêt** : plus de ventilateur « A/C » — bouton marche/arrêt, ou radiateur éteint pour un appareil qui ne fait que chauffer (l'option `icon` reste prioritaire).
- **Pastilles actives au toucher** : bypass de la détection de fenêtre, bypass de l'**inhibition** (interrupteur du plugin à indiquer) et activation de l'**auto-start/stop** (interrupteur trouvé automatiquement).
- **Inhibition** et **auto-start/stop** signalés (« Inhibé », « Arrêt auto ») ; **défaut de chauffe / de refroidissement** en rouge.
- **Informations au choix** sous les commandes (`vtherm_info` : taux de chauffe, puissance, température extérieure, barre) ; le texte passe à la ligne au lieu d'être coupé en demi-largeur, et rien n'est affiché à l'arrêt hors température extérieure.
- **Plus compacte en pleine largeur** : les pastilles se placent à droite du nom.

## 1.2.0
- **Option Versatile Thermostat** (`vtherm: true`, proposée dans l'éditeur pour les entités VTherm) ([#4](https://github.com/kaaribou/climate-card-holm/issues/4)) :
  - pastilles fenêtre (avec **Ignorer** / **Rétablir**), présence, mouvement, délestage, sécurité et verrou ;
  - raison de l'arrêt sous le nom, bordure orange ou rouge en cas d'alerte ;
  - puce **Minuteur** : préréglage temporaire (30 min à 4 h) avec décompte et **Annuler** ;
  - taux de chauffe, puissance moyenne et température extérieure ;
  - préréglages Hors-gel, Délestage et Sécurité traduits.
- **Pastilles d'état** (`badges`) pour tout thermostat : jusqu'à 4 entités (fenêtre, présence, humidité…) sous le nom.
- Sans ces options, la carte est inchangée.

## 1.1.0
- **Vue compacte** (`layout: compact`) : sans la roue, moins haute et en largeur — modes Éteint / Chauffe / Clim et consigne − / + sur une ligne, options à côté ; en pleine largeur tout tient sur une seule ligne ([#1](https://github.com/kaaribou/climate-card-holm/issues/1)).
- **Ambiance « éteint »** : brume grise qui respire doucement et fines poussières, pour que la carte reste vivante même à l'arrêt.
- **Consigne minimum / maximum** réglables dans la carte (`min_temp`, `max_temp`), appliquées à la roue et aux boutons ([#2](https://github.com/kaaribou/climate-card-holm/issues/2)).
- **Mode ventilation** en 4ᵉ pastille (si l'appareil le propose) : couleur vert d'eau, filets d'air animés, et la roue comme les boutons − / + règlent la vitesse de ventilation quand il n'y a pas de consigne.
- **Sonde de température au choix** (`temperature_sensor`) et **historique au toucher** : graphique 24 h par défaut (`graph_hours`, boutons 6 h / 24 h / 48 h / 7 j) avec consigne, périodes de chauffe / clim, min / max / moyenne ([#3](https://github.com/kaaribou/climate-card-holm/issues/3)).

## 1.0.0
Première version publique.

- Carte climat compacte, lisible à **deux côte à côte** sur mobile et en pleine largeur (roue à gauche, commandes à droite).
- **Ambiance selon l'usage** : sobre à l'arrêt, lueur chaude et braises qui montent en chauffage, lueur froide et flocons en clim ; animations seulement quand l'appareil chauffe ou refroidit réellement.
- **Roue de consigne 270°** à faire glisser, boutons − / + dans l'ouverture de la roue, température actuelle repérée sur la roue.
- **Modes** Éteint / Chauffage / Clim en pastilles (et le mode en cours s'il est différent).
- **Ventilation, préréglage, oscillation verticale et horizontale** en puces compactes qui ouvrent un volet de choix.
- **Mises à jour immédiates** à l'écran, sans attendre la réponse de l'appareil (pratique avec les clims cloud).
- Texte toujours lisible, quel que soit le thème Home Assistant (clair ou sombre).
