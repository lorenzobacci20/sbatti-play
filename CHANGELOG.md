# 0.7.2-alpha.1

- Primo scaricamento compresso con Brotli e decodificato dal loader di Unity: non serve alcuna intestazione speciale del server.
- Nuova partita e Continua restituiscono il controllo quando sono pronti terreno, collisioni ed edifici vicini alla posizione ripristinata; l'avanzamento mostrato è quello reale.
- Se un dettaglio non arriva, dopo un'attesa limitata si gioca comunque; durante il caricamento dal titolo si può annullare senza toccare il salvataggio.
- Conservati mondo, missioni, checkpoint, salvataggi e comportamento di R.

Problemi noti:

- Candidata AOI-002: perimetro operativo sperimentale, non accettato; AOI-001 resta non accettata e non dichiarata completa.
- Nel territorio nuovo tipologie, facciate, altezze e arredi sono stimati dalle regole di San Mariano, senza schede o correzioni locali; i lotti non seguono la cartografia catastale.
- Al raccordo fra Via Corcianese e il passo carraio a est (584, 330) restano un dislivello ereditato e un gradino di circa 10 cm.
- Il territorio lontano arriva mentre giochi: richiede un server che serva anche la cartella StreamingAssets della versione. Con una connessione lenta gli edifici oltre il primo isolato compaiono dopo terreno e strade.
- «Il treno sotto il ponte»: «Aspetta il prossimo treno» c’è solo da tastiera (T) e controller (X); sui telefoni il treno passa da solo, fino a circa 4 minuti. Testi provvisori.
- R riporta al checkpoint ma non corregge l’incastro dell’auto segnalato nel collaudo; il recupero diretto c’è solo da tastiera (su telefono e controller resta Pausa → Recupera).
- Le quote dell'arco nord della rotatoria di Via Verdi e Via Corcianese sono stimate. Nel territorio nuovo restano gradini, accessi incompleti e alcuni marciapiedi stretti.
- Il collaudo su telefoni e Safari è ancora aperto. La build è verificata con Chrome desktop su Mac.
- Nel cortile di Via Bernini (c-2_4) l'uscita in auto richiede due tempi e la manovra può toccare i muri.
- Camminando contro un'auto in sosta, Gabri può spostarla di qualche centimetro.
- Alcuni bordi tra pavimentazione e prato mostrano ancora linee sottili, piccoli gradini o un contorno a dente. A nord-est restano alcuni gradini vicino al cavalcavia e ai lati della rampa del parcheggio sopraelevato.
- Il piano terra coperto del parcheggio sopraelevato non è ricostruito. Facciate, lotti, piazzali e arredi sono in parte stimati. Il cavalcavia è ricostruito e le pendenze dipendono dal modello CNR a 5 m.
- F9 raccoglie segnalazioni soltanto nel collaudo locale. Sul sito usa i moduli GitHub o copia la scheda da inviare in privato.
- Il salvataggio appartiene al profilo del browser. Cancellare i dati del sito elimina il salvataggio.

# 0.5.5-alpha.1

- Nuova attività «Il treno sotto il ponte» (SIDE_007): dopo «Solo un passaggio» Nico chiede una foto del treno dal cavalcavia di Via Verdi. T (X sul controller) fa passare il prossimo treno.
- R durante la partita riporta al checkpoint, senza perdere i progressi della missione.
- GIS-013L completa la rotatoria di Via Verdi e Via Corcianese a nord-est: arco nord, isola e rami a nord, prima tagliati dal confine del mondo e chiusi da un muro invisibile. Da Via Corcianese si raggiunge Via Verdi girando nel senso di marcia.
- Il sito serve solo questa versione: le Alpha precedenti non sono più giocabili qui, i loro file restano nei tag Git della distribuzione. Le anteprime SIDE_007 rimandano a questa pagina.
- Conservati la missione di Nico, i salvataggi locali della 0.5.4 e il cavalcavia di Via Verdi con ferrovia e treno scenografico.

Problemi noti:

- «Il treno sotto il ponte»: «Aspetta il prossimo treno» c’è solo da tastiera (T) e controller (X); sui telefoni il treno passa da solo, fino a circa 4 minuti. Testi provvisori.
- R riporta al checkpoint ma non corregge l’incastro dell’auto segnalato nel collaudo; il recupero diretto c’è solo da tastiera (su telefono e controller resta Pausa → Recupera).
- I rami a nord della rotatoria di Via Verdi e Via Corcianese finiscono dopo 15–24 m contro il confine del mondo; le quote dell’arco nord sono stimate e oltre la rotatoria il prato è uniforme.
- Il collaudo su telefoni e Safari è ancora aperto. La build è verificata con Chrome desktop su Mac.
- Nel cortile di Via Bernini (c-2_4) l'uscita in auto richiede due tempi e la manovra può toccare i muri.
- Camminando contro un'auto in sosta, Gabri può spostarla di qualche centimetro.
- Alcuni bordi tra pavimentazione e prato mostrano ancora linee sottili, piccoli gradini o un contorno a dente. A nord-est restano alcuni gradini vicino al cavalcavia e ai lati della rampa del parcheggio sopraelevato.
- Il piano terra coperto del parcheggio sopraelevato non è ricostruito. Facciate, lotti, piazzali e arredi sono in parte stimati. Il cavalcavia è ricostruito e le pendenze dipendono dal modello CNR a 5 m.
- F9 raccoglie segnalazioni soltanto nel collaudo locale. Sul sito usa i moduli GitHub o copia la scheda da inviare in privato.
- Il salvataggio appartiene al profilo del browser. Cancellare i dati del sito elimina il salvataggio.

# Anteprima SIDE_007 · 2026-12-17, aggiornamento

- `preview/side007-e8e7739/`: nuova anteprima di collaudo. **R** durante la partita riporta al checkpoint senza perdere la missione.
- `preview/side007-4c6beaa/` rimanda alla nuova anteprima; i suoi payload non sono più serviti.
- La versione dei beta tester resta la 0.5.4-alpha.1.

# Archivio del sito · 2026-12-17

- Per restare sotto il limite di 1 GB di GitHub Pages, il sito non serve più le build di 0.1.0-alpha.1, 0.2.0-alpha.1 e 0.2.0-alpha.2. Restano integre nei tag Git omonimi del repository; i loro `release.json` e i dati restano agli stessi indirizzi.
- `preview/side007-4c6beaa/` ospita un'anteprima di collaudo dell'attività «Il treno sotto il ponte». Non è la versione dei beta tester, che resta la 0.5.4-alpha.1.

# 0.5.4-alpha.1

- GIS-013K completa la zona a nord-est del cavalcavia: piazzale davanti al parcheggio sopraelevato, piazzale di carico del capannone grigio, cortile del fabbricato lungo su Via Verdi, testata della strada di servizio e parcheggio accanto alla rampa.
- Chiusi i buchi del terreno al piede del parcheggio sopraelevato, da cui si vedeva il cielo.
- Rispetto alla 0.5.3: piazzali continui, raccordi fra strada e pavimentazione, accesso al parcheggio sopraelevato e il complesso industriale vicino alla ferrovia sono stati rifiniti.
- L'auto lasciata in sosta resta ferma anche in pendenza e il rientro riesce al primo tentativo.
- Conservati la missione di Nico, i salvataggi locali e il cavalcavia di Via Verdi con ferrovia e treno scenografico.

Problemi noti:

- Il collaudo su telefoni e Safari è ancora aperto. La build è verificata con Chrome desktop su Mac.
- Nel cortile di Via Bernini (c-2_4) l'uscita in auto richiede due tempi e la manovra può toccare i muri.
- Camminando contro un'auto in sosta, Gabri può spostarla di qualche centimetro.
- Alcuni bordi tra pavimentazione e prato mostrano ancora linee sottili, piccoli gradini o un contorno a dente. A nord-est restano alcuni gradini vicino al cavalcavia e ai lati della rampa del parcheggio sopraelevato.
- Il piano terra coperto del parcheggio sopraelevato non è ricostruito. Facciate, lotti, piazzali e arredi sono in parte stimati. Il cavalcavia è ricostruito e le pendenze dipendono dal modello CNR a 5 m.
- F9 raccoglie segnalazioni soltanto nel collaudo locale. Sul sito usa i moduli GitHub o copia la scheda da inviare in privato.
- Il salvataggio appartiene al profilo del browser. Cancellare i dati del sito elimina il salvataggio.

# 0.5.3-alpha.1

- GIS-013E rifinisce i fronti edilizi, i passaggi tra strada e lotto e i cortili più visibili nei sette settori di San Mariano.
- Nuove geometrie per la rampa e i muri in Via De Bravis, i portoni di Via Benincasa e il camminamento e le aiuole in Via Aldo Moro.
- Raccordi tra piazzali e bordi stradali rifiniti in S4 e S7. Restano alcuni tratti scoperti.
- Conservati la missione di Nico, i salvataggi locali e il cavalcavia di Via Verdi con ferrovia e treno scenografico.

Problemi noti:

- Il collaudo su telefoni e Safari è ancora aperto. La build è verificata con Chrome desktop su Mac.
- La manovra automatica nel cortile c-2_4 fallisce. In alcune soste la risalita in auto è intermittente.
- Alcuni marciapiedi, giunzioni e raccordi altimetrici sono ancora incompleti. Il parcheggio sopraelevato a nord-est non è raggiungibile.
- Facciate, lotti e arredi sono in parte stimati. Il cavalcavia è ricostruito e le pendenze dipendono dal modello CNR a 5 m.
- F9 raccoglie segnalazioni soltanto nel collaudo locale. Sul sito usa i moduli GitHub o copia la scheda da inviare in privato.
- Il salvataggio appartiene al profilo del browser. Cancellare i dati del sito elimina il salvataggio.

# 0.5.2-alpha.1

- Mondo GIS-011 G sull’intero km²: il suolo segue le classi osservate sull’ortofoto AGEA 2023 (prato curato e aperto, sottobosco, stoppie, terra lavorata, terra battuta, macchia, pavimentato), con texture nuove dipinte dal generatore. Le quote del terreno non cambiano rispetto alla 0.5.1.
- Vegetazione dove la foto la mostra: circa 3.000 alberi nelle chiome osservate, alberi di margine sui confini, arbusti, rovi e sottobosco nei boschi, nella macchia, sulle scarpate e lungo i fossi.
- Strade e marciapiedi vissuti: rattoppi, tombini, caditoie, targhe con il nome della via, isole ecologiche senza loghi e la recinzione lungo i binari.
- Edifici e ambienti: marciapiede perimetrale, citofoni, pensiline e pluviali; piazzali e cortili pavimentati; segnaletica sui campi sportivi; tetti e facciate delle scatole al bordo del mondo; un orlo di terreno oltre il bordo, visibile nella nebbia.
- Mondo più ricco con meno memoria: le mesh del dettaglio sono compatte e non restano copiate nella memoria di sistema.

Problemi noti:

- Versione sperimentale: verificata con Chrome desktop su Mac. Telefoni, Safari e gli altri browser non sono ancora collaudati con questo mondo.
- Suolo e chiome seguono l’ortofoto AGEA 2023 su una griglia di 2 m: confini tra prato, campo e bosco approssimati, e ombre, erba secca e ghiaia chiara possono confondersi. La posizione dei singoli alberi e arbusti è stimata.
- L’altezza del ponte è ricostruita, non misurata: franco di 6,90 m sopra le rotaie più 1 m di impalcato. La cartografia regionale, consultata solo in locale, la darebbe 0,2–0,5 m più bassa. Luce, spalle e parapetti sono stimati.
- Le facciate degli edifici ordinari sono stimate dal tipo: plausibili, non quelle vere. Sono documentati solo i corpi del Girasole; forma e colore dei tetti vengono dall’ortofoto.
- Il parcheggio sul tetto dell’edificio commerciale a nord-est non si raggiunge: il ponte mappato non arriva alla quota del tetto.
- Quattro ponticelli sui fossi, presenti nella cartografia regionale ma non in OpenStreetMap, non sono disegnati né verificati.
- Sulla zebra di Via Giolitti vicino all’innesto laterale il marciapiede nord si interrompe per pochi centimetri al ribassamento.
- I piazzali senza attività documentata restano vuoti per scelta. Dove la foto mostra terra nuda, un campo arato può arrivare vicino alla strada.
- Il fabbricato della stazione di Ellera-Corciano è oltre il bordo del mondo: si vedono solo binari e marciapiedi.
- Quote dal modello CNR a 5 m: le pendenze effettive possono differire.
- Il salvataggio WebGL appartiene all’origine e al profilo browser. Può essere cancellato dai dati del sito.
- Prova di riconoscibilità e durata con tre persone ancora da raccogliere.

# 0.5.1-alpha.1

- Mondo GIS-010 F: il cavalcavia di Via Giuseppe Verdi scavalca la ferrovia, con spalle, parapetti e marciapiedi. Si attraversa in auto e a piedi; sotto passano i binari.
- Ferrovia Terontola–Foligno: i 10 binari mappati, linea di contatto, marciapiedi, segnali, deviatoi e paraurti. Un treno scenografico originale fa la spola sotto il ponte e si ferma se trova qualcuno sul binario.
- Terreno dal modello CNR HR-DTM-5m v1.3 a 5 m al posto di TINITALY a 10 m: salite e scarpate più fedeli.
- Infrastrutture trovate dall’audit del km²: 790 m di fossi con i tombini, la cabina elettrica, il New Jersey, gli idranti, i cancelli, l’area pedonale lastricata, due fermate dell’autobus, una ciclabile mappata di recente e un grande edificio al bordo del mondo che prima mancava.

Problemi noti:

- Versione sperimentale: verificata con Chrome desktop su Mac. Telefoni, Safari e gli altri browser non sono ancora collaudati con questo mondo.
- L’altezza del ponte è ricostruita, non misurata: franco di 6,90 m sopra le rotaie più 1 m di impalcato. La cartografia regionale, consultata solo in locale, la darebbe 0,2–0,5 m più bassa. Luce, spalle e parapetti sono stimati.
- Le facciate dei 197 edifici ordinari sono stimate dal tipo: plausibili, non quelle vere. Sono documentati solo i corpi del Girasole; forma e colore dei tetti vengono dall’ortofoto.
- Il parcheggio sul tetto dell’edificio commerciale a nord-est non si raggiunge: il ponte mappato non arriva alla quota del tetto.
- Quattro ponticelli sui fossi, presenti nella cartografia regionale ma non in OpenStreetMap, non sono disegnati né verificati.
- Elementi incerti non disegnati: 8 alberi mappati troppo vicini alla carreggiata o in parcheggi e incroci, un cancello senza spazio per l’anta, un parco giochi mappato solo come punto.
- Il fabbricato della stazione di Ellera-Corciano è oltre il bordo del mondo: si vedono solo binari e marciapiedi.
- I marciapiedi finiscono di netto agli incroci.
- Quote dal modello CNR a 5 m: le pendenze effettive possono differire.
- Il salvataggio WebGL appartiene all’origine e al profilo browser. Può essere cancellato dai dati del sito.
- Prova di riconoscibilità e durata con tre persone ancora da raccogliere.

# 0.5.0-alpha.1

- Mondo GIS-009 E: tutti i 210 edifici di San Mariano, ciascuno col suo tipo (palazzine, villette, capannoni, commerciali, scuola, chiesa…), compresi i due pergolati del sagrato e i due edifici con parcheggio sul tetto.
- Dettaglio urbano su tutti i sette settori: 18 km di marciapiedi, lampioni, 939 alberi, 21 fermate, accessi carrabili, siepi, muri e parcheggi con auto in sosta.
- Luoghi distintivi: il Girasole col portico aperto e percorribile, la chiesa dei Santi Severo e Agata, la cupola geodetica della scuola, 8 campi sportivi e il parcheggio sul tetto del supermercato di Via Aldo Moro, raggiungibile in auto.
- Percorsi pedonali e ciclabili mappati disegnati anche dove escono in parte dall’area; la camera non entra più nei pali sottili.

Problemi noti:

- Versione sperimentale: verificata con Chrome desktop su Mac. Telefoni, Safari e gli altri browser non sono ancora collaudati con questo mondo.
- Le facciate dei 197 edifici ordinari sono stimate dal tipo: plausibili, non quelle vere. Sono documentati solo i corpi del Girasole; forma e colore dei tetti vengono dall’ortofoto.
- Il parcheggio sul tetto dell’edificio commerciale a nord-est non si raggiunge: il ponte mappato non arriva alla quota del tetto.
- I marciapiedi finiscono di netto agli incroci.
- Più pesante della 0.4.3: circa 85 MB da scaricare e circa 40 MiB di memoria in più.
- Quote da TINITALY a 10 m. Le pendenze effettive possono differire.
- Il salvataggio WebGL appartiene all’origine e al profilo browser. Può essere cancellato dai dati del sito.
- Prova di riconoscibilità e durata con tre persone ancora da raccogliere.

# 0.4.3-alpha.1

- Dialoghi e sottotitoli WebGL touch nella fascia inferiore, con testo più leggibile e spazio per i comandi.
- In guida il sottotitolo può comparire insieme al messaggio di missione.

Problemi noti:

- Quote da TINITALY a 10 m. Le pendenze effettive possono differire.
- Il salvataggio WebGL appartiene all’origine e al profilo browser. Può essere cancellato dai dati del sito.
- Alcuni raccordi pedonali restano discontinui. Test di riconoscibilità e durata con tre persone ancora da raccogliere.
- Controlli touch e rotazione verificati in Chrome emulato. Safari su iPhone e Chrome su Android fisici restano da verificare.

# 0.4.2-alpha.1

- Menu iniziale con Continua, Nuova partita e Impostazioni. Continua legge i salvataggi della 0.4.0-alpha.1.
- Raccordo pedonale continuo ai due attraversamenti di Via Parco.
- Stick virtuale, visuale trascinabile e comandi contestuali su WebGL touch.
- Gas e freno si possono tenere premuti mentre si sterza.

Problemi noti:

- Quote da TINITALY a 10 m. Le pendenze effettive possono differire.
- Il salvataggio WebGL appartiene all’origine e al profilo browser. Può essere cancellato dai dati del sito.
- Alcuni raccordi pedonali restano discontinui. Test di riconoscibilità e durata con tre persone ancora da raccogliere.
- Comandi touch in collaudo su Safari iPhone. Verifica su un Android fisico ancora da completare.

# 0.4.0-alpha.1

- MAIN_001: incontro, quattro battute, Gabri e Nico visibili in auto, un unico segnalino d’arrivo, un breve dialogo in viaggio e la conclusione.
- SAVE-001: checkpoint versionati, recupero dalla pausa e rigiocabilità con esito conservato.
- Personaggi low-poly originali, passi, motore, ambiente ed effetti di interazione.

Problemi noti:

- Quote da TINITALY a 10 m. Le pendenze effettive possono differire.
- Il salvataggio WebGL appartiene all’origine e al profilo browser. Può essere cancellato dai dati del sito.
- Alcuni raccordi pedonali restano discontinui. Test di riconoscibilità e durata con tre persone ancora da raccogliere.
- Target WebGL di collaudo: Chrome desktop su macOS.

# 0.3.0-alpha.1

- Facciate leggere su 177 edifici in più nel perimetro di San Mariano.
- Più attraversamenti e percorsi pedonali mappati in OpenStreetMap.
- Cordoli ribassati ai passaggi pedonali dei piloti, segnaletica della fermata di Via Giolitti e cartelli solari stilizzati su Via Settembrini.

Problemi noti:

- Quote da TINITALY a 10 m. Le pendenze effettive possono differire.
- Facciate, disegno della segnaletica e dettagli di arredo sono stilizzati. I segnali solari sono statici.
- Alcuni percorsi pedonali si interrompono dove la geometria disponibile non consente un raccordo.
- Nessuna missione, NPC, traffico, audio, salvataggio o multiplayer.
- Collaudo browser su Chrome desktop su Mac.

# 0.2.0-alpha.2

- GIS-004D: facciate e coperture più varie, lotti, recinzioni, accessi e raccordi dei marciapiedi.
- Nuovi corridoi di dettaglio lungo Via Giolitti e il suo ramo.
- GIS-004E: correzione locale del profilo stradale del ramo di Via Giolitti in base a TINITALY/1.1.
- Stesso perimetro di AOI-001 e stessi controlli a piedi e in auto.

Problemi noti:

- Quote da TINITALY a 10 m. Le pendenze della carreggiata reale possono differire.
- Tipologie degli edifici, facciate, recinzioni e muri sono stime. La fedeltà architettonica è in revisione.
- Il dettaglio è limitato a Settembrini–Gagarin e ai corridoi di Via Giolitti.
- Nessuna missione, NPC, traffico, audio, salvataggio o multiplayer.
- Collaudo browser su Chrome desktop su Mac.

# 0.2.0-alpha.1

- Mappa reale AOI-001: San Mariano, Corciano (circa 1 km²), al posto del circuito graybox.
- Strade, rotatorie, ponti ed edifici da OpenStreetMap; terreno e pendenze da TINITALY/1.1 (10 m).
- Vertical slice GIS-003 in stile retro su Via Settembrini fino alla rotatoria di Via Gagarin: facciate, tetti, marciapiedi, segnaletica, alberi, lampioni.
- Solver GIS-004C: incroci inclinati, profili che seguono il terreno (Via Giolitti senza gradini), scarpate laterali.
- Stessi comandi della 0.1.0: cammino, corsa, salto, camera, entrata/guida/uscita dall'auto.

Problemi noti:

- Quote dal modello del terreno TINITALY a 10 m: pendenze e dislivelli reali possono differire
- Dettaglio urbano solo su Via Settembrini-Gagarin; altrove edifici a blocchi e strade semplici
- Facciate, colori, marciapiedi, arredi e vegetazione sono stime decorative, non rilievi
- Nessuna missione, NPC, traffico, audio, salvataggio o multiplayer
- Testata solo su Chrome desktop su Mac (GPU Apple M5)

# 0.1.0-alpha.1

Prima Alpha pubblica: movimento, corsa, salto, camera terza persona e auto arcade nel circuito graybox. Launcher desktop e raccolta feedback. Mappa reale, narrativa, NPC e multiplayer non inclusi.
