# VitoLink, firmware

Binari compilati di VitoLink, interfaccia locale per caldaie Viessmann Vitodens 222 con Vitotronic 200 HO1 su Waveshare ESP32-S3-ETH.

- `manifest.json`: letto dalle schede quando cercano aggiornamenti
- `vitolink-x.y.z.ota.bin`: aggiornamento, installato dalla scheda o da *Sistema*, *Carica un file*
- `vitolink.factory.bin`: prima installazione via USB, offset 0x0

Progetto personale, non collegato a Viessmann e senza garanzie. Versione sperimentale: confronta i valori con il display della caldaia prima di abilitare le modifiche.