# ALLEVANDO Smart Breeding – integrazione multilingua

Copia del gestionale ricevuto il 27/12/2026, con modulo i18n condiviso e integrazione della localizzazione nell'esportazione PDF.

## Lingue
Italiano (predefinito), English, Español, Français, Deutsch e Português.

## Funzionamento
- Il selettore lingua viene inserito nelle pagine HTML incluse.
- La preferenza viene salvata nel browser con la chiave `allevando_language_v1`.
- Le pagine coppia e covata caricano il modulo anche quando sono aperte direttamente tramite Smart Card NFC.
- Il modulo traduce esclusivamente i testi corrispondenti alle chiavi presenti nei dizionari; le stringhe non presenti restano nella lingua originale.
- L'esportazione PDF usa la lingua selezionata per intestazioni, titoli, intestazioni tabella, messaggi di esportazione e formattazione della data.
- I valori dei dati provenienti dal database e inseriti dall'allevatore non vengono inviati nuovamente né modificati da questo modulo.

## File aggiunti e modificati
- `js/i18n.js`: selettore, persistenza della lingua e dizionari.
- `js/app.js`: collegamento della lingua selezionata ai testi e alle intestazioni dell'esportazione PDF.
- `css/style.css`: stile del selettore.
- Le sei pagine HTML caricano il modulo condiviso.

## Percorsi
I file sono collocati nei percorsi attesi dai riferimenti HTML: `index.html`, `coppia.html`, `covata.html`, `nfc.html`, `recupero-password.html`, `nuova-password.html`, `js/` e `css/`.

## Verifiche eseguite
- Controllo sintattico Node.js di `js/app.js` e `js/i18n.js`.
- Verifica del caricamento di `js/i18n.js` in tutte le sei pagine.
- Verifica della presenza dei percorsi applicativi e della struttura ZIP.

## Limiti da considerare prima della pubblicazione
Non è stato possibile eseguire un collaudo browser end-to-end con sessione Supabase reale. Le traduzioni sono dizionari espliciti: ogni messaggio dinamico non presente nel dizionario resta in italiano. È quindi necessario provare i flussi autenticati e controllare visivamente i testi di genealogia/consanguineità, gli stati dinamici e l'intero PDF con dati reali di test prima di pubblicare.

Nessuna modifica al database, alle policy RLS, alle funzioni SQL o ai valori salvati in Supabase è inclusa.
