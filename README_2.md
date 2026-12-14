# Consumi elettrodomestici animati per Home Assistant ⚡

Card che mostra **solo gli elettrodomestici accesi**, ognuno con la sua animazione, e in alto quanti sono attivi e quanto consumano in totale.

- **Lavatrice:** vibra come in centrifuga, con un anello che gira
- **Asciugatrice:** rotola, con l'anello che gira più lento
- **Lavastoviglie:** oscilla e fa salire le bolle
- **Forno e induzione:** tremolano per il calore, con un bagliore intorno
- **Microonde:** pulsa come un ronzio
- **Clima:** oscilla e soffia aria

Sopra la soglia (di default **1,5 kW**) l'elettrodomestico diventa **rosso** e le animazioni accelerano, e anche il puntino in alto diventa rosso. Quando non c'è niente acceso la card si richiude su "Nessuno attivo".

## Cosa serve
- [button-card](https://github.com/custom-cards/button-card) installata da HACS
- Un sensore di **potenza in watt** per ogni elettrodomestico: per esempio una presa smart con misura dei consumi (Shelly, Tapo, Sonoff...) o il sensore che l'elettrodomestico stesso ha in Home Assistant

Non servono script né helper.

## Installazione
1. Apri `consumi-elettrodomestici.yaml` e copia tutto.
2. In Home Assistant: **Modifica dashboard → Aggiungi card → Manuale**, poi incolla.
3. Nella lista `elettrodomestici` sostituisci ogni `entity` con il tuo sensore di potenza. Metti gli stessi ID anche in `triggers_update`, altrimenti la card non si aggiorna quando cambiano.

Trovi gli ID in **Impostazioni → Dispositivi e servizi → Entità**, cercando "potenza" o "power". Il sensore giusto è quello in **W**, non quello in kWh.

## Aggiungere o togliere elettrodomestici
Ogni elettrodomestico ha tre righe:

```yaml
    - entity: sensor.forno_potenza
      nome: Forno
      tipo: forno
```

- `entity`: il sensore di potenza in W
- `nome`: il nome mostrato sotto l'icona
- `tipo`: sceglie icona e animazione, ed è uno di questi: `lavatrice`, `asciugatrice`, `lavastoviglie`, `forno`, `microonde`, `induzione`, `clima`

Copia un blocco per aggiungerne uno, cancellalo per toglierlo. Hai due condizionatori? Metti due blocchi con `tipo: clima` e nomi diversi.

## Impostazioni
Nelle `variables` in cima:

| Variabile | Default | Cosa fa |
|---|---|---|
| `titolo` | `ELETTRODOMESTICI` | il testo in alto a sinistra |
| `soglia_attivo` | `10` | sotto questi watt l'elettrodomestico è considerato spento (le prese segnano qualche watt anche in standby) |
| `soglia_alta` | `1500` | sopra questi watt diventa rosso e accelera |

Con un contatore da 3 kW, una `soglia_alta` di 1500 ti avvisa quando un solo elettrodomestico prende metà della potenza disponibile.

## Tocco sulla card
Di default non fa niente. Se hai una pagina o un pop-up con i consumi, cambia `tap_action`:

```yaml
tap_action:
  action: navigate
  navigation_path: '#consumi'
```

## Problemi comuni
- **"Nessuno attivo" anche con la lavatrice accesa:** l'ID non è giusto, oppure è un sensore di energia (kWh) invece che di potenza (W).
- **Un elettrodomestico resta acceso da spento:** in standby consuma più di `soglia_attivo`. Alza la soglia, per esempio a `15` o `20`.
- **La card non si aggiorna:** gli ID in `triggers_update` non sono gli stessi della lista `elettrodomestici`.
- **Le animazioni non si vedono:** il dispositivo ha "riduci movimento" attivo, e la card lo rispetta spegnendo le animazioni.
