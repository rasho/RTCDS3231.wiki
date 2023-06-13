## Uvod

Ova biblioteka omogućava upravljanje i očitavanje RTC (Real-Time Clock) senzora na Arduino platformi. Pruža vam jednostavne funkcionalnosti za postavljanje vremena, datuma, alarma, kao i dodatne opcije kao što su generisanje kvadratnog signala i očitavanje temperature.

### Instalacija

1. Preuzmite biblioteku:
   - Kliknite na zeleno dugme "Code" na GitHub stranici projekta
   - Izaberite opciju "Download ZIP" za preuzimanje biblioteke kao ZIP arhivu
2. U Arduino IDE-u idite na **Sketch > Include Library > Add .ZIP Library...**
3. Izaberite preuzetu ZIP arhivu biblioteke
4. Instalacija će se završiti, a biblioteka će biti dostupna u vašem Arduino projektu

### Korišćenje biblioteke

1. Uključite biblioteku u vaš Arduino kod dodavanjem linije `#include <RTCsenzor.h>`
2. Kreirajte objekat klase `SenzorRTC` za upravljanje RTC senzorom
3. Koristite metode objekta za postavljanje vremena, datuma, alarma, itd.

### Napredne funkcionalnosti

Biblioteka takođe pruža dodatne napredne funkcionalnosti koje možete koristiti. Neke od njih uključuju:
- Omogućavanje i prekid prekidača alarma
- Generisanje kvadratnog signala različitih frekvencija
- Očitavanje temperature sa RTC senzora

## FAQ

### 1. Kako postaviti vreme na RTC senzoru?

Da biste postavili vreme na RTC senzoru, koristite metodu `postaviVreme(sati, minuti, sekunde)` klase `SenzorRTC`. Na primer:

```cpp
rtc.postaviVreme(12, 30, 0); // Postavljanje vremena na 12:30:00
```

### 2. Kako očitati temperaturu sa RTC senzora?

Za očitavanje temperature sa RTC senzora koristite metodu `dohvatiTemperaturu()` klase `SenzorRTC`. Ona će vam vratiti vrednost temperature u Celzijusima. Na primer:

```cpp
float temperatura = rtc.dohvatiTemperaturu();
```

### 3. Kako omogućiti kvadratni signal na RTC senzoru?

Da biste omogućili kvadratni signal na RTC senzoru, koristite metodu `omoguciKvadratniSignal(frekvencija)` klase `SenzorRTC`, gde je `frekvencija` vrednost u Hz. Na primer:



```cpp
rtc.omoguciKvadratniSignal(1); // Omogućavanje kvadratnog signala frekvencije 1 Hz
```
