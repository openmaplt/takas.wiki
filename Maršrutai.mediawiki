= 2. Maršrutai =

Paspaudus dešinėje viršuje esantį mygtuką „Pridėti maršrutą“ persijungiama į maršruto kūrimo režimą:

[[/image/add_route.png|Pridėti maršrutą]]

Persijungus į maršruto kūrimo režimą mygtuko tekstas pasikeičia į „Išjungti maršrutą“ - jį paspaudus bus išeinama iš maršruto kūrimo režimo (išjungiamas rodomas maršrutas).

**Dėmesio!** Jokie maršruto pakeitimai paspaudus „Išjungti maršrutą“ neįrašomi. Įsitikinkite, kad įrašėte pakeitimus!

== 2.1. Įrašyto maršruto įkėlimas ==

Tik įjungus maršruto režimą galima spausti mygtuką „Įkelti maršrutą“:

[[/image/open_route.png|Atverti maršrutą]]

Jį paspaudus bus parodytas įrašytų maršrutų sąrašas:

[[/image/route_list.png|Maršrutų sąrašas]]

Čia galite parinkti maršrutą įkėlimui (peržiūrai ar keitimui) arba ištrinti maršrutą (paspaudę prie maršruto [Trinti].

== 2.2. Maršruto taškų pridėjimas ==

Į maršrutą galima pridėti dviejų tipų taškus:

* paspaudus ant pirmoje dalyje sukurto taško - jis pridedamas į maršrutą (pelės žymeklis pasikeičia į pirštą). Tokio taško pavadinimas sutampa su parinkto objekto pavadinimu.

[[/image/add_saved_point.png|Pridėti tašką]]

* paspaudus mygtuką „Pridėti tarpinį tašką“ ir tada paspaudus ant bet kurios kitos vietos žemėlapyje - pridedamas tarpinis maršruto taškas (pradžia, pabaiga, poilsis ar pan.). T.y. taškas, kuris yra išskirtinis būtent šitam maršrutui.

[[/image/add_local_point.png|Pridėti tarpinį tašką]]

Pagalbiniam taškui iš pradžių suteikiamas pavadinimas „Pozicija“, jį galite pakeisti paspaudę mygtuką „Pervadinti“ -  [[/image/button_edit_name.png]]:

[[/image/route_example_1.png|Pridėtas taškas]]

Atsidarys laukas, kuriame galėsite pakeisti pavadinimą ir tada spausti „Pakeisti“:

[[/image/rename_point.png|Keisti pavadinimą]]

Kai yra parinkti bent du taškai - braižomas maršrutas tarp jų:

[[/image/route_example_2.png|Maršruto segmentas]]

== 2.3. Atkarpų atstumai ==

Kai į maršrutą yra pridėti bent du taškai (kai maršrutas turi bent vieną atkarpą), skaičiuojami atkarpų ir viso maršruto atstumai:

[[/image/route_example_3.png|Atkarpų atstumai]]

Prie visų taškų (išskyrus paskutinį) parašytas atstumas iki kito taško. Pavyzdžiui iliustracijoje aukščiau atstumas nuo taško Pozicija iki taško Bandymas akmuo yra 1,5km.

Prie paskutinio taško rodomas bendras maršruto ilgis. Šiuo atveju bendras maršruto ilgis yra 2km. Atkreiptinas dėmesys, kad atstumai apvalinami, todėl kartais suminis atstumas gali šiek tiek (iki 200m) skirtis nuo atkarpų atstumų sumos.

== 2.4. Maršruto taškų rikiavimo keitimas ==

Maršrutas tarp kelių taškų skaičiuojamas tokia tvarkai, kaip taškai surašyti maršrute. Tvarką galite keisti pertempdami norimą tašką žemyn ar aukštyn pele:

[[/image/move_route_point.png|Perrikiavimas]]

== 2.5. Tarpinių taškų naikinimas ==

Tarpinius maršruto taškus galima išimti spaudžiant trynimo mygtuką:

[[/image/delete_route_point.png|Trinti maršruto tašką]]

== 2.6. Tarpinių taškų pozicijos keitimas ==

Pagalbinius taškus galima žemėlapyje tempti į naują vietą pele. Maršrutas bus perskaičiuotas automatiškai.

== 2.7. Transporto priemonės keitimas ==

Maršruto atkarpos gali būti skaičiuojamos vienai iš trijų transporto priemonių:
* pėstieji
* dviračiai
* automobiliai
* bekele

Prie kiekvieno taško galima nurodyti, kuria transporto priemone bus keliaujama iki kito taško. T.y. prie pirmo taško nurodoma, kokia transporto priemone keliaujama 1 -> 2, prie antro - 2 -> 3 ir t.t.

[[/image/route_segment_transport.png|Maršruto segmento transportas]]

Maršruto atkarpos spalvinamos skirtingai priklausomai nuo to, kokia transporto priemonė parinkta (spalvos atitinka mygtukų spalvas):

[[/image/route_segment_colouring.png|Maršruto segmentų spalvinimas]]

== 2.8. Bekelė ==

Bekelės „transportas“ naudojamas tada, kai maršrutas eina ne taku (arba takas tiesiog nėra pažymėtas OpenStreetMap).

Parinkus bekelės režimą, atitinkama atkarpa bus vaizduojama punktyrais tiesia linija nuo pradinio iki galutinio taško, pvz.:

[[/image/segment_offroad.png|Bekelės atkarpa]]

Kad pakeistumėte bekelės maršrutą, spauskite ant jo pele, atkarpa bus pažymėta - jos spalva pasikeis į rožinę, spauskite dar kartą ant jau pažymėtos atkarpos, ant oranžinės atkarpos tiesių viduriukų atsiras balti taškai:

[[/image/segment_offroad_2.png|Pažymėta bekelės atkarpa]]

Tempdami baltą tašką sukursite naują maršruto viršūnę:

[[/image/segment_offroad_2a.png|Redaguota bekelės atkarpa]]

Juodus taškus - viršūnes - galite tempti į reikiamą vietą, kai nereikia pridėti naujų taškų. Taip sukursite reikiamą geometriją:

[[/image/segment_offroad_3.png|Daugiau redaguota bekelės atkarpa]]

Paspaudus pele ne ant atkarpos, ji bus nužymėta:

[[/image/segment_offroad_4.png|Baigta bekelės atkarpa]]

Vėl pažymėję galėsite toliau keisti bekelės atkarpos geometriją.

== 2.9. Maršruto įrašymas ==

Baigus maršruto pakeitimus jį galima įrašyti į duomenų bazę, kad būtų galima naudoti vėliau. Tai daroma spaudžiant mygtuką „įrašyti“:

[[/image/save_route.png|Įrašyti maršrutą]]

== 2.10. Išėjimas iš maršruto režimo ==

Baigus darbą su maršrutu, galite išeiti iš maršruto režimą, spausdami mygtuką „Išjungti maršrutą“, kurį rasite toje pačioje vietoje, kur buvo mygtukas „Įjungti maršrutą“ - lango viršutiniame dešiniame kampe:

[[/image/close_route.png|Išjungti maršrutą]]

**Pastaba:** prototipe maršrutas bus tiesiog išjungtas, neįrašant ir neįspėjant. Įrašykite pakeitimus prieš spausdami šį mygtuką.

== 2.11 Maršruto rodymas ==

Sukūrus maršrutą (įrašius į db), gaunama nuoroda į jį:

[[/image/route_viewer_link.png|Maršruto peržiūros nuoroda]]

Šią nuorodą galima tiesiog atsidaryti naršyklėje ir gauti tik skaitymui skirtą maršruto peržiūrą. Pavyzdžiui galima šią nuorodą nusiųsti kitiems, gavėjai galės peržiūrėti maršrutą, bet negalės niekaip jo keisti.

Taipogi šią nuorodą galima įdėti į puslapį, dienoraštį, Wix ir pan., maršruto vaizdui straipsnyje.

Spauskite mygtuką „Kopijuoti“, kad greitai perkeltumėte maršruto peržiūros URL į iškarpinę.