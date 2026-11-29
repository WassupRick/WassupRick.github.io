# wassuprick.github.io

Il sito di Riccardo Rizzo: https://wassuprick.github.io

## Come aggiornarlo

**Il modo più semplice:** apri https://wassuprick.github.io/scrivi/, compila il modulo e premi il pulsante: si apre GitHub con il file pronto, basta fare *Commit changes*. Dopo circa un minuto il sito è aggiornato.

**A mano, da GitHub:**

- **Nuovo articolo:** crea un file in `_posts/` chiamato `AAAA-MM-GG-titolo.md`:

  ```
  ---
  title: "Titolo dell'articolo"
  date: 2026-12-01 10:00:00 +0100
  sommario: "Una o due righe per la scheda in home."
  ---

  Testo in Markdown. Riga vuota = nuovo paragrafo.

  ## Un titoletto

  > Una citazione
  ```

- **Nuovo rimando a un articolo pubblicato altrove:** crea un file in `_data/rimandi/` (es. `2026-12-01-titolo.yml`):

  ```
  titolo: "Titolo dell'articolo"
  link: "https://..."
  testata: "Nasce, Cresce, Ignora"
  data: 2026-12-01
  ```

  Se la testata è *Nasce, Cresce, Ignora*, *GameCVLT* o *ODG Magazine* il rimando finisce nella sua scheda; un nome nuovo crea una nuova scheda.

- **Modificare o eliminare:** apri il file su GitHub, matita per modificarlo, oppure `…` → *Delete file*.

## File principali

- `index.html` – la home
- `articles.json` – l'archivio dei 724 articoli raccolti da Nasce, Cresce, Ignora, GameCVLT e ODG Magazine
- `_layouts/articolo.html` – l'aspetto della pagina di un articolo
- `assets/style.css`, `assets/photo.jpg` – stile e foto
