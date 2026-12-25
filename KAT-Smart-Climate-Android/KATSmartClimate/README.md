# KAT Smart Climate pentru Android

Aplicație Android nativă pentru citirea senzorilor ESP32/DHT11 în rețeaua locală. Nu folosește cont, cloud sau abonament. Interfața este în română și include dashboard, grafice, istoric local, mai multe dispozitive salvate, Wi-Fi, Bluetooth LE și notificări locale pentru valori ridicate.

## Deschidere și instalare

1. Deschide folderul `android/KATSmartClimate` în Android Studio.
2. Folosește JDK 17 și Android SDK 35; lasă Gradle să sincronizeze dependențele.
3. Rulează modulul `app` pe un telefon cu Android 8.0 sau mai nou. Pentru un APK, selectează **Build > Build APK(s)** în Android Studio.

APK-ul de debug rezultat este în `app/build/outputs/apk/debug/app-debug.apk`.

## ESP32 prin Wi-Fi

`esp32/KATSmartClimate.ino` este un exemplu autonom pentru ESP32 + DHT11, cu Wi-Fi și Bluetooth LE. Instalează biblioteca Arduino **DHT sensor library** de la Adafruit și dependența **Adafruit Unified Sensor**, selectează placa și încarcă sketch-ul. ESP32 pornește un access point local:

- SSID: `KAT-Climate`
- Parolă: `katclimate`
- Endpoint: `http://192.168.4.1/api/climate`

Conectează telefonul la acest Wi-Fi, apoi adaugă în aplicație un dispozitiv Wi-Fi cu URL-ul endpoint-ului. Dacă telefonul avertizează că rețeaua nu are internet, alege să rămână conectat. Pentru un router existent, configurează sketch-ul să se conecteze la rețeaua ta și introdu IP-ul local al ESP32.

Aplicația interoghează endpoint-ul la fiecare 3 secunde. Răspunsul trebuie să fie HTTP 200 cu JSON:

```json
{"temperature":23.4,"humidity":48,"device":"KAT-Climate"}
```

## Bluetooth LE

Aplicația caută dispozitive BLE în apropiere și salvează senzorul selectat. Sketch-ul inclus anunță acest contract GATT:

- Serviciu: `f0debc9a-7856-3412-7856-341278563412`
- Caracteristică cu notificări: `f0debc9a-7856-3412-7856-341278563413`
- Valoarea notificată: text UTF-8 JSON, de exemplu `{"temperature":23.4,"humidity":48}`

BLE este local și nu cere acces la internet. Un firmware care folosește alte UUID-uri trebuie configurat să expună UUID-urile de mai sus înainte de conectare.

## Date și alerte

Lista de dispozitive și istoricul sunt stocate local pe telefon, fără backup în cloud-ul Android (maximum 720 măsurători pentru fiecare dispozitiv). Notificările locale se declanșează de la 30 °C sau 70% umiditate, cu o pauză de 30 de minute pentru fiecare tip de alertă. Permisiunea Android pentru notificări poate fi schimbată din setările sistemului.

## Pachet ZIP

`KAT-Smart-Climate-Android.zip` din repository conține proiectul Android, APK-ul de debug și sketch-ul ESP32 de exemplu.
