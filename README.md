# Trgovina-xy
Osnovni informacijski sistem neke trgovine, ki prodaja izdelke različnih kategorij. Seminarska naloga pri predmetu baze podatkov in modeliranje podatkov.

**1.	Opis problema**
Predstavila sem osnovni informacijski sistem neke trgovine, ki prodaja izdelke različnih kategorij. Informacijski sistem je namenjen zagotavljanju podpore osnovnim poslovnim procesom te trgovine.
Omogoča beleženje izdelkov ter njihovih osnovnih značilnosti, omogoča tudi beleženje dobaviteljev ter evidenco plačil.
V našem IS imamo 6 entitet; ki so bile kreirane od kategorije, dobavitelja, tip_izdelka, izdelek_zaloga, placilo_racun do zadnje entitete – placilo_kos.

**Entitete:**
1.	**Kategorija**: Tabela kategorija ima dva atributa Category_id, ki je primarni ključ tabele in je obvezen, ter se avtomatsko kreira ob zapisih. 
Drugi atribut pa je Category_name, ki vsebuje imena kategorij izdelkov, ki obstajajo v naši trgovini (Clothing – Activewear, Food – Dairy, itd.).
Tabela kategorija je povezana s tabelo tip_izdelka preko ključa Category_id.
Povezava: Ena kategorija ima lahko več tipov izdelkov, medtem kot posamezen tip izdelka pripada le eni kategoriji (1: n povezava).
2.	**Dobavitelj**: Tabela dobavitelj ima 4 atribute, glavni ključ je supplier_id, ki se kreira avtomatsko ob zapisu v tabelo in je obvezen podatek. Supplier_id je tudi tuji ključ v tabeli tip_izdelka.
Povezava: 1 dobavitelj ima lahko več različnih tipov izdelkov, izdelki pa imajo lahko samo enega dobavitelja. 1: n povezava.
3.	**Tip_izdelka** (opis izdelka): Tabela opisuje vrsto izdelka, ne posameznega fizičnega kosa. Primarni ključ je product_id, ki je obvezen podatek in se ustvari samodejno ob vnosu. 
Tabela vsebuje še naziv izdelka (product_name), ceno (unit_price), rok uporabnosti (expiration_date), znamko (znamka) in količino na zalogi (quantity_in_stock).
Vsebuje tudi dva tuja ključa: supplier_id (povezava z dobaviteljem) in category_id (povezava s kategorijo).
Povezava: Tabela je povezana s tabelo kategorija, dobavitelj in izdelek_zaloga, povezava je povsod 1:n.
En tip izdelka ima lahko več posameznih fizičnih kosov v tabeli izdelek_zaloga, vsak fizični kos pa pripada samo enemu tipu izdelka.
Prav tako vsak tip izdelka pripada eni kategoriji in ima enega dobavitelja.
4.	**Izdelek_zaloga** (posamezen fizični kos): Tabela predstavlja posamezen, unikaten fizični kos izdelka v trgovini. Primarni ključ je id, ki se ustvari samodejno.
Tabela vsebuje še lokacijo kosa v trgovini (location_in_store) in status (status), ki pove, ali je kos na zalogi ali že prodan. 
Tuji ključ product_id povezuje kos s tabelo tip_izdelka in pove, za katero vrsto izdelka gre.
Povezava: Vsak fizični kos pripada enemu tipu izdelka (n:1 proti tip_izdelka). Posamezen kos je lahko prodan samo enkrat, zato je povezan z največ enim računom. 
Povezava z računom poteka preko vezne tabele placilo_kos.
5.	**Placilo_kos:** tabela je vmesna tabela, ki generira primarni ključ s pomočjo dveh tujih ključev: izdelek_zaloga.id ter placilo_racun.payment_id. 
To nam zagotavlja, da je posamezen izdelek povezan le z enim določenim računom.
Povezava: en račun lahko vsebuje več kosov, posamezen kos pa je na največ enem računu (1:n).
6.	****Placilo_racun**: še zadnja tabela, ki vsebuje 5 atributov, ki opisujejo en točno določen račun (znesek, datum in uro plačila, način plačila ter ime prodajalca).
Povezava: en račun ima lahko več kosov v tabeli placilo_kos (1:n).

Uporabniki: Uporabniki našega sistema so prodajalci in upravljalci naše trgovine.

**2.	Zaključek**
Kreiranje baze podatkov s pomočjo programa Mockaroo je bilo izjemno zahtevno in potratno. 
Veliko časa bi si lahko prihranila s pravilnim načrtovanjem baze podatkov in pravilno uporabo programa za generiranje podatkov. 
Preko select stavkov sem lahko tudi pregledala svoje podatke in ugotovila razna nesoglasja.
Product_name pri tabeli tip_izdelka ima ponovljene vrednosti pa jih ne bi smel imeti, tudi status tabele izdelek_zaloga ima vrednosti na zalogi in plačan nepravilno razporejene, 
saj je bilo več izdelkov plačanih, kot pa je označenih 'prodan'. Zagotovo je še več drugih napak, ki jih še nisem odkrila.
Kreiranje podatkovnega modela je zahtevno in zahteva veliko časa. 
Se pa pri vseh napakah naučiš, kako kreirati tabele in vstavljati podatke v tabele.
