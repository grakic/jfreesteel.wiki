U vezi sa najavom u medijima o novoj generaciji ličnih karti sa čipom, kao posmatrači sa strane bez ikakve obaveze sastavljamo spisak želja.

## Interoperabilnost
- Puna softverska podrška za Windows, Linux i Mac operativni sistem kako država građanima ne bi nametala izbor komercijalnog softvera
- Otvorena specifikacija zapisa podataka i komunikacije sa čipom LK preko kontaktnog i beskontaktnog interfejsa
- 

## Ispravke grešaka
- Dovoljno memorije da se oba privatna ključa generišu i čuvaju u zaštićenoj memoriji LK
- Ključevi sa minimalnom dužinom RSA modulusa 2048bita, kako je i bilo zahtevano starijim pravilnikom
- Bez Key escrow šeme za privatni ključ koji se koristi za **autentikaciju** (4.12.1 MUP CA CSP)
- Sertifikati za elektronski potpis i autentikaciju treba da imaju različit common name
- Sertifikati izdati u skladu sa domaćim propisima i odgovarajućim RFC dokumentima (čuveni problem nula u serijskom broju)
- Ažuriranje key usage u sertifikatima sa poljima qcStatement / policy / non-repudiation prema novim zahtevima
- Ukoliko drugi sertifikat nije kvlaifikovan, treba da bude potpisan različitim sertifikatom izdavaoca od sertifikata kojim se potpisuju kvalifikovani sertifikati.

## Ostalo
- Mogućnost spajanja drugih ličnih e-dokumenata sa LK (zdravstvena,...)
- Mogućnost opoziva sertifikata za kvalifikovani potpis bez poništavanja dokumenta LK
