# HANDOFF — Repository `firme` (immagini per le firme email Outlook)

> Leggere questo file all'inizio di ogni nuova sessione di lavoro su questo repository.
> Ultimo aggiornamento: 2 dicembre 2026.

## 1. A cosa serve questo repository

Il repository **https://github.com/forfed54-max/firme** è usato come **hosting pubblico delle immagini** (icone e loghi) inserite nelle **firme email di Outlook**.

Nella firma le immagini vengono richiamate tramite link diretti "raw" di GitHub, nel formato:

```
https://raw.githubusercontent.com/forfed54-max/firme/main/<percorso-del-file>
```

**Vincoli importanti**

- Il repository **deve restare pubblico**: se diventa privato, i destinatari delle email non vedono più le immagini.
- **Non rinominare né spostare i file**: i link sono già inseriti nelle firme e si romperebbero.
- Per cambiare un'immagine si **sovrascrive il file con lo stesso nome**, così i link restano validi. Outlook e GitHub possono mostrare la versione vecchia per qualche minuto (cache); di solito basta attendere o riaprire Outlook.

## 2. Branch

| Branch | Stato |
|---|---|
| `main` | Branch di riferimento, **il più completo**. Tutti i link delle firme puntano qui. |
| `ccr-60261a09-4zmt82` | Branch tecnico creato dalla prima sessione di lavoro. Tutto il suo contenuto è anche su `main`. |

**Da fare a cura dell'utente (al 2 dicembre 2026 non ancora fatto):**

1. Impostare `main` come branch predefinito: GitHub → repository → **Settings** → **General** → sezione **Default branch** → icona con le due frecce → scegliere `main` → **Update** → confermare.
2. Dopo, eliminare il branch `ccr-60261a09-4zmt82`: pagina del repository → selettore dei branch → **View all branches** → icona del cestino accanto al branch.

I link delle firme contengono già `main`, quindi queste operazioni non li rompono.

## 3. Struttura del repository

```
firme/
├── HANDOFF.md                       ← questo file
├── icone/                           ← icone firma SIRIO (azzurre)
│   ├── icona-telefono.png
│   ├── icona-email.png
│   ├── icona-luogo.png
│   └── icona-web.png
├── logo/                            ← logo SIRIO Gestioni Immobiliari
│   ├── logo-sirio.jpg               (originale)
│   ├── logo-sirio.png               (nero, grande)
│   ├── logo-sirio-firma.png         (nero, per la firma)
│   ├── logo-sirio-bianco.png        (bianco, grande)
│   └── logo-sirio-firma-bianco.png  (bianco, per la firma)
└── montorfano/                      ← firma Montorfano Holding e gruppo
    ├── icone/                       (icone nere)
    │   ├── icona-telefono.png
    │   ├── icona-email.png
    │   ├── icona-luogo.png
    │   └── icona-web.png
    └── logo/
        ├── logo-montorfano-firma.png
        ├── logo-abitare360-firma.png
        ├── logo-ennova-firma.png
        └── logo-esse-costruzioni-firma.png
```

## 4. Firma SIRIO Gestioni Immobiliari

### 4.1 Icone (cartella `icone/`)

- Origine: 4 PNG forniti dall'utente (telefono, email, luogo/indirizzo, web), 96×96 px, sfondo trasparente, in origine **neri**.
- **Scelta:** su richiesta dell'utente sono state **ricolorate in azzurro `#299FDB`**, mantenendo forma e trasparenza. I file neri sono stati sovrascritti con gli stessi nomi, quindi **i link non sono cambiati**. L'utente ha confermato che l'azzurro è corretto.
- Dimensione consigliata nella firma: **16–20 px** (il file è 96 px, così resta nitido sugli schermi ad alta risoluzione).

| Icona | Link |
|---|---|
| Telefono | https://raw.githubusercontent.com/forfed54-max/firme/main/icone/icona-telefono.png |
| Email | https://raw.githubusercontent.com/forfed54-max/firme/main/icone/icona-email.png |
| Luogo | https://raw.githubusercontent.com/forfed54-max/firme/main/icone/icona-luogo.png |
| Web | https://raw.githubusercontent.com/forfed54-max/firme/main/icone/icona-web.png |

### 4.2 Logo (cartella `logo/`)

Logo "SIRIO – Gestioni Immobiliari": sei barre orizzontali (alcune spezzate) sopra la scritta SIRIO e la dicitura GESTIONI IMMOBILIARI.

- **Originale** `logo-sirio.jpg`: JPG 668×898 px con **sfondo bianco**, inviato dall'utente e conservato così com'è.
- **PNG trasparenti**: ricavati dal JPG rendendo trasparente il bianco (la trasparenza dipende dalla luminosità di ogni pixel, così i bordi restano puliti senza alone bianco), con i margini bianchi in eccesso tagliati (10 px di margine trasparente).
  - Versione **nera** (colore `#231F20`) e versione **bianca** (`#FFFFFF`), con la stessa trasparenza.
  - Versione **grande**: 574×819 px.
  - Versione **firma**: 200×285 px, da mostrare a **100 px di larghezza** nella firma.

| File | Uso | Link |
|---|---|---|
| `logo-sirio-firma.png` | **Nero, per la firma (consigliato)** | https://raw.githubusercontent.com/forfed54-max/firme/main/logo/logo-sirio-firma.png |
| `logo-sirio.png` | Nero, grande | https://raw.githubusercontent.com/forfed54-max/firme/main/logo/logo-sirio.png |
| `logo-sirio-firma-bianco.png` | Bianco, per la firma | https://raw.githubusercontent.com/forfed54-max/firme/main/logo/logo-sirio-firma-bianco.png |
| `logo-sirio-bianco.png` | Bianco, grande | https://raw.githubusercontent.com/forfed54-max/firme/main/logo/logo-sirio-bianco.png |
| `logo-sirio.jpg` | Originale con sfondo bianco | https://raw.githubusercontent.com/forfed54-max/firme/main/logo/logo-sirio.jpg |

**Scelta / consiglio dato:** nella firma usare il **logo nero**. Outlook non passa da solo al logo bianco quando il destinatario usa la modalità scura, e la maggior parte delle email si legge su sfondo bianco, dove il logo bianco non si vedrebbe. La versione bianca resta disponibile per sfondi scuri.

## 5. Firma Montorfano Holding (cartella `montorfano/`)

Aggiunta il 20 novembre 2026 in un'altra sessione di lavoro (commit "Aggiungi cartella firma Montorfano Holding (loghi gruppo e icone nere)"). I dettagli di quella sessione non sono noti: qui sotto c'è solo lo stato dei file.

- **Icone nere**, 96×96 px, sfondo trasparente, stessi nomi delle icone SIRIO.
- **Loghi del gruppo** in PNG, già ridimensionati per la firma (60 px di altezza, tranne Montorfano).

| File | Dimensioni | Link |
|---|---|---|
| `icone/icona-telefono.png` | 96×96 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/icone/icona-telefono.png |
| `icone/icona-email.png` | 96×96 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/icone/icona-email.png |
| `icone/icona-luogo.png` | 96×96 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/icone/icona-luogo.png |
| `icone/icona-web.png` | 96×96 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/icone/icona-web.png |
| `logo/logo-montorfano-firma.png` | 240×231 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/logo/logo-montorfano-firma.png |
| `logo/logo-abitare360-firma.png` | 125×60 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/logo/logo-abitare360-firma.png |
| `logo/logo-ennova-firma.png` | 141×60 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/logo/logo-ennova-firma.png |
| `logo/logo-esse-costruzioni-firma.png` | 202×60 | https://raw.githubusercontent.com/forfed54-max/firme/main/montorfano/logo/logo-esse-costruzioni-firma.png |

## 6. Cronologia delle modifiche (branch `main`)

| Commit | Contenuto |
|---|---|
| `2ac4dc4` | Prime 4 icone PNG (nere) in `icone/` |
| `ffda94f` | Logo SIRIO originale JPG in `logo/` |
| `bbc18e6` | Logo SIRIO PNG trasparente nero (grande e firma) |
| `d237759` | Logo SIRIO PNG trasparente bianco (grande e firma) |
| `5cb1dba` | Icone SIRIO ricolorate in azzurro `#299FDB` |
| `31917b8` | Cartella `montorfano/` (icone nere e loghi del gruppo), da un'altra sessione |
| (questo) | Aggiunto `HANDOFF.md` |

## 7. Come lavorare sul repository (note per chi riprende)

- Lavorare sempre partendo dall'ultima versione di `main`: `git fetch origin && git merge --ff-only origin/main`. `main` può ricevere commit anche da altre sessioni, come è successo con `montorfano/`.
- Per pubblicare: `git push origin HEAD:main`. Finché esiste il branch tecnico, aggiornarlo con `git push origin HEAD:ccr-60261a09-4zmt82`, oppure lasciarlo com'è se l'utente decide di eliminarlo.
- Dopo ogni caricamento, verificare che i link rispondano `200`:
  ```bash
  curl -s -o /dev/null -w "%{http_code}\n" https://raw.githubusercontent.com/forfed54-max/firme/main/<percorso>
  ```
- Per lavorare sulle immagini è stato usato Python con la libreria Pillow:
  - **Ricolorare un'icona** mantenendo la trasparenza: tenere il canale alfa e sostituire il colore RGB.
  - **Togliere lo sfondo bianco** a un logo scuro: alfa = 255 − luminosità (con soglie per pulire il rumore del JPG), poi ritaglio sul contenuto.
- Convenzione dei nomi: `icona-<tipo>.png` e `logo-<azienda>[-firma][-bianco].png`. Una nuova azienda o un nuovo gruppo va in una sottocartella dedicata (come `montorfano/`).

## 8. Punti aperti

- [ ] L'utente deve impostare `main` come branch predefinito su GitHub (al 2 dicembre 2026 è ancora `ccr-60261a09-4zmt82`); in alternativa può chiedere a Claude di farlo.
- [ ] Facoltativo: dopo il punto precedente, eliminare il branch `ccr-60261a09-4zmt82`.
- Nessuna altra richiesta in sospeso: le icone azzurre SIRIO sono confermate dall'utente.
