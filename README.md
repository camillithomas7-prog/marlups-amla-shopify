# MARLUPS — Tema Shopify "Amla Estratto di Superfrutto"

Tema Shopify completo in italiano per il prodotto **Amla Estratto di Superfrutto** del brand MARLUPS.

## Collegare a Shopify
1. Shopify Admin → **Negozio online → Temi → Aggiungi tema → Collega da GitHub**
2. Seleziona questo repository e il ramo `main`
3. Imposta il tema come pubblicato quando sei pronto

Ogni push su `main` si sincronizza automaticamente con il tema.

## Importare il prodotto
Carica `marlups-amla-prodotto.csv` da **Prodotti → Importa**.
Crea un prodotto con 3 varianti (1 confezione / 2+1 / 3+2) e 8 immagini.
L'handle deve restare `amla-estratto-di-superfrutto`: è quello referenziato dalla sezione.

## Struttura
- `layout/theme.liquid` — layout base (font, CSS, JS)
- `sections/marlups-amla.liquid` — sezione unica della pagina prodotto
- `snippets/marlups-*.liquid` — markup diviso per blocco (header, offerta, recensioni, FAQ, timeline, footer…)
- `assets/` — immagini, font, CSS del tema, jQuery + slick
- `templates/product.json` — usa la sezione `marlups-amla`
- `templates/index.json` — stessa sezione anche in home

## Come funziona il blocco offerta
`snippets/marlups-03-product.liquid` cicla su `p.variants`: prezzi, prezzi barrati
e risparmi arrivano da Shopify, non sono hardcoded. Le immagini dei bundle e le
etichette ("Il Più Scelto", "Spedizione Gratuita") si configurano dalle impostazioni
della sezione nel personalizzatore.

Aggiungere al carrello svuota il carrello, aggiunge la variante scelta e va al checkout.

## Note
- Nessun abbonamento: solo acquisto singolo (evita il blocco `requires_selling_plan`).
- Contenuti e immagini in italiano; il claim "Prodotto in UE" sostituisce "Made in the USA".
