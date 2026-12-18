# Barchetta: rover telecomandato per il monitoraggio dell'acqua

Progetto STEAM. Una barchetta guidata dal telefono via Wi-Fi che misura in tempo reale il pH e l'ossigeno disciolto (DO) dell'acqua.

## Come funziona

```
Telefono (browser) ──Wi-Fi──> NodeMCU ESP8266 ──seriale──> Arduino Uno ──> 2 motori DC
        ▲                      (hotspot + server web)          │
        └──────── pagina con pH e DO <──── "pH;DO" ────────────┘  sensori pH e DO
```

1. Il NodeMCU crea una rete Wi-Fi (`Barchetta_Wifi`) e pubblica una pagina web con un joypad: avanti, indietro, sinistra, destra, stop.
2. Ogni pulsante chiama un indirizzo (`/AVANTI`, `/STOP`...) e il NodeMCU invia ad Arduino un carattere (`F`, `B`, `L`, `R`, `S`).
3. Arduino comanda i due motori con il Motor Shield. Per girare ferma un motore e fa andare l'altro.
4. Ogni 2 secondi Arduino legge i sensori (media di 10 campioni per ridurre il rumore) e manda al NodeMCU una riga `pH;DO`, che compare nella pagina.

Le letture usano `millis()` invece di `delay()`, così i comandi di guida arrivano subito anche mentre si misura.

## File

| File | Cosa fa |
|---|---|
| `Arduino_code.c` | Sketch per Arduino Uno: motori, lettura dei sensori, comunicazione con il NodeMCU |
| `Nodemcu_code.c` | Sketch per NodeMCU ESP8266: hotspot Wi-Fi, server web, inoltro dei comandi e dei dati |
| `interfaccia.html` | Anteprima statica della pagina di controllo, con valori di esempio |
| `Codice_originale_sensori.c` | Prima versione: solo lettura di pH e DO sul monitor seriale |

## Hardware

- Arduino Uno con Adafruit Motor Shield (libreria `AFMotor`) e 2 motori DC (M1 sinistro, M2 destro)
- NodeMCU ESP8266
- Sensore di pH analogico su A2, sensore di ossigeno disciolto analogico su A3
- Collegamento seriale: Arduino A0/A1 (SoftwareSerial) con TX/RX del NodeMCU, a 9600 baud

## Uso

1. Carica `Arduino_code.c` su Arduino e `Nodemcu_code.c` sul NodeMCU (con l'IDE Arduino; per il NodeMCU serve il pacchetto ESP8266).
2. Collegati con il telefono alla rete `Barchetta_Wifi`.
3. Apri nel browser l'indirizzo IP che il NodeMCU stampa sul monitor seriale (di solito `192.168.4.1`).

Cambia nome e password della rete in cima a `Nodemcu_code.c`.

## Calibrazione

- **pH:** misura una soluzione a pH noto e regola `phOffset` in `Arduino_code.c`.
- **DO:** con il sensore in aria satura annota la tensione letta e mettila in `doCalibrationVoltage` (1600 mV è il valore tipico a 25 °C, pari a 8,26 mg/L).
