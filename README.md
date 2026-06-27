[README.md](https://github.com/user-attachments/files/29403290/README.md)
# Pastel-Doors-and-Windows-Card# Pastel Doors & Windows Card

Custom Lovelace card per Home Assistant per il monitoraggio di porte e
finestre, in stile pastello coerente con Pastel Lights Card e le altre card
della stessa dashboard.

## Funzionalità

- Box riepilogo con illustrazione SVG e conteggio "X/Y aperti" + barra di
  progresso.
- Righe sensore cliccabili: il tap apre il popup "more-info" nativo di Home
  Assistant (stato attuale + grafico storico).
- **Una porta/finestra aperta è sempre evidenziata in rosso**,
  indipendentemente dal colore di base scelto: è un'informazione di
  sicurezza e deve risaltare sempre allo stesso modo.
- Colore di base della card personalizzabile (8 tonalità pastello) tramite
  editor visuale, per riusare la stessa card su più stanze/piani.

## Installazione

### Tramite HACS
1. HACS → Frontend → menu (⋮) → **Repository personalizzati**
2. Aggiungi l'URL del repository GitHub, categoria "Lovelace"
3. Cerca "Pastel Doors & Windows Card" e installala

### Manuale
1. Copia `pastel-doors-windows-card.js` in `config/www/`
2. Aggiungi la risorsa in **Impostazioni → Dashboard → Risorse**:
   - URL: `/local/pastel-doors-windows-card.js`
   - Tipo: **JavaScript Module** (obbligatorio: il file usa `import`
     dinamici a livello principale)

## Configurazione (YAML)

```yaml
type: custom:pastel-doors-windows-card
title: Porte e Finestre
subtitle: Piano terra
icon: mdi:home
color: amber
show_progress_bar: true
entities:
  - entity: binary_sensor.porta_ingresso_contact
    name: Ingresso
  - binary_sensor.finestra_cucina_contact
  - binary_sensor.finestra_salotto_contact
  - binary_sensor.tapparella_bagno_pt_contact
```

Puoi anche configurarla interamente dall'editor visuale dalla dashboard.

### Colori disponibili
`amber` · `blue` · `green` · `pink` · `purple` · `red` · `teal` · `orange`

## Note tecniche

- Compatibile con qualsiasi `binary_sensor` con stato `on`/`off` (tipicamente
  `device_class: door` o `window`).
- Carica `lit-element`/`lit-html` da CDN per stabilità nel tempo (vedi
  Pastel Lights Card per i dettagli di questa scelta).
