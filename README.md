# ALLEVANDO Smart Breeding – integrazione multilingua

Copia del gestionale ricevuto il 27/12/2026, con modulo i18n condiviso e integrazione della localizzazione nell'esportazione PDF.

## Lingue
Italiano (predefinito), English, Español, Français, Deutsch e Português.

## Funzionamento
- Il selettore lingua viene inserito nelle cinque pagine multilingua: dashboard, coppia, covata e recupero/impostazione password.
- La preferenza viene salvata nel browser con la chiave `allevando_language_v1`.
- Le pagine coppia e covata caricano il modulo anche quando sono aperte direttamente tramite Smart Card NFC; la lingua scelta resta salvata nel browser.
- Il modulo traduce esclusivamente i testi corrispondenti alle chiavi presenti nei dizionari; le stringhe non presenti restano nella lingua originale.
- L'esportazione PDF usa la lingua selezionata per intestazioni, titoli, intestazioni tabella, messaggi di esportazione e formattazione della data.
- I valori dei dati provenienti dal database e inseriti dall'allevatore non vengono inviati nuovamente né modificati da questo modulo.

## File aggiunti e modificati
- `js/i18n.js`: selettore, persistenza della lingua e dizionari.
- `js/app.js`: collegamento della lingua selezionata ai testi e alle intestazioni dell'esportazione PDF.
- `css/style.css`: stile del selettore.
- Le pagine `index.html`, `coppia.html`, `covata.html`, `recupero-password.html` e `nuova-password.html` caricano il modulo condiviso. `nfc.html` resta intenzionalmente in italiano e non carica il modulo multilingua.

## Percorsi
I file sono collocati nei percorsi attesi dai riferimenti HTML: `index.html`, `coppia.html`, `covata.html`, `nfc.html`, `recupero-password.html`, `nuova-password.html`, `js/` e `css/`.

## Verifiche eseguite
- Controllo sintattico Node.js di `js/app.js` e `js/i18n.js`.
- Verifica del caricamento di `js/i18n.js` nelle cinque pagine multilingua e dell’esclusione di `nfc.html`, che resta in italiano.
- Audit dei testi statici delle cinque pagine, dei messaggi applicativi dinamici e delle etichette PDF nelle cinque lingue aggiuntive.
- Controllo della sintassi JavaScript e dei collegamenti agli script.

## Limiti da considerare prima della pubblicazione
Non è stato possibile eseguire un collaudo browser end-to-end con sessione Supabase reale. Le traduzioni sono gestite tramite dizionari espliciti, con supporto anche ai messaggi dinamici che aggiungono valori (ad esempio percentuali, numeri e dettagli di errore). L’audit statico e dei messaggi presenti nel codice non ha rilevato stringhe applicative non tradotte, salvo termini tecnici o valori che devono restare invariati. Non è stato possibile eseguire un collaudo browser end-to-end con una sessione Supabase reale: prima della pubblicazione è quindi necessario verificare i flussi autenticati e l’esportazione PDF con dati di test.

Nessuna modifica al database, alle policy RLS, alle funzioni SQL o ai valori salvati in Supabase è inclusa.
