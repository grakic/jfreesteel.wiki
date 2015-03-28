<p>&nbsp;</p>
<hr/>
Kod u skladištu je podeljen na JFreesteel biblioteku (u direktorijumu /jfreesteel) i GUI aplikaciju eIdViewer koja koristi biblioteku (u direktorijumu /eidviewer). Tu je i [[Java aplet|EidApplet]] koji omogućava čitanje lične karte iz JavaScripta (u direktorijumu /eidapplet). Biblioteka i aplet su objavljeni pod GNU LGPLv3 slobodnom licencom. Aplikacija je objavljena pod GNU Affero GPLv3 licencom pošto koristi iText biblioteku za izradu PDF izveštaja.

<br/>
<img src="http://jfreesteel.devbase.net/static/images/screens/ubuntu_step6.png" />
<br/>

Zakpre možete poslati na e-adresu grakic@devbase.net ili kao pull request kroz <a href="https://github.com/grakic/jfreesteel">GitHub</a>. Pogledajte stranice [[GitWorkflow]] i [[CodeStyle]]. Kopiju koda pravite naredbom:

    git clone git://github.com/grakic/jfreesteel.git

<h3>Uputstvo za kompajliranje</h3>
Projekat koristi Maven. U korenskoj fascikli definisan je meta-projekat `jfreesteel-project`, biblioteka se nalazi u `jfreesteel`, a aplikacija i aplet u svojim nezavisnim projektima.

<h4>Pročitajte [[Kako da kompajliram program?|Kako da kompajliram program?]]</h4>

U direktorijumu `jfreesteel/target` dobićete `jfreesteel.jar` paket biblioteke, a u `eidviewer/target` `eidviewer.jar` aplikaciju sa svim njenim zavisnostima u direktorijumu `eidviewer/target/dependency/`.

Za uspešno kompajliranje apleta potrebno je da <a href="https://github.com/grakic/jfreesteel/blob/master/eidapplet/README.javascript">obezbedite lokalni Maven artifakt</a> za vezu Java apleta i JavaScripta. Takođe potreban vam je sertifikat kojim se potpisuje aplet, a za razvoj možete da koristite <a href="https://github.com/grakic/jfreesteel/blob/master/eidapplet/README.signing">samopotpisani sertifikat</a>. Uputstva su u /eidapplet/README.javascript</a> i /eidapplet/README.signing</a>. Primer korišćenja apleta je dat u datoteci <a href="https://github.com/grakic/jfreesteel/blob/master/eidapplet/eidapplet-demo.html">/eidapplet/eidapplet-demo.html</a>.

Za detalje o kodu pogledajte [[CodeReview]], a korisni će biti i slajdovi <a href="https://speakerdeck.com/u/grakic/p/jfreesteel-citanje-elektronske-licne-karte-u-javi">JFreesteel - čitanje elektronske lične karte u Javi</a>. Kratko uputstvo o korišćenju API-a se nalazi u <a href="https://github.com/grakic/jfreesteel/blob/master/README.md">README datoteci</a>.

<p>&nbsp;</p>

<h2>Veb sajt</h2>
Na adresi: <a href="http://jfreesteel.devbase.net">http://jfreesteel.devbase.net</a><br/>

<p>&nbsp;</p>

<h2>Napomena o sigurnosti</h2>
Aplikacija i biblioteka čitaju samo javno dostupne podatke tako da ne mogu zaključati ili na drugi način oštetiti ličnu kartu. Ova tvrdja je data u dobroj nameri, ali je ograničena nepostojanjem bilo kakve garancije na rad programa i biblioteke kako je već navedeno u GNU LGPLv3 i GNU AGPLv3 licencama.

Čitanje lične karte ne treba da bude sredstvo autentifikacije, zlonamerni korisnik može da priredi i pošalje proizvoljne podatke aplikaciji, da koristi virtuelni PC/SC terminal ili da podatke upiše u praznu pametnu karticu. Čitanje lične karte je pogodno za unos podataka, kada treba brzo i zgodno preneti podatke iz lične karte u neku aplikaciju.

Integritet očitanih podataka moguće je proveriti proverom elektronskog potpisa podataka koji se takođe nalazi na ličnoj karti. Zvanična aplikacija Čelik+ omogućava ovu funkciju ali ona nije implementirana u JFreesteel biblioteci. Ovo se nalazi u spisku ideja za budući razvoj i bilo bi lepo kada bi bilo podržano u biblioteci.

Autentikacija korisnika može da se obavi pomoću para ključeva i nekvalifikovanog elektronskog sertifikata za autentikaciju koji se nalazi na ličnoj karti (tzv. prijava klijentskim sertifikatom). Postoji problem da se kod ličnih karata sa Apollo OS-om privatni ključ koji odgovara nekvalifikovanom sertifikatu može iskopirati van kartice. To je relativno mali rizik, ali ga treba biti svestan.

Privatni ključ iz para ključeva koji odgovara kvalifikovanom elektronskom sertifikatu za elektronski potpis je bezbedno upisan na karticu, ali prema standardima njega ne treba koristiti za autentikaciju jer se tako korisnik može navesti da elektronski potpiše neki dokument mimo namere.

<p>&nbsp;</p>


<h2>Ideje za dalji razvoj</h2>
Ako želite da pripomognete razvoj, evo nekih ideja:
<ul>
<li><a href="https://github.com/grakic/jfreesteel/issues/1">Issue #1</a> Pronaći gde se čuva elektronski potpis podataka na ličnoj karti (verovatno PKCS7 format) i implementirati kontrolu tog potpisa iz biblioteke i aplikacije. <a href="http://www.e-contract.be/sites/commons-eid/commons-eid-consumer/apidocs/be/fedict/commons/eid/consumer/BeIDIntegrity.html">Commons eID - BeIDIntegrity</a> ima i poseban API u kome čita podatke sa proverom, što je zanimljiv uz funkcije koje bi radile samo proveru.</li>
<li>Dokumentovati nepoznate tagove <tt>0x628</tt> i <tt>0x629</tt> u strukturi adrese prebivališta, ako se oni uopšte koriste. Ako imate ove podatke zapisane u ličnoj karti pošaljite dopunu ili samo opišite gde je šta.</li>
<li>Zameniti upotrebu iTexta sa Apache PDFBox bibliotekom u aplikaciji kako bi ceo projekat mogao da bude objavljen pod GNU LGPL licencom</a>
<li>Implementirati asinhroni neblokirajući interfejs za čitanje podataka čije naznake postoje u komentarisanom delu <a href="https://github.com/grakic/jfreesteel/blob/master/jfreesteel/src/main/java/net/devbase/jfreesteel/EidCard.java">EidCard.java</a></li>
<li>Testirati i ispraviti greške u slučaju kada se biblioteka koristi sa više ReaderListenera istovremeno. Ovo će verovatno zahtevati refaktorisanje u jednu nit koja pristupa kartici (neki card transmit queue) i listenere kao klijente. To bi trebalo da spreči sve blokade iako se i sada koristi beginExclusive/endExclusive u kodu i omogući propisnu implementaciju neblokirajućeg interfejsa. Takođe ovo je bitno za mogućnost poziva čitanja iz Runnable callbackova kada se implementira GUI aplikacija.</li>
<li>Proveriti najbolji način za dodavanje palete alatki (engl. toolbar) u GUIPanel, za sada je to omogućeno nasleđivanjem panela i postavkom iz konstruktora. Primer postoji u EidViewerPanel konstrukturu u <a href="https://github.com/grakic/jfreesteel/blob/master/eidviewer/src/main/java/net/devbase/jfreesteel/viewer/EidViewer.java">EidViewer.java</a></li>
<li>Završiti kod koji omogućava izvoz putanje X.509 sertifikata koji se nalazi u komentarisanom delu <a href="https://github.com/grakic/jfreesteel/blob/master/jfreesteel/src/main/java/net/devbase/jfreesteel/EidCard.java">EidCard.java</a>. Proveriti još jednom da li se <a href="http://ca.mup.gov.rs/sertifikati.html">MUPCARoot</a> sertifikat nalazi negde na kartici. Videti najzgodniji način za lep prikaz sertifikata u viewer aplikaciji.</li>
<li>Omogućiti PAdES potpisivanje izveštaja na MS Windows kroz iText (korišćenjem zvaničnog CSP midlvera, za ostale sisteme trenutno nema rešenja). Potpisan izveštaj garantuje integritet, a korisnik samim potpisom potvrđuje autentičnost. Pri potpisu obavezan je prikaz podataka kako bi korisnik znao šta potpisuje.</li>
<li>Napisati kod za proveru da li je lična karta istekla, i proveru validnosti i da li su sertifikati opozvani</li>
<li>Dodati funkcionalnost očitavanja nepovratno nepovezujućeg jedinstvenog identifikatora zasnovanog na JMBG polju: <tt>HMAC-SHA1(APP_PREFIX, JMBG)</tt>. Nepovratno nepovezujući jedinstveni identifikator može predstavljati zapis o građaninu unutar aplikacije, bez oktiravanja JMBG podatka.</li>
<li>Pouzdana provera godišta na vebu bez otkrivanja identiteta. Pouzdan servis koji očitava LK kroz aplet i proverom potpisa podataka sa LK utvrđuje da je validna. Iako teorijski može, ovaj servis ne očitava identitet, a pozivaocu servisa samo saopštava status provere.</li>
<li>Sastaviti dokumentaciju o biblioteci, popularisati slobodnu biblioteku pod GNU LGPLv3 u domaćoj Java zajednici</li>
<li>Napisati <a href="https://github.com/grakic/jfreesteel/wiki/EidCard">viki članak</a> koji dokumentuje strukturu podataka na kartici</li>
<li>Ne bi bilo loše da podaci iz aplikacije mogu da se kopiraju; negde mi treba JMBG, pa da ga ne bih kucao selektujem JMBG iz GUIa i kopiram. Da iole znam programiranje, rado bih se uključio u projekta. -- <a href="http://blog.goranrakic.com/archives/2011/01/gui_za_citac_licne_karte_provirivanje.html">Neky</a></li>
<li>…</li>
</ul>
<p>&nbsp;</p>
<p>&nbsp;</p>

<hr/>

<h1>Predlozi za druge eID projekte</h1>
<ul> 
<li>Implementirati digital identity provider preko PKI infrastrukture (OpenID, ili neki drugi federation login servis)</li>
<li>Napisati programče za promenu PIN koda<br/>
<blockquote><p><a href="http://blog.goranrakic.com/archives/2010/08/jos_po_neko_zapazanje.html">Beleška</a>: Za promenu pina koriste se 0F 13, 0F A1 i 0F A3. VERIFY (0x00 0x20) instrukcija radi nad prvim ključem za poređenje. Kada se pozove bez podataka, vraća broj preostalih pokušaja. Kasnije u procesu promene šalje joj se neki niz od 8 bajtova (izgleda da ne zavisi od samog pina več od kartice, nije mi to baš najjasnije) nakon čega sledi UPDATE BINARY (0x00 0xD6) instrukcija koja ažurira 0F 13 nizom od 6 bajtova zaglavlja EF i 54 bajtova nekih podataka. Od tih 54 bajtova prvih 4 i poslednjih 5 je fiksno između različitih promena, a 45 nosi informaciju o izabranom pinu. Nema nikakve magije, nakon promene sadržaja, čitanje pročita upravo prethodno upisano. Deluje da je uvek dužina 45 bajtova i da ne zavisi od izabrane dužine pina ali treba to još jednom da proverim. Pogledaću u PKCS15 ima li šta zanimljivo na tu temu mada nisam siguran da je to pravo mesto za traženje informacija.
</p><p>Pretpostavljam da je ideja da se pročitaju neki ključevi iz 0F A1 (6+20 bajtova) i 0F A3 (6+14 bajtova), zatraže ovlašćenja sa VERIFY i tim nekim osmobajtnim nizom pa onda novi pin šifruje i zapakuje u niz koji se upiše nazad u 0F 13. Na kraju se bira MF (koreni direktorijum) verovatno kako bi se prekinula ovlašćenja ili resetovalo nešto slično.</p></blockquote></li>
<li>Napisati Java Crypto Provider (kao u <a href="http://www.e-contract.be/sites/commons-eid/commons-eid-jca/apidocs/be/fedict/commons/eid/jca/package-summary.html">Commons eID</a>) na nivou APDU funkcija sa PKI funkcijama kartice kao zamena za midlver. Za početak tu je <a href="http://code.google.com/p/rsidlib/">http://code.google.com/p/rsidlib/</a>.</li>
<li>Razviti slobodan midlver za GNU/Linux, moguće zasnovan na OpenSC</li>
<li>...</li>
</ul>
<p>&nbsp;</p>