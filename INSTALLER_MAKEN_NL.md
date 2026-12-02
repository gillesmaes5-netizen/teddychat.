# TeddyChat 0.2 — bouwen naar installer en APK

Ik kon in deze werkomgeving geen Windows `.exe`-installer of Android `.apk` compileren: de Flutter SDK en de bijbehorende Windows/Android buildtools zijn hier niet geïnstalleerd. Daarom bevat dit pakket een buildscript dat de echte bestanden op je eigen Windows-pc maakt.

## Wat je nodig hebt
1. Flutter SDK installeren: https://docs.flutter.dev/get-started/install/windows
2. Android Studio installeren (voor Android SDK en platform-tools): https://developer.android.com/studio
3. Voor de Windows-installer: Inno Setup installeren: https://jrsoftware.org/isinfo.php
4. Open PowerShell in deze projectmap.

## Bouwen
Voer uit:
```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\build-release.ps1
```

De outputs komen in `release`:
- `release\TeddyChat-Android.apk`
- `release\TeddyChat-Windows-Setup.exe` (als Inno Setup is geïnstalleerd)
- `release\windows\` (Windows-appbestanden)

Alleen Android bouwen:
```powershell
.\scripts\build-release.ps1 -SkipWindows
```

Alleen Windows bouwen:
```powershell
.\scripts\build-release.ps1 -SkipAndroid
```

## Opgelet
- De Windows-build moet op Windows gebeuren.
- De Android-build vereist de Android SDK en een geaccepteerde Android SDK-licentie (`flutter doctor --android-licenses`).
- Dit is nog een prototype: QR/vrienden/blokkeren zijn lokaal; peer-to-peer chat, synchronisatie, echte video-overdracht en bellen zijn nog niet geïmplementeerd.
- Laat de app nog niet door vrienden gebruiken voor echte privéberichten. De accountbeveiliging en netwerkbeveiliging moeten eerst verder worden getest en versterkt.
