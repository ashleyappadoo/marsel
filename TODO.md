# Marsel — chantiers différés

## ForegroundService d'alerte (A5 / G5) — PRIORITAIRE, chantier séparé

### État — branche `test/foreground` (14 novembre 2026)

**Fait (code + tests JVM + CI verte)** :
1. Moteur réseau extrait de `MainActivity` → `MarselEngine` (singleton du
   processus, retenu par l'écran, l'alerte ou le relais). Sans alerte ni
   relais, il s'arrête comme l'ancien `onDestroy`.
2. File unique WiFi Direct `P2pOpQueue` (+ `P2pOpQueueTest`) : toutes les
   opérations asynchrones `WifiP2pManager` passent par elle (5 s max par
   opération, vidée quand le canal est perdu/recréé). Les comportements
   validés sont conservés (R 5 min, anti-zombie, purge E/P, TTL 10 min,
   recréation après 6 erreurs). Les fenêtres anti-chevauchement
   existantes sont gardées en plus (pas supprimées, par prudence). Une
   opération sans réponse compte comme une erreur (filet des 6 erreurs) ;
   les relances de découverte identiques en attente sont fusionnées.
3. `MarselForegroundService` :
   - **mode A** démarré par `activateEmergency` (et à la réouverture de
     l'app pendant une alerte), arrêté par `deactivateEmergency` /
     `doLogout`. Types `location` + `connectedDevice` (+ `microphone`
     pendant l'enregistrement audio). Wake lock partiel pendant l'alerte.
     Minuteur natif 10 s → `marselTrackingTick` (JS ralenti écran éteint).
     Sans écran (app balayée) : positions P et relance 20 min envoyées par
     le moteur natif. Relance 20 min dédoublonnée (JS / natif / redémarrage
     via `timeoutSent`). Notification « Alerte Marsel active » + action
     « Terminer l'alerte » (confirmation, seulement après déverrouillage).
   - **mode B** : Réglages > Réseau Marsel (`RelaySettings`,
     SharedPreferences `marsel_relay` : activé, uniquement en charge, date
     du consentement). `RelayPolicy` (+ `RelayPolicyTest`) : pause sous
     20 %, reprise à 25 % ou au branchement ; « Uniquement en charge » ⇒
     attente du chargeur. Notifications « Marsel — relais actif »,
     « Relais en pause : batterie faible », « relais en attente de
     charge ». Wake lock partiel pendant que le relais tourne (sans lui,
     écran éteint et débranché, le relais s'endort) : impact batterie à
     MESURER en terrain. `MarselBootReceiver`
     (BOOT_COMPLETED, MY_PACKAGE_REPLACED) + `RECEIVE_BOOT_COMPLETED`.
4. Politique de confidentialité, écran Fonctionnement et textes
   d'onboarding mis à jour.

**Choix techniques à connaître** :
- Relance 20 min : minuteur du moteur (10 s) tenu par le wake lock partiel
  du service plutôt qu'`AlarmManager.setExactAndAllowWhileIdle`, qui exige
  `SCHEDULE_EXACT_ALARM` (refusée par défaut sur Android 14+) ou
  `USE_EXACT_ALARM` (réservée aux applis réveil/agenda sur le Play Store).
  Le wake lock d'un service de premier plan reste honoré en Doze.
- Le paquet E de l'alerte n'est gardé qu'en mémoire côté natif (jamais
  écrit en clair sur le disque) : si Android tue le processus, l'alerte
  reprend à la réouverture de l'app (comme avant).
- Les états « en pause » / « en attente de charge » gardent le service
  (et sa notification) : un service ne peut pas être relancé depuis
  l'arrière-plan au branchement du chargeur (Android 12+).
- Sans écran, l'ACK des SMS relayés (attente côté JS) n'est pas suivi
  pour la relance native des 20 min.

**Reste à faire (hors code)** :
- Play Console → Contenu de l'application → Services de premier plan :
  déclarer `location` (alerte en cours déclenchée par l'utilisateur),
  `connectedDevice` (relais WiFi Direct opt-in), `microphone`
  (enregistrement de protection pendant l'alerte), avec vidéo si demandée.
- Tests terrain : batterie (mode A sur 20 min, mode B sur une nuit en
  charge et sur batterie), relais écran éteint (Doze), app balayée,
  après redémarrage, Android 14/15 (types de service), Samsung/Xiaomi
  (optimisations batterie constructeur).

---

**Limitation actuelle :** l'app ne survit pas de façon fiable en arrière-plan
pendant une alerte.

- `onPause()` désenregistre le `WifiP2pBroadcastReceiver` : en arrière-plan,
  les événements `PEERS_CHANGED` / `CONNECTION_CHANGED` ne sont plus reçus.
  Seuls les listeners DNS-SD et le `rediscoverRunnable` continuent — état
  hybride : le canal socket devient aveugle, seul le broadcast DNS-SD survit.
- Android peut suspendre (doze) ou tuer le process quand l'écran est éteint,
  interrompant la découverte DNS-SD et le tracking GPS.
- Le timer 20 min (Section 4) repose sur un `setTimeout` JS : si le process est
  tué, il est réarmé au prochain lancement sur le temps restant, mais ne se
  déclenche pas tant que l'app n'est pas relancée.

**À faire :**
1. Créer un `ForegroundService` (type `location` + `microphone` API 34+) démarré
   au déclenchement de l'alerte, arrêté à la fin d'alerte.
2. Y déplacer : découverte DNS-SD, ré-enregistrement des services, tracking GPS,
   ré-armement du timer 20 min (via `AlarmManager.setExactAndAllowWhileIdle`
   plutôt qu'un `setTimeout` JS pour survivre au doze).
3. Notification foreground persistante « Alerte Marsel active » avec action
   « Terminer l'alerte ».
4. Conserver le `BroadcastReceiver` enregistré tant que le service tourne
   (ne pas le lier au cycle `onPause`/`onResume` de l'activité).
5. Manifest : déclarer le `<service>` + `FOREGROUND_SERVICE_LOCATION` /
   `FOREGROUND_SERVICE_MICROPHONE` (API 34+). La permission `FOREGROUND_SERVICE`
   est déjà présente.
   ⚠️ `ACCESS_BACKGROUND_LOCATION` a été **retirée** pour la publication Play
   (inutilisée, et elle impose une déclaration + vidéo sur la Play Console).
   Un service de type `location` démarré pendant que l'app est au premier plan
   n'en a pas besoin : ne la réintroduire que si un cas l'exige vraiment.
   Les types de foreground service utilisés devront aussi être déclarés
   dans la Play Console (« Contenu de l'application »).

La permission `RECEIVE_BOOT_COMPLETED` a été retirée (aucun redémarrage au boot
prévu). Si un jour on veut relancer un service après reboot, il faudra la
réintroduire avec un `BroadcastReceiver` `BOOT_COMPLETED`.

### Deux rôles du ForegroundService (décidé avec l'utilisateur)

Le service doit couvrir **deux cas**, pas seulement l'émetteur :

1. **Téléphone ÉMETTEUR (en alerte)** — cf. ci-dessus : garder le MRN, le
   tracking GPS et le timer 20 min vivants écran éteint.

2. **Téléphone RELAIS / à proximité (pas en alerte lui-même)** — le
   **Marsel Relay Network doit rester actif en permanence, app fermée**, pour :
   - **relayer** les paquets (E/P/R/F/T) des alertes voisines même quand
     l'utilisateur n'a pas l'app ouverte ;
   - servir de **point de sortie réseau** : envoyer les SMS d'un appel à l'aide
     **de façon masquée** (aucune UI, aucun historique visible — déjà le cas via
     `sendSMSDirect`, à confirmer app fermée) au nom d'un émetteur hors-réseau ;
   - afficher les **notifications système** des appels à l'aide à proximité
     ET des fins de danger, même app fermée.

   Cela implique un ForegroundService « veille MRN » à **basse conso**, toujours
   actif (ou redémarré au boot → réintroduire `RECEIVE_BOOT_COMPLETED`), qui
   maintient les listeners DNS-SD et le `rediscoverRunnable` en mode veille
   (25 s), et bascule en mode actif (8 s) à la réception d'un paquet.

   ⚠️ Arbitrages à cadrer : impact batterie d'un scan WiFi P2P permanent,
   type de foreground service (`connectedDevice` ?), acceptabilité Play Store
   d'un service always-on, et consentement utilisateur explicite (opt-in) pour
   « prêter » son téléphone comme relais/point de sortie SMS.

### Décisions validées avec l'utilisateur (spécification)

**A. Mode « alerte en cours » — AUTOMATIQUE, sans interrupteur**
- Démarre tout seul à l'appui sur le bouton d'alerte (maintien 5 s) et
  s'arrête à la fin de l'alerte, y compris à l'arrêt auto, à la
  déconnexion, etc.
- Maintient, écran éteint et application en arrière-plan : le suivi GPS,
  la diffusion sur le réseau Marsel (alerte + positions), la relance
  20 min (`AlarmManager.setExactAndAllowWhileIdle`), et la réception des
  ACK SMS relais.
- Notification permanente « Alerte Marsel active » avec une action
  « Terminer l'alerte ».
- Pas de réglage pour le désactiver : ce serait rendre l'alerte peu fiable
  écran éteint, soit l'inverse du but de l'application.
- Batterie : consommation forte (GPS précis + scan WiFi Direct toutes les
  8 s) mais limitée à la durée de l'alerte. À MESURER en test terrain.

**B. Mode « relais en arrière-plan » — OPT-IN, dans Réglages**
Nouvelle section « Réseau Marsel » dans Réglages :
1. **Interrupteur « Relais en arrière-plan »** — **désactivé par défaut**.
   Texte d'explication clair, affiché avant activation :
   - à quoi ça sert : aider les personnes à proximité, en relayant leurs
     alertes et, si votre téléphone a une SIM et du réseau, en envoyant
     leurs SMS d'alerte à votre place, même application fermée ;
   - impact batterie (scan WiFi Direct permanent) ;
   - une notification permanente « Marsel — relais actif » sera affichée
     (obligation Android, impossible à masquer).
   L'activation vaut consentement explicite à « prêter » son téléphone et
   sa SIM (à tracer : date d'activation, stockée en local).
2. **Option « Uniquement en charge »** (visible quand l'interrupteur est
   actif) : le relais ne tourne que lorsque le téléphone est branché, donc
   sans coût batterie. Idéal la nuit. Écouter
   `ACTION_POWER_CONNECTED` / `ACTION_POWER_DISCONNECTED` (et l'état au
   démarrage) pour démarrer / arrêter le service.
3. **Arrêt automatique sous 20 % de batterie** (toujours actif quand le
   relais l'est) : le service s'arrête sous 20 % (`ACTION_BATTERY_LOW` /
   niveau via `BatteryManager`), avec une notification « Relais en pause :
   batterie faible ». Il reprend au-dessus d'un seuil un peu plus haut
   (25 %, pour éviter le va-et-vient) ou une fois branché.
   ⚠️ Ne s'applique PAS au mode A : une alerte en cours n'est jamais
   coupée pour économiser la batterie.

**Points à traiter avec ces décisions**
- Le relais en veille garde la cadence lente (12-25 s) et passe en cadence
  rapide (8 s) à la réception d'une alerte.
- Redémarrer le relais après un redémarrage du téléphone si l'interrupteur
  est actif : réintroduire `RECEIVE_BOOT_COMPLETED` + un receiver de boot.
- Types de service (Android 14+) et permissions à déclarer :
  `FOREGROUND_SERVICE_LOCATION` (mode A), `FOREGROUND_SERVICE_CONNECTED_DEVICE`
  (mode B) ; déclaration et justification dans la Play Console
  (« Contenu de l'application → Services de premier plan »).
- Mettre à jour la politique de confidentialité (in-app) : relais app fermée,
  envoi de SMS pour autrui uniquement si l'interrupteur est actif, conditions
  « en charge » et « batterie faible ».
- Mettre à jour l'écran « Fonctionnement » et les textes d'onboarding.
- Tests terrain : mesurer la consommation (mode A sur 20 min d'alerte,
  mode B sur une nuit), et vérifier le relais écran éteint (doze),
  application fermée, après redémarrage du téléphone.

### Prérequis : file unique des opérations WiFi Direct (à faire EN PREMIER)

Le ForegroundService va reprendre toute la pile WiFi P2P. C'est le moment
de remplacer le système actuel d'anti-chevauchement, fragile, par une
**file unique** : une seule opération `WifiP2pManager` à la fois, la
suivante démarrée depuis le callback (`onSuccess` / `onFailure`) de la
précédente.

**Pourquoi (historique réel) :**
- Plusieurs déclencheurs indépendants (cycle périodique `rediscoverRunnable`,
  `PEERS_CHANGED`, `CONNECTION_CHANGED`, retour `STATE_CHANGED → ENABLED`,
  watchdog `fullServiceRecovery`, permission accordée, canal recréé, envoi
  d'une alerte) lancent chacun des appels sur le **même** canal.
  Quand ils se chevauchent, le framework répond `reason=2` (BUSY) ou
  `reason=3` (requête de service effacée en plein vol).
- 1er correctif (debounce partagé de 3 s) : il a **causé une régression** vue
  en test terrain (commit `ddf1e5d`). Le ré-enregistrement des services
  prenait le jeton, la relance de découverte qui suit était toujours refusée,
  et un voisin ne recevait plus jamais la fin d'alerte.
- État actuel (`ddf1e5d`) : deux fenêtres de temps (chaîne 3 s, rafale 1,5 s),
  deux `Runnable` différés, une remise à zéro manuelle aux 4 sites d'appel
  (`invalidateInFlightP2pChains`) et un anti-boucle `reason=3` de 15 s.
  Ça marche en lecture de code mais reste une **approximation par
  chronomètre**, pas un vrai signal de fin d'opération. Chaque nouveau
  déclencheur doit penser à toutes ces règles, ce qui est fragile.

**Design visé :**
1. `P2pOpQueue` (classe dédiée, testable en JVM pur comme `MarselProtocol`) :
   - opérations typées : `ClearServiceRequests`, `AddServiceRequest`,
     `DiscoverServices`, `AddLocalService(info)`, `RemoveLocalService(info)`,
     `ClearLocalServices`, `Connect(device)`, `RequestPeers`,
     `RequestConnectionInfo` ;
   - **une seule opération en vol**, la suivante part du callback de la
     précédente ;
   - **timeout par opération** (≈ 5 s) : un callback qui n'arrive jamais ne
     bloque pas la file. Un timeout compte comme un échec pour `noteP2pError()` ;
   - **regroupement** : un « re-arm complet » (clear → add → discover)
     demandé alors qu'un autre est déjà en file n'est pas ajouté deux fois.
     Même règle pour « ré-enregistrer les services actifs » ;
   - **priorité** : les opérations d'une alerte (enregistrer `E` / `R`)
     passent devant un re-arm de routine ;
   - **génération de canal** : à `onChannelLost` / `recreateP2pChannel`, la
     file est vidée et les opérations en vol de l'ancien canal sont ignorées.
2. Tous les appels directs à `wifiP2pManager.*` dans `MainActivity` passent
   par la file. Plus aucun appel hors file.
3. Supprimer ensuite les mécanismes devenus inutiles : `canStartDiscoveryChain`,
   `lastDiscoveryChainMs` / `lastServiceBurstMs`, `deferredRearmRunnable` /
   `deferredReRegisterRunnable`, `invalidateInFlightP2pChains`,
   `lastNoRequestRearmMs`. ⚠️ Les retirer **dans le même commit** que la mise
   en service de la file, pas avant.

**Comportements à conserver tels quels (validés en terrain) :**
- fin d'alerte de l'émetteur diffusée 5 min (`RESOLVED_BROADCAST_MS`) et
  ré-enregistrée après chaque récupération (`activeResolvedRecord`) ;
- ré-annonce anti-zombie (`reannounceResolvedIfOwned`) sur les deux canaux,
  DNS-SD et socket ;
- la purge de la file socket ne retire que les `E` / `P`
  (`purgePendingForEmergency`) ; durée de vie de 10 min sur horloge monotone
  (`purgeStalePendingMessages`) ;
- fin d'alerte relayée gardée 10 min, comme l'alerte relayée ;
- `noteP2pError()` → `recreateP2pChannel()` après 6 échecs consécutifs.

**Points de l'audit complet réglés par la file (encore ouverts) :**
- `connectToPeer()` (`PEERS_CHANGED`) est rappelé à chaque événement, sans
  garde ni `noteP2pError()` sur échec. Risque : BUSY, et la fenêtre
  d'invitation qui réapparaît chez le voisin ;
- `requestPeers()` / `connect()` sans vérification de permission ni
  try/catch : crash possible si la permission « appareils à proximité » est
  retirée en cours de session ;
- `onDestroy()` ne ferme pas le canal (`channel.close()`,
  `clearLocalServices`) : canaux et services orphelins si l'Activity est
  recréée.

**Critères de validation (test terrain A/B, logs de l'overlay) :**
- plus aucun `reason=2` ni `reason=3` en fonctionnement normal, y compris
  pendant l'onboarding des permissions et les rebonds P2P Samsung ;
- alerte reçue par B en moins de 15 s, positions suivies, **fin d'alerte
  reçue par B et notification remplacée par « résolue »** ;
- B hors de portée pendant la fin d'alerte puis de retour dans les 5 min :
  B reçoit quand même la fin d'alerte (diffusion prolongée ou anti-zombie) ;
- même scénario écran éteint / app en arrière-plan, une fois le service en
  place.

## Alerte vocale (mot d'urgence / mot d'arrêt) — chantier différé, après le ForegroundService

Demande utilisateur (13/12/2026) : on ouvre Marsel, on active « Alerte
vocale », on ferme l'app ; le service de premier plan écoute en continu.
Dès que le **mot d'urgence** est entendu (écran éteint, téléphone
verrouillé), l'alerte part **exactement comme un appui de 5 s sur S**. Un
second **mot d'arrêt** termine l'alerte ; l'arrêt manuel existant
(« Terminer l'alerte » + confirmation) reste disponible.

Analyse : **faisable** écran éteint / app fermée, **impossible téléphone
éteint** (hors tension). Dépend du chantier ForegroundService
(branche `test/foreground`) : à démarrer une fois celui-ci validé.

### Prérequis bloquants
1. **Porter le déclenchement de l'alerte en natif.** `activateEmergency()`,
   `routeEmergency()` et `deactivateEmergency()` sont en JS (WebView) :
   app fermée, rien ne les exécute, et le service ne peut pas rouvrir
   l'Activity (restriction Android 10+ sur les lancements d'écran depuis
   l'arrière-plan). Réécrire en Kotlin : construction du paquet E (vraie
   position uniquement, jamais de valeur par défaut), SMS aux proches,
   diffusion réseau Marsel, notifications, fin d'alerte. Les réglages
   Shield (`flash`, `audio`) vivent dans `localStorage` (`marsel_settings`)
   → les recopier côté natif. Quand l'UI est ouverte, elle doit refléter
   l'alerte déclenchée en natif (pas de double alerte).
2. **Micro démarrable uniquement app au premier plan** (Android 14+,
   « while-in-use ») : l'écoute ne s'active que depuis l'app ouverte.
   - pas de redémarrage automatique après reboot (BOOT_COMPLETED interdit
     pour le type `microphone`) → notification « Ouvre Marsel pour
     réactiver l'alerte vocale » ;
   - si Android tue le service, la relance START_STICKY ne peut pas
     reprendre le micro → prévenir l'utilisateur, jamais d'arrêt silencieux ;
   - démarrer l'écoute avec les types `microphone|location|connectedDevice`
     (si permission localisation) pour que l'alerte vocale ait le GPS écran
     éteint — **à vérifier sur appareil réel (Android 14/15)**.
3. **Une seule capture micro partagée** : un `AudioRecord` unique alimente
   la détection ET le fichier d'enregistrement d'alerte (aujourd'hui
   `MediaRecorder`), sinon l'enregistrement coupe la détection du mot
   d'arrêt (une seule capture active à la fois sur Android).

### Moteur de reconnaissance (recommandation)
- **Vosk** (Apache 2.0, hors ligne, modèle français small ~40 Mo) en mode
  grammaire restreinte : `[mot d'urgence, mot d'arrêt, "[unk]"]`.
- Filtre VAD léger devant (détection de voix) : Vosk ne décode que
  lorsqu'il y a de la parole → économie batterie.
- Écartés : `SpeechRecognizer` Android (pas fait pour l'écoute continue,
  bips, coupures, souvent réseau), `HotwordDetectionService` (réservé à
  l'assistant système), Porcupine (licence commerciale payante, mots
  générés sur leur console → pas de mot libre choisi dans l'app).
- Taille APK : +~40 Mo, ou modèle livré en Play Asset Delivery à la demande.

### Batterie (estimations à mesurer en test terrain)
Pas d'accès à la puce DSP basse consommation (« Ok Google ») pour une app
tierce → processeur principal éveillé en continu à faible charge.
- ambiance calme : ~1 à 3 %/h ; bruyante (rue, TV, conversations) : ~3 à 6 %/h ;
- nuit de 8 h : ~10 à 25 % ; journée dehors de 12 h : ~25 à 50 %.
Protections : mêmes règles que le relais (pause auto sous 20 %, reprise
≥ 25 % ou en charge), option « Uniquement en charge », notification
permanente, activation rapide pour un trajet.

### Spécification proposée (à valider avec l'utilisateur)
- **Opt-in** dans Réglages, désactivé par défaut, explication claire +
  consentement daté stocké localement (comme le relais).
- Mot d'urgence = **phrase de 2-3 mots rares** (pas un mot seul) ;
  mot d'arrêt différent et non ressemblant ; stockés dans `SecureStore`.
- **Écran de test** : prononcer la phrase 3 fois pour vérifier la
  détection (traitement local, rien n'est enregistré).
- **Option « mot de contrainte »** : semble arrêter l'alerte (UI de fin)
  mais la laisse continuer en silence (cas où la victime est forcée de
  dire le mot d'arrêt).
- Après un arrêt vocal, l'écoute reprend automatiquement.
- La voix est un déclencheur **en plus** du bouton S, jamais à sa place.
- Notification « Marsel — alerte vocale active » ; nouveau mode C du
  `MarselForegroundService`, indépendant des modes A (alerte) et B (relais).

### Risques identifiés
- Fausses alertes (TV, conversation) → SMS aux proches : phrase rare,
  seuil de confiance, test.
- Non-détection (stress, sac/poche, bruit) : documenter les limites.
- **Pastille verte du micro** visible en permanence (Android 12+), non
  masquable : un agresseur attentif peut la voir.
- OEM (Samsung, Xiaomi, Huawei) qui tuent les services : guider vers
  l'exclusion des optimisations de batterie.

### Play Store / documentation
- Déclaration FGS `microphone` pour l'écoute du mot d'urgence + vidéo.
- Mention claire avant activation (écoute continue, traitement 100 %
  local, rien enregistré ni envoyé hors alerte).
- Politique de confidentialité, « Sécurité des données » (audio traité sur
  l'appareil, non collecté), Fonctionnement, onboarding.

### Critères de validation (test terrain)
- app fermée, écran verrouillé, téléphone en poche : alerte déclenchée par
  la phrase, reçue par B en moins de 15 s, positions suivies ;
- mot d'arrêt pendant un enregistrement audio en cours : fin d'alerte
  reçue par B ;
- 8 h d'écoute avec TV allumée : zéro fausse alerte, consommation mesurée ;
- reboot : notification de réactivation, aucune écoute fantôme ;
- l'existant (bouton S, arrêt manuel, relais, timeout 20 min) inchangé.

## Confidentialité & sécurité des données — chantier différé

Constat de l'audit du 22/07/2026 (auth actuelle + stockage) : l'absence de
backend est un bon point pour l'anonymat, mais plusieurs fuites existent en
dehors de toute base de données et doivent être traitées avant une mise en
production. Périmètre ci-dessous **hors audio** (MMS audio traité séparément
ci-dessous, `Music/` public, non concerné par ce chantier).

### 1. Vraie authentification locale (sans Google/Facebook/OAuth tiers) — ✅ fait

**Constat (historique) :** `doLogin()`/`doRegister()` (`script.js`) acceptaient
n'importe quel couple email/mot de passe car `API_URL` est vide — ce n'était
pas de l'authentification, juste une identité locale (`userId` généré côté
client) stockée en clair dans `localStorage['marsel_user']`. Aucun verrou
n'existait avant d'accéder à l'historique d'alertes, aux contacts, à la
position passée.

**Fait :**
1. ✅ Écran de connexion refondu (`app.html`/`script.js`) : plus d'email/mot
   de passe distant, plus d'onglets manuels — création d'un accès local
   (pseudo + mot de passe/code, ≥4 caractères) ou déverrouillage, choisi
   automatiquement par `initAuthScreen()` selon qu'un secret existe déjà.
   Vérification **exclusivement sur l'appareil** via `SecureStore` (nouveau
   fichier `SecureStore.kt`) : hachage PBKDF2WithHmacSHA256 (120 000
   itérations, sel aléatoire par appareil), comparaison à temps constant,
   jamais de compte serveur ni de connexion tierce.
2. ✅ Biométrie (`BiometricPrompt`, androidx.biometric) en complément du mot
   de passe — bouton affiché seulement si `BiometricManager` confirme un
   moyen fort enrôlé, le champ mot de passe reste toujours utilisable en
   repli. `MainActivity` passe de `ComponentActivity` à `FragmentActivity`
   (superset requis par l'API biométrique).
3. ✅ Verrouillage systématique : l'app route **toujours** par l'écran
   d'authentification à chaque lancement (plus de bypass direct vers
   `screen-home` même si `marsel_user.loggedIn` était vrai) — important
   dans le scénario où quelqu'un d'autre a un accès physique au téléphone.
4. ⚠️ **Partiellement fait** — chiffrement au repos (AES/256-GCM, clé
   Android Keystore non exportable) appliqué à `marsel_user`,
   `marsel_contacts`, `marsel_profile`, `marsel_emergency` (migrés de
   `localStorage` vers un pont natif `secureStore`/`secureGet`/`secureRemove`).
   **Reste à faire :** l'historique IndexedDB `emergency_events` n'est PAS
   chiffré — refactor plus invasif (valeurs indexées, pas un simple
   couple clé/valeur), volontairement laissé de côté cette passe pour ne
   pas le faire à l'aveugle.
5. ✅ `android:allowBackup` passé à `false` (neutralisation complète, plus
   simple et plus sûr qu'une liste d'exclusion).
6. ✅ Boutons Google/Facebook/Apple retirés de `app.html` (et CSS mort
   associé nettoyé : `.auth-tabs`, `.auth-or`, `.social-row`, `.social-btn`,
   `.auth-row`, `.forgot-link`).

### 2. Anonymisation de l'affichage lors d'un appel d'urgence — ✅ fait (avec une limite documentée)

**Constat (historique) :** le pseudo réel de l'émetteur circulait en clair
dans les paquets MRN (TXT `"p"`) et était affiché tel quel côté réception
(notification, marqueur carte, popup) — visible par tout relais et par le
destinataire.

**Règle validée avec l'utilisateur :** le **vrai nom de l'émetteur ne doit
être communiqué qu'à ses proches** (la liste de contacts d'urgence qu'il a
lui-même renseignée). Tout le reste du réseau — relais, autres utilisateurs
Marsel à proximité, simples spectateurs de l'alerte — ne doit voir qu'un
identifiant anonymisé, jamais le nom réel.

**Fait :**
1. ✅ `MarselProtocol.deriveAlertAlias(emergencyId)` (nouveau) dérive un
   identifiant pseudonymisé déterministe (`"Alerte Marsel #XXXXXX"`, hex
   SHA-256 tronqué) — chaque appareil du réseau le recalcule indépendamment
   à partir de l'`emergencyId` déjà présent dans tout paquet, sans champ
   supplémentaire à faire circuler.
2. ✅ Le TXT DNS-SD (`buildTxtRecord`) ne porte plus le vrai pseudo pour les
   paquets de télémétrie publique (E/P/R/S) — la clé `"p"` est dérivée de
   l'`emergencyId`. Idem côté socket : `sendEmergencyViaRelay` (nouveau
   choke point `MarselProtocol.anonymizePseudoForTransit`) anonymise avant
   toute diffusion, DNS-SD et socket confondus.
3. Le nom réel reste disponible **pour les proches uniquement** :
   - ✅ dans le corps du SMS envoyé à SES PROPRES contacts — inchangé,
     toujours correct ;
   - ⚠️ **Exception voulue et documentée**, pas la reconnaissance « proche »
     initialement envisagée : les paquets `F`/`T` (SMS_REQUEST) et tout
     paquet marqué `relaySms="1"` conservent le vrai pseudo **jusqu'au
     relais qui compose le SMS** (`forwardEmergencyToContacts`,
     `handleSmsRequestPacket`) — c'est le mécanisme déjà existant qui
     délègue l'envoi SMS à un inconnu à proximité, il a structurellement
     besoin du vrai nom. Cette exception est bornée : la couche JS/carte ne
     voit jamais ce vrai nom même dans ce cas (`anonymizePseudoForDisplay`,
     appliqué avant tout `window.onRelayMessageReceived`), et la
     notification système « alerte à proximité » utilise toujours l'alias.
   - ❌ **Toujours pas résolu** : un proche qui est lui-même utilisateur
     Marsel et reçoit l'alerte via le MRN (pas par SMS) verra l'alias comme
     n'importe quel tiers — aucun mécanisme « je suis un proche déclaré »
     n'a été conçu (dépend de l'appairage évoqué pour le chat, étude
     abandonnée pour l'instant). Seul le canal SMS donne le vrai nom.
4. ✅ Carte (`addIncidentMarker`) et notifications de réception
   (`onRelayMessageReceived`, notification système) n'affichent plus que
   l'alias — géré automatiquement puisque l'anonymisation a lieu à la
   source, avant toute diffusion/affichage.

### 3. Autres fuites identifiées (à cadrer, priorité à discuter)

- Contacts d'urgence (nom + numéro) diffusés en clair dans le TXT DNS-SD
  (`"c"`) et sur les sockets TCP 8888/8890 sans TLS — receivable par tout
  appareil à portée scannant `_marsel._tcp`, pas seulement les relais
  légitimes.
- Aucune authenticité/intégrité des paquets MRN : un tiers peut forger un
  faux `RESOLVED` (étouffer une vraie alerte) ou un faux `ACK` (faire croire
  à tort qu'un SMS est parti). Hors périmètre anonymisation mais à traiter
  dans la foulée (signature/HMAC léger des paquets ?).
- `usesCleartextTraffic="true"` sans `network_security_config.xml` : sans
  conséquence tant qu'aucun `API_URL` n'est activé, mais à durcir le jour où
  un backend optionnel est branché.

## Fiabilité du relais SMS — éviter les envois en double (élection d'un seul relais) — ✅ fait

**Constat (audit du 09/09/2026, suite à une question utilisateur) :** la
demande de relais SMS (paquets `F`/`T`, ou `E` avec `relaySms="1"`) est
diffusée en *flood* — tous les téléphones à portée/dans les 5 sauts la
reçoivent, il n'y a pas de relais « élu » à l'avance. Chaque relais ne
vérifie que son **propre** historique local (`smsInFlight` en RAM +
`dedupLedger` persisté, kind `"sms"`) avant d'envoyer.

**Trou confirmé dans le code** : quand un relais reçoit l'accusé
`SMS_ACK` diffusé par un AUTRE relais qui a déjà envoyé le SMS
(`processRelayMessage`, branche `TYPE_SMS_ACK`), il le retransmet plus
loin dans le maillage (pour qu'il remonte jusqu'à l'émetteur) mais **ne
marque jamais son propre `dedupLedger("sms", ...)`** avant de retourner.
Résultat : si deux téléphones-passerelles ont réseau + SIM au même
moment et reçoivent la demande avant que l'un des deux ait fini d'agir,
**le même SMS peut partir en double** (voire plus), depuis des numéros
différents, vers les mêmes contacts — ce n'est pas qu'un cas limite
théorique, c'est une vraie course actuellement non protégée.

**Fait :**
1. ✅ **Correctif rapide** : `processRelayMessage` (branche `TYPE_SMS_ACK`,
   `MainActivity.kt`) appelle désormais `dedupLedger.checkAndMark("sms",
   ackedId)` dès réception de l'accusé, même sur un relais qui n'a pas
   lui-même envoyé le SMS — un relais qui reçoit la demande APRÈS avoir vu
   passer cet accusé ne tente plus d'envoyer.
2. ✅ **Élection d'un seul relais avant envoi** : nouvelles
   `electionDelayMs()`/`scheduleElectedSmsSend()`. Chaque relais candidat
   calcule un délai (réseau WiFi < réseau mobile < défaut, batterie plus
   haute = délai plus court, + un jitter aléatoire 0-700 ms), puis attend
   ce délai avant d'envoyer réellement — et revérifie `dedupLedger` juste
   avant : si un ACK est arrivé entre-temps (point 1), il abandonne
   proprement (libère `smsInFlight`/`pendingRelaySends`, y compris en cas
   d'interruption du thread d'attente). Branché sur les deux points
   d'envoi existants (`handleSmsRequestPacket` pour F/T,
   `forwardEmergencyToContacts` pour E+`relaySms="1"`).
   ⚠️ **Limite assumée, comme prévu** : reste probabiliste sur un réseau
   best-effort comme WiFi Direct — réduit fortement le risque de doublon,
   ne l'annule pas à 100 % (pas de coordination inter-appareils avant
   l'attente, seulement après). Non vérifiable par test unitaire (logique
   100 % Android : threads, réseau, batterie) — à confirmer sur device réel.

## Import des proches depuis les contacts du téléphone (`Intent.ACTION_PICK`) — ✅ fait

**Constat (demande utilisateur du 09/09/2026) :** aujourd'hui, les 5
contacts de confiance (« proches ») sont saisis entièrement à la main
(nom, mobile, email) — aucun lien avec le carnet d'adresses du téléphone.
C'est d'ailleurs une propriété de confidentialité déjà auditée
positivement : Marsel ne demande **aucune permission `READ_CONTACTS`**
et n'a donc aucun accès à la liste de contacts (cf. chantier
Confidentialité ci-dessus).

**Objectif :** permettre de choisir un proche dans les contacts du
téléphone plutôt que de tout retaper, **sans revenir sur cette propriété
de confidentialité**.

**Fait :**
1. ✅ Sélecteur **système** (`Intent.ACTION_PICK` sur
   `ContactsContract.CommonDataKinds.Phone.CONTENT_URI`, droit sur un
   numéro) plutôt qu'une requête directe au fournisseur de contacts —
   toujours **aucune permission `READ_CONTACTS`** déclarée ni requise.
2. ✅ Nouveau bridge natif `pickContact()` (`MainActivity.kt`) : lance
   l'intent via `ActivityResultContracts.StartActivityForResult`
   (`contactPickerLauncher`, même pattern que les permissions), lit
   nom + numéro depuis l'URI retournée sur un thread dédié (jamais sur
   le thread UI — requête `ContentResolver` bloquante), renvoie le
   résultat à la WebView via `window.onContactPicked`, texte échappé
   avec le helper `escapeJs()` déjà utilisé ailleurs dans le fichier
   (un nom avec apostrophe, ex. « O'Brien », n'est plus corrompu).
3. ✅ Bouton « Importer depuis mes contacts » sur l'écran d'édition d'un
   proche (`app.html`/`script.js`, `pickContactFromPhone()` +
   `window.onContactPicked`) qui préremplit `contact-nom` et
   `contact-mobile` — l'utilisateur garde la main pour corriger/compléter
   avant d'enregistrer (le pseudo affiché à l'émetteur reste un champ
   Marsel distinct, jamais importé).
4. ✅ Stockage inchangé : le proche importé est enregistré comme
   n'importe quel proche saisi à la main (`marsel_contacts`, chiffré au
   repos — cf. chantier Confidentialité §1.4).

## Icône de l'app — ✅ fait (partiellement, limite assumée)

**Constat :** le manifest ne déclarait `android:icon` nulle part — l'app
utilisait l'icône par défaut du template Android Studio (robot vert), y
compris les fichiers `drawable/ic_launcher_background.xml` et
`drawable-v24/ic_launcher_foreground.xml` (toujours le contenu généré par
défaut).

**Fait :**
1. ✅ `AndroidManifest.xml` : ajout de `android:icon="@mipmap/ic_launcher"`
   et `android:roundIcon="@mipmap/ic_launcher_round"` sur `<application>`.
2. ✅ Icône adaptative (API 26+, la grande majorité des appareils actifs)
   redessinée en vecteur pur (`ic_launcher_background.xml` fond blanc,
   `ic_launcher_foreground.xml`) avec la marque Marsel exacte du `mw-dot`
   déjà utilisé dans `app.html` (cercle orange `#E84315` + éclair blanc),
   mise à l'échelle et centrée dans la zone de sécurité 66dp du canevas
   108dp — aucun asset binaire nécessaire, juste le chemin SVG existant.
3. ⚠️ **Limite assumée** : les icônes `.webp` historiques par densité
   (`mipmap-{m,h,xh,xxh,xxxh}dpi/ic_launcher{,_round}.webp`, utilisées en
   repli sur API < 26 ou par un launcher qui ignore les icônes adaptatives)
   n'ont **pas** été régénérées — cet environnement n'a aucun outil de
   rasterisation d'image (ni PIL/Pillow, ni ImageMagick, ni rsvg-convert),
   et je n'ai pas voulu fabriquer des PNG à la main sans pouvoir vérifier
   visuellement le rendu. **Action restante, triviale dans Android
   Studio** : clic droit sur `res` → New → Image Asset → Launcher Icons
   (Adaptive and Legacy) → réutiliser le foreground/background ci-dessus →
   Next → Finish (régénère tous les `.webp` automatiquement).

## MMS audio (5b) — best-effort à fiabiliser

`sendLastRecordingMms` est un envoi best-effort : `SmsManager.sendMultimediaMessage`
dépend de la config MMS de l'opérateur et peut échouer silencieusement. À valider
sur device réel (APN MMS, FileProvider si l'URI MediaStore n'est pas lisible par
l'app MMS). Le SMS texte de fin (avec mention audio) part de toute façon.
