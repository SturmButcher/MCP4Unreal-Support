# Supporto MCP4Unreal

Questo è il repository di supporto pubblico e ufficiale per MCP4Unreal.

**Lingue:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Supportato: MCP4Unreal 1.0.1 per Unreal Engine 5.8 su Windows x64, solo editor. Altre versioni del motore, altre piattaforme e giochi pacchettizzati non sono supportati.

## Documentazione

Questo repository non ospita le guide. La documentazione è inclusa nel plugin, nella sua cartella `Docs`: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: requisiti, installazione e attivazione del plugin, l’endpoint dell’editor, il bridge STDIO, verifica della configurazione, aggiornamento e disinstallazione.
- `QUICK_START.md`: le tue prime chiamate: un controllo di stato, l'elenco di strumenti e attori, l'anteprima di una modifica e l'esecuzione di un flusso dimostrativo.
- `CLIENT_SETUP.md`: come collegare un client MCP tramite Streamable HTTP o STDIO, il token di autenticazione, i modelli per i client, la verifica e i problemi di connessione più comuni.
- `COMPATIBILITY.md`: il motore e la piattaforma supportati, i trasporti e i client coperti, e note sui moduli opzionali.
- `LIMITATIONS.md`: ciò che la versione 1.0.1 non copre e l'ambito di ogni area di strumenti.
- `SECURITY.md`: la guida alla sicurezza del plugin: il token di autenticazione, l'impostazione predefinita solo loopback, i limiti di frequenza, l'esecuzione di Python, i blocchi di conferma e la privacy dei report di supporto.
- `TROUBLESHOOTING.md`: sintomi comuni con cause e soluzioni, e come esportare un pacchetto di supporto.
- `EXAMPLES.md`: esempi completi che usano gli strumenti forniti con il plugin.

## Prima di aprire una issue

1. Verifica le versioni di MCP4Unreal e Unreal Engine.
2. Cerca tra le issue esistenti e riproduci il problema con il progetto o i passaggi più semplici possibili.
3. Usa il modulo per [segnalare un bug](../../issues/new?template=bug_report.yml&language=Italiano) o [richiedere una funzionalità](../../issues/new?template=feature_request.yml&language=Italiano).
4. Puoi scrivere in italiano; non serve tradurre la segnalazione in inglese.

In Unreal Editor, l’azione **Apri issue GitHub** (nelle Preferenze dell’editor sotto MCP4Unreal, nelle azioni rapide di Stato MCP e nella finestra mostrata dopo un arresto anomalo) apre il modulo di segnalazione bug nel browser dopo la tua conferma. Precompila la lingua, la versione di MCP4Unreal, la versione di Unreal Engine, la versione di Windows e un riepilogo. Controlla questi campi e aggiungi il resto. Non viene inviato nulla automaticamente.

## Informazioni da includere

- La versione di MCP4Unreal e la versione o build di Unreal Engine.
- La versione di Windows, il client MCP che usi e la modalità di connessione (Streamable HTTP o STDIO).
- Il nome esatto dello strumento, se lo conosci.
- Passaggi di riproduzione chiari, il comportamento previsto e quello effettivo.
- Se una chiamata non riuscita ha segnalato `possibly_applied`.
- Il codice e il messaggio di errore della risposta dello strumento, e i parametri della richiesta inviata (rimuovi prima token, percorsi privati e nomi privati).
- Se la risposta conteneva `truncated` o un rifiuto.
- Un breve estratto di log con i dati sensibili oscurati, solo quando è pertinente.
- Facoltativo: un pacchetto di supporto locale sanificato. Nel tuo client MCP esegui `diagnostics.preview_support_bundle` e controlla il risultato, poi esegui `diagnostics.export_support_bundle {"confirm_mutation": true}`. Lo zip viene scritto in `Saved/MCP4Unreal/SupportBundles` nel tuo progetto. Se allegi un pacchetto controllato, indicane il `bundle_id`.

## Protezione dei dati

Non pubblicare token di autenticazione, prompt privati, dettagli di progetti non pubblicati, credenziali, endpoint privati, percorsi assoluti, minidump o pacchetti di supporto non controllati. MCP4Unreal non deve creare issue o caricare pacchetti automaticamente. Controlla testo precompilato e allegati prima dell’invio.

Per una vulnerabilità di sicurezza, segui [SECURITY.md](SECURITY.md) senza aprire una issue pubblica.
