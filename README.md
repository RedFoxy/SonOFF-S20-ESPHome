# ESPHome Smart Plug Timer
### Advanced Timer for Sonoff Basic / ESP8266

> **[English Version]**

This project provides a robust **ESPHome configuration** specifically designed for Sonoff Smart Plugs (or any ESP8266 relay board) used to control devices that need strict timing, such as **heated blankets**, grow lights, or heaters.

Unlike standard timers that trigger only at a specific second, this configuration uses **Interval Logic**. This means if power is cut and restored in the middle of the "ON" period, the device smarty calculates if it should be ON or OFF immediately after booting.

<a href="https://paypal.me/redfoxydarrest" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

### Key Features

*   **Smart Interval Logic:** Instead of just checking for "Time = X", it checks "Is Time between Start and End?".
*   **Instant Persistence:** Uses `flash_write_interval: 0s` to save the Timer Enable state immediately. If you enable the timer and power fails 5 seconds later, it remembers the state upon reboot.
*   **Blackout Recovery:**
    *   Default state on boot: **OFF** (Safety first).
    *   Upon WiFi/NTP connection: Checks the schedule. If current time is within the active window, it turns **ON** automatically.
*   **Web UI Configuration:** Adjust Start/End times directly from the web interface or Home Assistant without recompiling code.
*   **Night Mode Support:** Handle schedules that cross midnight (e.g., ON at 22:00, OFF at 02:00) correctly.

### Hardware Pinout (Customizable)

Based on standard Sonoff / ESP-01 configurations used in this project:
*   **Relay:** `GPIO5`
*   **Physical Button:** `GPIO13` (Inverted, Pull-up)
*   **Board Type:** `esp01_1m` (Common for Sonoff Basic R1/R2)

### Installation

1.  Copy the code into your ESPHome dashboard.
2.  Create a `secrets.yaml` file with your credentials:
    ```yaml
    wifi_iot_ssid: "YOUR_WIFI_NAME"
    wifi_iot_pass: "YOUR_WIFI_PASSWORD"
    ota_password: "YOUR_OTA_PASSWORD"
    api_encryption: "YOUR_API_KEY"
    ap_password: "fallback_password"
    time_zone: "Europe/Rome"
    ntp_servers: "pool.ntp.org"
    ```
3.  Compile and Flash via USB (first time) or OTA.

### Usage

1.  **Enable Timer:** Toggle the **"Abilita Timer"** (Enable Timer) switch. The icon changes to indicate the timer is active.
2.  **Set Time:** Use the dropdown menus to select Start Hour/Min and End Hour/Min.
3.  **Manual Override:** You can always use the physical button or the Web UI switch to manually toggle the relay.
    *   *Note: If the timer is enabled, the logic loop (running every minute) might override your manual change if it conflicts with the schedule.*

---

# Presa Smart Temporizzata
### Timer Avanzato per Sonoff Basic / ESP8266

> **[Versione Italiana]**

Questo progetto fornisce una configurazione **ESPHome** robusta progettata specificamente per prese intelligenti Sonoff (o qualsiasi scheda relè ESP8266) utilizzate per controllare dispositivi che necessitano di orari precisi, come **termocoperte**, luci per piante o riscaldatori.

A differenza dei timer standard che si attivano solo in un secondo specifico, questa configurazione utilizza la **Logica a Intervallo**. Ciò significa che se salta la corrente e ritorna nel mezzo del periodo "ACCESO", il dispositivo calcola intelligentemente se deve accendersi o spegnersi subito dopo l'avvio.

### Funzionalità Principali

*   **Logica a Intervallo Intelligente:** Invece di controllare solo "Ora = X", controlla "L'ora attuale è compresa tra Inizio e Fine?".
*   **Persistenza Istantanea:** Utilizza `flash_write_interval: 0s` per salvare lo stato di abilitazione del timer istantaneamente. Se attivi il timer e salta la luce 5 secondi dopo, al riavvio il timer sarà ancora attivo.
*   **Ripristino dopo Blackout:**
    *   Stato predefinito all'avvio: **OFF** (Sicurezza prima di tutto).
    *   Alla connessione WiFi/NTP: Controlla la programmazione. Se l'orario attuale rientra nella fascia oraria impostata, si **ACCENDE** automaticamente.
*   **Configurazione via Web UI:** Regola gli orari di Inizio/Fine direttamente dall'interfaccia web o da Home Assistant senza ricompilare il codice.
*   **Supporto Orari Notturni:** Gestisce correttamente gli orari che attraversano la mezzanotte (es. ON alle 22:00, OFF alle 02:00).

### Pinout Hardware (Personalizzabile)

Basato sulla configurazione Sonoff / ESP-01 utilizzata in questo progetto:
*   **Relè:** `GPIO5`
*   **Pulsante Fisico:** `GPIO13` (Inverted, Pull-up)
*   **Tipo Scheda:** `esp01_1m` (Comune per Sonoff Basic R1/R2)

### Installazione

1.  Copia il codice nella tua dashboard ESPHome.
2.  Crea un file `secrets.yaml` con le tue credenziali:
    ```yaml
    wifi_iot_ssid: "TUO_NOME_WIFI"
    wifi_iot_pass: "TUA_PASSWORD_WIFI"
    ota_password: "TUA_PASSWORD_OTA"
    api_encryption: "TUA_CHIAVE_API"
    ap_password: "password_fallback"
    time_zone: "Europe/Rome"
    ntp_servers: "pool.ntp.org"
    ```
3.  Compila e Flasha via USB (la prima volta) o OTA.

### Utilizzo

1.  **Attiva Timer:** Attiva l'interruttore **"Abilita Timer"**. L'icona cambierà per indicare che la programmazione è attiva.
2.  **Imposta Orari:** Usa i menu a tendina per selezionare Ora/Minuti di Inizio e Fine.
3.  **Controllo Manuale:** Puoi sempre usare il pulsante fisico o l'interruttore Web UI per accendere/spegnere manualmente.
    *   *Nota: Se il timer è abilitato, il controllo logico (che gira ogni minuto) potrebbe sovrascrivere la tua modifica manuale se è in conflitto con l'orario impostato.*

---

## License & Credits

**Author:** Massimo "RedFoxy Darrest" Cicciò  
**Website:** [https://redfoxy.eu](https://redfoxy.eu)  
**GitHub:** [https://github.com/RedFoxy](https://github.com/RedFoxy)

This work is licensed under the **Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)**.

You are free to:
*   **Share** — copy and redistribute the material in any medium or format.
*   **Adapt** — remix, transform, and build upon the material.

Under the following terms:
*   **Attribution** — You must give appropriate credit to the original author, provide a link to the license, and indicate if changes were made.
*   **NonCommercial** — You may not use the material for commercial purposes.
