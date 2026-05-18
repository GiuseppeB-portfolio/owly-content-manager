# Owly Content Manager — Sistema Python OOP per la gestione dei contenuti didattici

> Applicazione Python orientata agli oggetti per la gestione di contenuti didattici di una piattaforma SaaS in ambito education. Implementa CRUD completo, ricerca, filtraggio avanzato, statistiche e CLI interattiva, con separazione netta tra modello, business logic e presentazione.

[![python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](#) [![paradigm](https://img.shields.io/badge/paradigm-OOP%20%2B%20Dataclass-blue)](#) [![status](https://img.shields.io/badge/status-completato-success)](#)

---

## 🎯 Contesto

**Owly** è una piattaforma SaaS in ambito education (cliente ipotetico ma realistico), pensata per supportare scuole primarie con contenuti didattici, esercizi interattivi e strumenti di comunicazione scuola-famiglia. Il team è composto da 55 persone, i contenuti seguono i programmi ministeriali e includono accessibilità (LIS, lingua dei segni italiana). Ogni anno l'1% del fatturato è destinato a fornire tablet e accesso gratuito alla piattaforma a scuole in zone svantaggiate.

Il backend della piattaforma deve gestire una collezione crescente di contenuti didattici (lezioni, esercizi, quiz, materiali) catalogati per argomento, corso, livello di difficoltà e durata. Questo progetto sviluppa la componente Python di **gestione del catalogo contenuti**: il nucleo dati e le operazioni che alimentano l'esperienza utente per docenti e studenti.

---

## 🧩 Obiettivo del progetto

Costruire un sistema Python che permetta a un docente o a un amministratore di Owly di:

1. **Registrare nuovi contenuti didattici** con validazione robusta e gestione dei duplicati
2. **Cercare e filtrare** la collezione su singolo attributo o su criteri multipli simultanei
3. **Ordinare** i contenuti secondo logiche diverse (didattiche, cronologiche, di complessità)
4. **Generare statistiche** aggregate per supportare decisioni di pianificazione editoriale
5. **Eliminare** contenuti obsoleti in modo controllato

Il tutto attraverso un'interfaccia CLI interattiva pensata come prototipo per una futura UI web.

---

## 🏗️ Architettura del codice

Il progetto adotta una **separazione a tre strati**, ispirata al pattern Model-View-Controller adattato al contesto:

```
┌──────────────────────────────────────────────────────────┐
│                    LIVELLO PRESENTAZIONE                 │
│  menu_navigazione()   →   I/O utente, CLI interattiva   │
│  _stampa_contenuto()  _stampa_statistiche()             │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│                  LIVELLO BUSINESS LOGIC                  │
│  ContentManager       →   CRUD, ricerca, filtri, stats   │
│  - registra_contenuto()    - genera_statistiche()        │
│  - ricerca_semplice()      - ordina_contenuti_per()      │
│  - filtraggio_avanzato()   - elimina_contenuto()         │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│                     LIVELLO MODELLO                      │
│  @dataclass ContenutoDidattico  → tipi forti, immutable  │
│  TIPI_CONTENUTO_VALIDI: frozenset                        │
└──────────────────────────────────────────────────────────┘
```

Questa separazione permette di sostituire il livello di presentazione (CLI → API REST → UI web) senza toccare la business logic, e di testare ogni livello in isolamento.

---

## 📐 Scelte di design

### Dataclass invece di classe tradizionale

Il modello `ContenutoDidattico` è implementato come `@dataclass`, che fornisce automaticamente `__init__`, `__repr__` e `__eq__` con type hints espliciti:

```python
@dataclass
class ContenutoDidattico:
    id: int
    titolo: str
    argomento: str
    corso: str
    tipo_contenuto: str
    livello_difficolta: int  # 1-5
    durata_minuti: int
    data_creazione: datetime
```

Vantaggi: meno boilerplate, tipi documentati nel codice, supporto IDE migliore.

### `frozenset` per gli enum

I tipi di contenuto validi sono definiti come `frozenset`:

```python
TIPI_CONTENUTO_VALIDI: frozenset = frozenset({"lezione", "esercizio", "quiz", "materiale"})
```

Scelta non casuale: immutable per design (nessuno può modificarli a runtime per errore), lookup O(1), e leggibile come "set di costanti".

### Normalizzazione prima della validazione

Ogni input passa per uno strato di normalizzazione (`strip()`, `upper()` per corso, `lower()` per tipo) **prima** di essere validato. Questo evita errori dovuti a spazi accidentali o capitalizzazione inconsistente ("2a" e "2A" sono lo stesso corso).

### Gestione duplicati con flag opzionale

Invece di un comportamento rigido, `registra_contenuto` accetta un flag `aggiorna_se_duplicato`. Default `False` (errore esplicito), opzionale `True` (overwrite controllato). Pattern comune nelle API mature: dare al chiamante il controllo, non assumere intenzioni.

### Validazione layered

Ogni operazione valida in cascata: campi obbligatori → enum → range numerici → tipi. Quando un input fallisce, il `ValueError` sollevato contiene un messaggio specifico ("Il livello difficolta deve essere tra 1 e 5"), non un generico "input invalido".

---

## 🔍 Funzionalità implementate

| Funzionalità | Metodo | Note |
|---|---|---|
| Registrazione contenuti | `registra_contenuto()` | Con validazione, normalizzazione, gestione duplicati |
| Lettura completa | `get_tutti_i_contenuti()` | Restituisce snapshot della collezione |
| Lettura singola | `get_contenuto_dettagliato(id)` | Lookup per ID con `next()` generator |
| Ricerca semplice | `ricerca_semplice(criterio, valore)` | Partial match case-insensitive su un attributo |
| Filtraggio avanzato | `filtraggio_avanzato(**criteri)` | Multi-criterio con `**kwargs`, supporta range |
| Ordinamento | `ordina_contenuti_per(criterio)` | 5 criteri, ASC o DESC pre-impostati per chiarezza didattica |
| Statistiche aggregate | `genera_statistiche()` | Conteggi, medie, top-5 argomenti/tipi con `Counter` |
| Eliminazione | `elimina_contenuto(id)` | Restituisce titolo eliminato o `None` |

---

## 💻 Esempio di codice — Statistiche aggregate

La funzione `genera_statistiche` è quella che meglio rappresenta lo stile del progetto: dichiarativa, type-safe, e basata sulle astrazioni giuste della standard library (`Counter`, `max` con `key`).

```python
def genera_statistiche(self) -> Dict[str, Any]:
    contents = self.contenuti_didattici
    if not contents:
        return {}

    num_contenuti = len(contents)
    durata_totale = sum(c.durata_minuti for c in contents)
    durata_media = durata_totale / num_contenuti

    contenuto_recente = max(contents, key=lambda c: c.data_creazione)

    argomenti = Counter(c.argomento for c in contents)
    tipi = Counter(c.tipo_contenuto for c in contents)

    difficolta_media = sum(c.livello_difficolta for c in contents) / num_contenuti

    return {
        "num_totale": num_contenuti,
        "durata_totale": durata_totale,
        "durata_media": durata_media,
        "contenuto_recente": contenuto_recente,
        "argomenti_frequenti": argomenti.most_common(5),
        "tipi_frequenti": tipi.most_common(5),
        "difficolta_media": difficolta_media
    }
```

> Nota: l'uso di `Counter.most_common(5)` evita l'implementazione manuale di un ranking. Lo stesso vale per `max(..., key=lambda)` invece di un loop. Il codice resta breve, ma non perde leggibilità.

---

## 🧪 Test inline inclusi

Il notebook include una suite di test esegui-e-verifica che copre i casi critici:

- **Validazione enum:** tipo `"video"` non ammesso → `ValueError` atteso
- **Normalizzazione automatica:** `"QUIZ"` salvato come `"quiz"`, `"2a"` come `"2A"`
- **Gestione duplicati senza flag:** secondo inserimento → `ValueError`
- **Gestione duplicati con flag:** secondo inserimento → aggiornamento attributi verificato
- **Eliminazione ID inesistente:** ritorna `None`, non solleva eccezione
- **Eliminazione ID negativo:** solleva `ValueError`

I test sono pensati come *smoke test* leggibili dal docente o dal revisore, non come unit test formali (suggerimento in "Limiti e prossimi passi").

---

## ▶️ Demo — Output di esempio

Esecuzione della demo nel notebook (12 contenuti registrati su 5 corsi e 4 argomenti):

```
================================================================================
STATISTICHE SULLA COLLEZIONE
================================================================================

  Numero totale di contenuti: 12
  Durata totale: 400 minuti (6h 40m)
  Durata media: 33.3 minuti

  Contenuto più recente (basato su data):
  - Problemi matematici avanzati (06/02/2026)

  Argomento più frequente:
  - Matematica: 5 contenuti

  Difficoltà media: 2.8 su 5.0
================================================================================
```

---

## 📁 File del repository

```
.
├── notebook.ipynb              → notebook Jupyter con codice, test inline e demo
└── README.md                   → questo file
```

> Il progetto è strutturato come singolo notebook auto-contenuto per facilitare la valutazione. Una refactorizzazione naturale in moduli `models.py`, `manager.py`, `cli.py` è prevista come prossimo passo (vedi sotto).

---

## 🚀 Come eseguire

**Requisiti:** Python 3.10+ (per il supporto pieno di `frozenset` con type hint), Jupyter o VS Code con estensione Jupyter.

```bash
# 1. Clona il repository
git clone https://github.com/GiuseppeB-portfolio/owly-content-manager.git
cd owly-content-manager

# 2. (Opzionale) Crea un ambiente virtuale
python -m venv venv
source venv/bin/activate    # Linux/Mac
# venv\Scripts\activate     # Windows

# 3. Apri il notebook
jupyter notebook notebook.ipynb
```

Il notebook è auto-contenuto e non richiede installazioni di dipendenze esterne — utilizza solo la standard library di Python (`datetime`, `collections`, `typing`, `dataclasses`).

Per avviare il **menu interattivo CLI**, decommentare l'ultima riga del notebook:

```python
menu_navigazione(manager)
```

---

## 🛠️ Stack tecnico

- **Linguaggio:** Python 3.10+
- **Paradigma:** OOP con `@dataclass`
- **Librerie:** solo standard library (`datetime`, `collections.Counter`, `typing`, `dataclasses`)
- **Pattern:** separazione modello / business logic / presentazione, validazione layered, defensive programming
- **Type system:** type hints completi con `Optional`, `List`, `Dict`, `Union`

---

## ⚠️ Limiti e prossimi passi

Il progetto attuale è una **prova di architettura** in singolo notebook. Le evoluzioni naturali in ottica produzione sono:

**Persistenza dei dati.** Attualmente i contenuti vivono in memoria e si perdono al riavvio. Step successivo: serializzazione su JSON o SQLite, in modo che lo stato sopravviva tra sessioni.

**Refactoring in moduli Python.** Il notebook va bene per consegna e demo, ma in produzione il codice andrebbe organizzato come pacchetto:

```
src/
├── models.py        → ContenutoDidattico, costanti
├── manager.py       → ContentManager
├── cli.py           → menu_navigazione, helper di stampa
└── __init__.py
```

**Unit test formali.** Gli smoke test inline funzionano per validazione manuale, ma andrebbero portati in una suite `pytest` con fixture e parametrizzazione, integrata in CI/CD.

**API REST.** Per integrare il Content Manager nella piattaforma SaaS reale di Owly, lo strato CLI andrebbe sostituito da un'API REST (FastAPI sarebbe la scelta naturale, viste le type hint già presenti — `pydantic` può ereditare il modello quasi senza modifiche).

**Estensione del modello.** Funzionalità mancanti per uso produttivo: gestione dei docenti autori, gestione del tagging gerarchico (es. "Matematica > Aritmetica > Numeri naturali"), versioning dei contenuti, supporto multilingua per accessibilità LIS.

---

## 💡 Cosa dimostra questo progetto

Sul piano tecnico, il progetto documenta:

- Padronanza di **Python moderno** (3.10+): dataclass, type hints, pattern Pythonic con generator expressions
- Capacità di **progettare architetture pulite** anche su problemi piccoli, con separation of concerns esplicita
- **Defensive programming**: validazione, normalizzazione, gestione duplicati, messaggi di errore specifici
- Attenzione alla **manutenibilità**: docstring complete, naming consistente, codice auto-documentante
- Comprensione dei **trade-off** tra semplicità (notebook) e produzione (moduli + persistenza + test)

---

*Progetto Python sviluppato per Owly, cliente ipotetico nel settore EdTech. Parte del [portfolio di Giuseppe Bianco](https://github.com/GiuseppeB-portfolio), Data Analyst con formazione continua su Python e ML applicati al business.*
