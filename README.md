ALLEVANDO Smart Breeding - correzioni multilingua

File da sostituire nella repository di test:
- js/i18n.js
- js/app.js
- css/style.css
- coppia.html
- covata.html

Non sono inclusi index.html, nfc.html, config.js e supabase.js perché non sono stati modificati.
La pagina nfc.html resta esclusa dal multilingua e in italiano.

Modifiche incluse:
- integrazioni e correzioni dei dizionari nelle cinque lingue aggiuntive;
- etichette accessibili del selettore lingua tradotte;
- traduzione degli attributi placeholder anche nelle textarea;
- correzioni alle etichette e ai valori statici dell'esportazione PDF;
- controllo preventivo del numero anello completo (RNA-anno-numero) prima dell'inserimento di un pullo;
- riserva di spazio superiore per evitare che il selettore copra le intestazioni;
- coefficienti visualizzati con separatore decimale punto.

Verifiche eseguite:
- node --check su i18n.js e app.js;
- controllo sintattico degli script inline di coppia.html e covata.html.

Limiti:
- non è stato eseguito un collaudo browser end-to-end con sessione Supabase;
- il controllo duplicati è preventivo lato client e si basa sulle righe visibili tramite RLS; non sostituisce un vincolo UNIQUE nel database e non protegge da inserimenti simultanei;
- i campi data nativi possono seguire anche le impostazioni locali del browser/dispositivo, oltre all'attributo lang della pagina;
- il contenuto inserito dall'allevatore (specie, mutazioni, note, provenienza e identificativi) non viene tradotto.
