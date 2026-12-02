# howtoitaliano — prima versione

## Pubblicazione su GitHub Pages
1. Estrai lo ZIP. Crea un repository pubblico su GitHub, ad esempio `howtoitaliano.github.io` se il tuo username è `howtoitaliano`, oppure `howtoitaliano` con qualsiasi username.
2. Carica **il contenuto** della cartella (non la cartella che lo contiene). Conserva tutte le sottocartelle, incluse quelle che iniziano con `_`. Puoi trascinare i file e le cartelle nella pagina Add file > Upload files; in alternativa usa GitHub Desktop.
3. Se il repository è `USERNAME.github.io`, lascia `baseurl: ''`. Per un repository chiamato `howtoitaliano` che non è il sito utente, imposta `baseurl: '/howtoitaliano'` in `_config.yml`.
4. In Settings > Pages, scegli Deploy from a branch, main, / (root), Save. Controlla la scheda Actions per eventuali errori di build.
5. Apri l'indirizzo mostrato in Settings > Pages.

## Personalizzazione
- Il logo attuale è tipografico provvisorio; la grafica della home è in CSS, non è la sirena originale. Sostituisci il blocco `.brand` in `_layouts/default.html` con un'immagine del logo, e `.heroart` in `index.html` con la mascotte. Carica le immagini in `assets/img/`.
- Inserisci il tuo font WOFF2 (se hai diritto di distribuirlo) in `assets/fonts/` e aggiungi al CSS `@font-face { font-family: HowTo; src: url('../fonts/nome.woff2') format('woff2'); font-display: swap; }` e applica `font-family: HowTo, sans-serif` ai titoli. Mantieni un font leggibile nei testi lunghi.
- In `_config.yml` inserisci email e URL completi di Instagram e Facebook; i link compariranno automaticamente.
- Modifica `chi-sono/index.md` con la biografia approvata dall'autrice.
- La palette è provvisoria: crema, verde, pesca, giallo, lilla.

## Nuova risorsa
Carica il PDF in `assets/materiali/`, l'immagine in `assets/img/`, crea `_risorse/nome.md` copiando un esempio. Modifica title, level (Pre-A1/A1/A2/B1/B2/C1/C2), category, description, image (es. `/assets/img/nome.png`), download (es. `/assets/materiali/nome.pdf`). Il catalogo si aggiorna automaticamente. Usa un singolo livello per risorsa; le categorie sono ricavate dai materiali. Non inserire dati personali degli studenti.

## Nuovo articolo
Crea `_posts/AAAA-MM-GG-titolo.md` con front matter `layout: post` e `title: ...`, poi scrivi in Markdown. Usa la data corrente o passata. I post futuri non sono visibili per impostazione predefinita.

## Prima di pubblicare
Sostituisci o elimina le tre risorse e l'articolo dimostrativi. La scheda natalizia include solo un TXT, non le flashcard originali. I pulsanti social condividono la pagina; i profili personali non sono inventati. Non c'è un modulo con backend: la pagina contatti usa mailto quando configurata. Il repository pubblico espone tutti i file, quindi non caricare dati riservati o materiali che non vuoi distribuire.

## Anteprima locale (opzionale)
Con Ruby e Bundler installati: `bundle install` e `bundle exec jekyll serve`. Apri l'indirizzo indicato nel terminale. GitHub Pages esegue la build automaticamente.
