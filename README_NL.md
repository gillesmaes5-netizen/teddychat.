# TeddyChat — starter 0.1

Dit is een eerste Flutter-project voor Windows, Android en iOS. Het bevat:
- account aanmaken en lokaal inloggen;
- opslag via `flutter_secure_storage`;
- lokale berichten per account;
- persoonlijke TeddyChat-code en QR-code;
- vriendencode invoeren en QR-code scannen;
- lokale blokkeerlijst en blokkeren/deblokkeren.
- basisinterface in TeddyChat-stijl.

## Wat deze versie NIET doet
Dit is nog geen chatnetwerk. Accounts en berichten worden alleen op het huidige apparaat opgeslagen. Een vriendencode toevoegen bewaart voorlopig alleen de code lokaal; het vindt of verbindt nog geen andere gebruiker. Berichten, bestanden/video's, audio- en videogesprekken en synchronisatie tussen apparaten zijn nog niet geïmplementeerd.

## Belangrijke technische realiteit
Een volledig serverloos systeem dat altijd bereikbaar is, ook wanneer alle apparaten van een gebruiker offline zijn, kan niet bestaan. Voor directe verbindingen tussen apparaten zijn netwerkverbindingen en vaak NAT-traversal nodig. Pushmeldingen op iOS/Android vereisen bovendien platformdiensten. We kunnen wel de inhoud en chatgeschiedenis end-to-end versleuteld tussen apparaten laten synchroniseren, zonder een centrale server die chatinhoud bewaart.

## Beveiliging
De starter bewaart accountgegevens in de beveiligde opslag van het besturingssysteem. Het wachtwoord wordt niet als platte tekst opgeslagen. De voorbeeldhash in deze starter is uitsluitend geschikt als tijdelijke demonstratie; vóór echt gebruik moet deze vervangen worden door Argon2id of scrypt met unieke salt en passende parameters. Gebruik deze starter niet voor echte accounts of gevoelige gesprekken.

## Bouwen
Installeer Flutter SDK en volg de officiële Flutter-installatie voor je besturingssysteem.

In de projectmap:
```bash
flutter pub get
flutter run -d windows
```
Voor Android:
```bash
flutter run -d android
```
Voor iOS is macOS met Xcode vereist:
```bash
flutter run -d ios
```

Voor een Windows-build:
```bash
flutter build windows
```

Voor Android:
```bash
flutter build apk
```

Voor iOS:
```bash
flutter build ios
```

## Volgende ontwikkelstappen
1. Vervang de demo-hash door Argon2id/scrypt en voeg account-herstel toe.
2. Bouw peer-to-peer apparaatontdekking en versleutelde sleuteluitwisseling.
3. Voeg synchronisatie, offline wachtrij en conflictbehandeling toe.
4. Voeg veilige bestands-/video-overdracht toe.
5. Voeg audio/video-bellen toe.
6. Ontwerp replicatie van accountmetadata en herstel bij een verloren toestel.


## Automatisch bouwen via GitHub Actions

In deze starter staat `.github/workflows/build.yml`. GitHub bouwt daarmee de Android-APK en Windows-installer op zijn eigen bouwmachines.

1. Maak een lege repository op GitHub en upload/push de volledige inhoud van deze projectmap.
2. Open in GitHub het tabblad **Actions** en kies **TeddyChat builds**.
3. Klik **Run workflow** om beide builds te starten. Je kunt ook een tag die met `v` begint pushen, bijvoorbeeld `v0.2.0`.
4. Wacht tot beide jobs groen zijn. Open de geslaagde workflow-run en download onder **Artifacts** `TeddyChat-Android-APK` en `TeddyChat-Windows-Installer`.

De artifacts zijn 30 dagen beschikbaar. Dit workflowbestand bouwt de huidige starter; het voegt geen online accounts, echte chatverbinding of synchronisatie toe. De app blijft een lokaal prototype.
