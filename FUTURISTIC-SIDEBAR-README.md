# 🚀 Futuristic Sidebar per Home Assistant

Una sidebar dal design futuristico e moderno per Home Assistant, con effetti glassmorphism, animazioni fluide e un'interfaccia cyberpunk.

## ✨ Caratteristiche

### 🎨 Design Futuristico
- **Glassmorphism Effect**: Sfondo semi-trasparente con effetto blur
- **Gradienti Neon**: Colori vibranti (cyan, purple, orange, green)
- **Animazioni Fluide**: Transizioni ed effetti hover interattivi
- **Glow Effects**: Ombre luminose colorate che pulsano
- **Bordi Luminosi**: Border con effetti neon

### 🎯 Componenti Principali

#### 1. Header "NEXUS CONTROL"
- Icona rotante a 360°
- Effetto glow pulsante
- Mostra versione Home Assistant
- Sfondo glassmorphism con gradiente

#### 2. Status Cards
- **CORE**: Stato del core di Home Assistant (cyan)
- **SUPERVISOR**: Stato supervisor (purple)
- **OS**: Stato sistema operativo (green)
- **NETWORK**: Stato connessione di rete (teal)
- Animazioni pulse quando ci sono aggiornamenti
- Effetti hover con scale e glow

#### 3. System Resources
- **RAM Usage**: Utilizzo memoria
- **Storage**: Utilizzo disco
- **CPU Speed**: Velocità processore
- Gauge circolare con colori threshold
- Display holografico con ApexCharts

#### 4. Quick Actions Panel
- **RESTART**: Riavvio Home Assistant
- **RELOAD**: Ricarica automazioni
- **CONFIG**: Accesso configurazione
- Animazioni uniche per ogni pulsante (rotate, bounce, spin)
- Effetti hover con scale e glow

#### 5. Status Bar
- Chips informativi con dati in tempo reale
- RAM usage
- Update status
- Proxmox status

## 🛠️ Requisiti

### Custom Cards Necessarie
Installare tramite HACS:

```
- mushroom (https://github.com/piitaya/lovelace-mushroom)
- layout-card (https://github.com/thomasloven/lovelace-layout-card)
- card-mod (https://github.com/thomasloven/lovelace-card-mod)
- apexcharts-card (https://github.com/RomRider/apexcharts-card)
- stack-in-card (https://github.com/custom-cards/stack-in-card)
```

### Entità Richieste
Assicurati di avere queste entità configurate:

- `sensor.check_home_assistant_configuration_version`
- `update.home_assistant_core_update`
- `update.home_assistant_supervisor_update`
- `update.home_assistant_operating_system_update`
- `binary_sensor.internet_on`
- `sensor.memory_use_percent`
- `sensor.disk_use_percent`
- `sensor.cpu_speed`
- `sensor.memory_use`
- `binary_sensor.proxmox_haosova_7_0_100_status`

## 📦 Installazione

### Metodo 1: Copia il Codice
1. Apri Home Assistant
2. Vai su **Settings** → **Dashboards**
3. Crea una nuova vista o modifica una esistente
4. Aggiungi una card "Manual" e incolla il contenuto di `futuristic-sidebar.yaml`
5. Salva

### Metodo 2: Importa il File
1. Carica il file `futuristic-sidebar.yaml` nella cartella `/config/dashboards/`
2. Modifica `configuration.yaml`:
```yaml
lovelace:
  mode: yaml
  dashboards:
    futuristic-sidebar:
      mode: yaml
      filename: dashboards/futuristic-sidebar.yaml
      title: Futuristic Sidebar
      icon: mdi:hexagon-multiple
      show_in_sidebar: true
```
3. Riavvia Home Assistant

### Metodo 3: Aggiungi come View
1. Copia il contenuto del file
2. Nel tuo dashboard esistente, aggiungi una nuova "View"
3. Passa a modalità YAML e incolla il codice
4. Salva

## 🎭 Personalizzazione

### Cambiare i Colori
I colori principali sono definiti nei gradienti. Modifica i valori RGB:

```yaml
# Cyan
rgba(0, 212, 255, 0.1)  # #00d4ff

# Purple
rgba(157, 0, 255, 0.1)  # #9d00ff

# Orange
rgba(255, 150, 0, 0.1)  # #ff9600

# Green
rgba(0, 255, 150, 0.1)  # #00ff96
```

### Modificare le Animazioni
Ogni card ha animazioni personalizzate. Per disabilitarle, rimuovi la sezione `@keyframes` e `animation:`:

```yaml
# Rimuovi queste righe per disabilitare le animazioni
animation: headerGlow 3s ease-in-out infinite;
@keyframes headerGlow {
  # ...
}
```

### Adattare le Entità
Se hai nomi diversi per le entità, sostituiscili:

```yaml
# Esempio
entity: sensor.il_tuo_sensore_cpu
```

## 🎨 Palette Colori

| Colore | Hex | RGB | Uso |
|--------|-----|-----|-----|
| Cyan | `#00d4ff` | `0, 212, 255` | Core, RAM, Headers |
| Purple | `#9d00ff` | `157, 0, 255` | Supervisor, Disk, Actions |
| Orange | `#ff9600` | `255, 150, 0` | CPU, Config |
| Green | `#00ff96` | `0, 255, 150` | OS, Success States |
| Teal | `#00ffc8` | `0, 255, 200` | Network |

## 🔧 Troubleshooting

### Le card non appaiono
- Verifica che tutte le custom cards siano installate
- Controlla la console del browser per errori
- Assicurati che le entità esistano

### Le animazioni non funzionano
- Verifica che `card-mod` sia installato correttamente
- Controlla che la versione di Home Assistant sia aggiornata
- Alcuni browser potrebbero non supportare tutti gli effetti

### I colori non si vedono
- Assicurati di usare un tema che supporta la trasparenza
- Prova con il tema "Backend-selected" o un tema dark

## 📸 Screenshot

Il design include:
- Header con icona rotante e glow pulsante
- 4 status cards con hover effects
- Pannello risorse con gauge circolare
- 3 pulsanti azione con animazioni uniche
- Status bar con chips informative

## 🤝 Contribuire

Sentiti libero di:
- Personalizzare i colori
- Aggiungere nuove animazioni
- Modificare il layout
- Condividere le tue modifiche!

## 📝 Note

- Ottimizzata per display desktop e tablet
- Responsive design per mobile
- Performance ottimizzate
- Compatibile con Home Assistant 2023.1+

## 🌟 Crediti

Creato con:
- Mushroom Cards
- Card Mod
- ApexCharts
- Layout Card
- Stack in Card

---

**Enjoy your futuristic Home Assistant sidebar! 🚀✨**
