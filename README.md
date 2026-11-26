# Stapsgewijze inleiding tot het mobiele framework Flutter

📖 **Lees de tutorial: [https://stahe.github.io/nl-flutter-etape-par-etape-sept-2026/](https://stahe.github.io/nl-flutter-etape-par-etape-sept-2026/)**

Deze cursus leert u hoe u een **mobiele** app bouwt met het framework [Flutter](https://flutter.dev) 3.44 en de taal [Dart](https://dart.dev) 3.12: een Android-app waarvan de schermen **op de telefoon** worden gerenderd op basis van JSON-gegevens van een server. Dezelfde code genereert ook een webapp.

Hij volgt de opzet van de cursus [Stapsgewijze inleiding tot het framework React](https://stahe.github.io/nl-react-etape-par-etape-sept-2026/) (evenals de cursussen [Vue.js](https://stahe.github.io/nl-vuejs-etape-par-etape-sept-2026/) en [Angular](https://stahe.github.io/nl-angular-etape-par-etape-sept-2026/)): dezelfde server, dezelfde schermen, geschreven in de Flutter-stijl, voor een telefoon.

| React-cursus | Flutter-cursus |
|---|---|
| een webapp, in de browser | een mobiele app (Android) en webapp |
| functionele componenten, JSX, hooks | widgets, een `build()`-methode, `setState` |
| HTML + CSS (Bootstrap) | de Flutter-engine rendert elke pixel (Material 3) |
| React Router | go_router |
| Zustand, TanStack Query | provider (`ChangeNotifier`), een kleine cache |
| i18next | JSON-woordenboeken, `intl`, `flutter_localizations` |
| de browser bewaart de tokencookie | een HTTP-client die cookies beheert (op de telefoon) |
| `localStorage` | `shared_preferences` |

De server blijft echter dezelfde: het is de JSON-server van de app **RdvMedecins**, die al is gebruikt door de React-, Vue.js- en Angular-clients.

## De aanpak: veel korte voorbeelden, daarna een casus

Flutter vraagt dat u veel concepten tegelijk leert (een taal, widgets, een levenscyclus, asynchroon programmeren): de cursus is daarom opgebouwd rond **25 korte voorbeelden**, elk gericht op één enkel concept. Ze vormen samen één Flutter-project: slechts één opdracht `flutter pub get`, gevolgd door `flutter run -t lib/<voorbeeld>/main.dart` om er een te starten.

| Hoofdstuk | Inhoud | Voorbeelden |
|---|---|---|
| Aan de slag | een Flutter-project, `StatelessWidget` / `StatefulWidget`, `setState`, de widgetboom, gebeurtenissen, alle veldtypen, een reducer (sealed classes, `switch`), validatie, `Form` en `FormField`, opmaak (`intl`) | 01–09 |
| Widgets | parameters, functies als parameters (`ValueChanged`), compositie (`child`, builders, generieke widgets), levenscyclus (`initState`, `didUpdateWidget`, `dispose`), `InheritedWidget`, mixins en animaties, bevestigingsvenster (`showDialog`) | 10–16 |
| Routing | go_router 16: routes, parameters, `ShellRoute` + `NavigationBar`, lazy loading, `redirect`, guards | 17–18 |
| Asynchroon programmeren en gedeelde toestand | `Future`, `Stream`, `async*`, timers, debouncing, verouderde antwoorden, `FutureBuilder`, `StreamBuilder`, provider, `shared_preferences`, donker thema | 19–20 |
| Internationalisering | JSON-woordenboeken, instellingen, meervouden (`Intl.pluralLogic`), datums, bedragen, vertaalde kalender | 21 |
| De server: een blackbox | de JSON-server opzetten, zijn API, 48 voorbeelden met `curl`, wat er verandert voor een mobiele client | – |
| Communiceren met de server | het pakket `http`, het serveradres (emulator, telefoon, web), de tokencookie op de telefoon, een API-toegangslaag, een model-view-patroon (MVVM), servergenereerde fouten gekoppeld aan velden | 22–25 |

Elk voorbeeld wordt gepresenteerd met zijn volledige code, regel voor regel toegelicht, en schermafbeeldingen van de uitvoering.

## De server: een blackbox

De server is de NestJS-server uit de vorige lessen, waarvan de controllers **JSON** teruggeven. Deze les behandelt hem als een **blackbox**: we zetten hem op, bestuderen zijn API en bevragen hem met `curl` – maar we hoeven zijn code niet te lezen (die is meegeleverd en toegelicht voor wie nieuwsgierig is).

- Alle fouten hebben hetzelfde formaat: `{ "statusCode": 409, "cle": "ERRORS.LOGIN_TAKEN", "params": {...}, "champs": {...} }` — vertaal**sleutels**, nooit echte tekst;
- Authenticatie via een JWT-token in een `httpOnly`-cookie: de browser bewaart het automatisch; op een telefoon bewaart en verstuurt de app het zelf opnieuw;
- Een „testmodus” voor de CAPTCHA, zodat de API met `curl` kan worden bevraagd (en schermafbeeldingen kunnen worden gegenereerd via geautomatiseerde tests).

## De casus: de Flutter-client van RdvMedecins

Een complete applicatie voor het **boeken van afspraken bij een medische praktijk**, met **alle** bestanden (ongeveer dertig) opgesomd en toegelicht.

- **Modern Flutter**: Material 3, Dart 3 (records, filtering, sealed classes, `switch`-expressies, extensions), go_router, provider, een gelaagde architectuur (gegevens, toestand, UI).
- **Drie rollen**: `ADMIN` (beheert artsen en cliënten), `DOCTOR` (boekt afspraken en annuleert ze), `USER` (de patiënt: boekt afspraken voor zichzelf, beheert zijn account).
- **Privacy**: een patiënt ontvangt nooit de namen van andere patiënten – de server stuurt ze niet mee.
- **De volledige schermtoestand in de URL**: `/agenda?idMedecin=1&jour=2026-10-05&reserver=7`; op een telefoon sluit de knop Terug het boekingsvenster; op het web werken F5 en Vorige/Volgende.
- **Validatie aan de serverzijde**: formulieren tonen de door de API teruggegeven fouten onder elk veld; optimistische vergrendeling, dubbele namen, reeds gebruikte login, enz.
- **Sessie**: blijft behouden tussen sessies (de cookie wordt op het apparaat bewaard), wordt bij het opstarten hersteld (`GET /api/auth/moi`), verlopen wordt op één plaats afgehandeld (antwoord 401).
- **Geoptimaliseerd voor mobiel**: uitschuifmenu (of vast menu op grote schermen), lijsten in plaats van tabellen, wachtwoordbeheerder, foutenzone boven de navigatiebalk.
- **Frans / Engels**, inclusief de kalender en de eigen teksten van Flutter.
- **Uitrol**: de Android-app (APK) en de gecompileerde webversie, geserveerd door de JSON-server zelf.

## Inhoud van de repository

```
exemples_flutter/          the 25 short examples (a single Flutter project)
rdvmedecins-nestjs-json/   the RdvMedecins JSON server (the “black box”)
rdvmedecins_flutter/       the Flutter client for the case study
```

De platformspecifieke mappen (`android/`, `web/`...) worden gegenereerd door `flutter create` (zie de cursus).

## Technologieën

Flutter 3.44 · Dart 3.12 · Material 3 · go_router 16 · provider 6 · http 1.5 · shared_preferences 2.5 · flutter_svg 2 · intl · flutter_localizations · flutter_test · aan de serverzijde: NestJS 10 · TypeORM · MySQL 8 / MariaDB · Passport JWT · svg-captcha

## Vereisten

- Basiskennis van objectgeoriënteerd programmeren (Java, C#, TypeScript, enz.) en het HTTP-protocol. De cursus [Dart](https://stahe.github.io/dart-sept-2026/) is een goede voorbereiding, maar de gebruikte Dart-concepten worden gaandeweg in de voorbeelden uitgelegd.
- De Flutter-SDK, Visual Studio Code en zijn Flutter-extensie, Android Studio (voor de Android-SDK en de emulator) of een Android-telefoon, Chrome; Node.js en een MySQL-server (bijv. Laragon onder Windows) voor de JSON-server. Installatie-instructies staan in de bijlagen van de cursus.

## Auteur

Deze cursus, zijn voorbeelden, de Flutter-client en de aanpassing van de JSON-server zijn geschreven door **Claude**, de AI van [Anthropic](https://www.anthropic.com) (september 2026), in opdracht van **Serge Tahé**.
