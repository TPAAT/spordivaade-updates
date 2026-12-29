# Spordivaate esmane paigaldamine

Juhend Windows 10 ja Windows 11 arvutile, Androidi telefonile ja tahvlile ning Android TV / Google TV seadmele. Näited lähtuvad Windowsi versioonist **1.22** ja Androidi versioonist **0.23**. Allolevad allalaadimislingid viivad alati uusima avaldatud väljalaske failideni.

## Sisukord

1. [Enne alustamist ja õige faili valimine](#enne-alustamist)
2. [Windows 10 / Windows 11](#windows)
3. [Androidi telefon / tahvel](#android-telefon)
4. [Android TV / Google TV](#android-tv)
5. [Delfi sisselogimine ja esimene video](#esimene-kasutus)
6. [Järgmiste versioonide paigaldamine](#uuendamine)
7. [Probleemide lahendamine](#probleemid)
8. [Juhendi jagamine](#jagamine)

<a id="enne-alustamist"></a>
## 1. Enne alustamist

Vaja on internetiühendust. Tasuliste videote vaatamiseks on vaja enda Delfi kontot ja tellimust, mis annab õiguse valitud ülekannet vaadata. Spordivaate paigaldamine ise tellimust ei lisa. Kasuta iga seadme rakenduses enda kontot.

| Seade | Vajalik süsteem | Allalaadimine |
| --- | --- | --- |
| Windowsi PC | Windows 10 või Windows 11; .NET Framework 4.8 või 4.8.1; Microsoft Edge WebView2 Runtime | [Spordivaade-Windows.zip](https://github.com/TPAAT/spordivaade-updates/releases/latest/download/Spordivaade-Windows.zip) |
| Androidi telefon või tahvel | Android 11 või uuem | [Spordivaade-Android.apk](https://github.com/TPAAT/spordivaade-updates/releases/latest/download/Spordivaade-Android.apk) |
| Android TV / Google TV | Android TV OS 11 või uuem | [Sama Androidi APK](https://github.com/TPAAT/spordivaade-updates/releases/latest/download/Spordivaade-Android.apk) |

Android TV juhend sobib näiteks STRONG LEAP-S3 V2 ja MECOOL KD3 seadmetele. Süsteemiversiooni saab vaadata seadme **Seaded → Süsteem → Teave** alt; mõnes TV-s on tee **Seaded → Seadme eelistused → Teave**. Google TV kasutajaliidese all töötab Android TV OS.

Hisense VIDAA, Samsung Tizen ja LG webOS ei paigalda Androidi APK-d. Sellise teleriga saab kasutada sobivat eraldi Android TV / Google TV boksi või pulka.

### Kuidas GitHubist õige fail leida?

Ülalolevad otselingid alustavad kohe allalaadimist. Teine võimalus on avada [uusima väljalaske leht](https://github.com/TPAAT/spordivaade-updates/releases/latest) ja leida failide jaotis **Assets**. Vajadusel vajuta jaotise avamiseks selle pealkirjale.

- Windowsi jaoks vali **Spordivaade-Windows.zip**.
- Telefoni, tahvli ja Android TV jaoks vali **Spordivaade-Android.apk**.
- **Source code (zip)** ja **Source code (tar.gz)** ei ole rakenduse paigalduspaketid.
- `spordivaade-update.json` ja `SHA256SUMS.txt` on uuendus- ja kontrollfailid; tavakasutaja ei pea neid eraldi avama.

Avaliku väljalaske allalaadimiseks ei ole GitHubi kontot ega GitHubi rakendust vaja.

<a id="windows"></a>
## 2. Windows 10 ja Windows 11

### Samm 1. Laadi ZIP alla

1. Ava arvuti veebibrauseris [Windowsi allalaadimislink](https://github.com/TPAAT/spordivaade-updates/releases/latest/download/Spordivaade-Windows.zip).
2. Oota allalaadimise lõpuni. Fail asub tavaliselt kaustas **Allalaadimised / Downloads** ja kannab nime `Spordivaade-Windows.zip`.
3. Kui brauser näitab küsimust faili salvestamise kohta, vali salvestamine. Kasuta selle juhendi linki või hoidla `TPAAT/spordivaade-updates` väljalaske faili.

### Samm 2. Paki kogu ZIP lahti

1. Ava **File Explorer / Failihaldur** ja kaust **Allalaadimised**.
2. Vajuta ZIP-failil hiire paremat nuppu ja vali **Ekstrakti kõik / Extract All**.
3. Vali püsiv kaust, kuhu sul on kirjutamisõigus, näiteks oma kasutaja **Dokumendid → Spordivaade**. Uuendaja peab saama selles kaustas faile asendada.
4. Vali **Ekstrakti / Extract** ja oota toimingu lõppu.
5. Ava lahtipakitud kaust. Kui selle sees on veel rakenduse kaust, ava ka see, kuni näed faili `Spordivaade.exe`.

**Hoia kogu lahtipakitud pakett koos.** EXE kõrval peavad alles jääma kaasas olevad DLL-id, seadistusfail, `Spordivaade.Updater.exe` ning kaustad `assets`, `ui`, `x64` ja `x86`. Ära käivita rakendust otse ZIP-i seest ega kopeeri ainult EXE-faili teise kohta.

### Samm 3. Käivita rakendus

1. Tee failil **Spordivaade.exe** topeltklõps.
2. Esmakordsel käivitamisel lase rakendusel Delfi loend laadida.
3. Jätka juhendi osaga [Delfi sisselogimine ja esimene video](#esimene-kasutus).

Tegemist on ZIP-ist kasutatava rakendusega: eraldi **Setup**-paigaldajat ei ole. Tavaliseks käivitamiseks ei pea rakendust administraatorina avama.

### Kui Windowsis puudub vajalik lisa

Vajalikud komponendid võivad arvutis juba olemas olla. Kui Spordivaade käivitub ja sisselogimisvaade avaneb, ei ole vaja neid uuesti paigaldada.

| Komponent | Mida teha, kui see puudub? |
| --- | --- |
| .NET Framework 4.8 või 4.8.1 | Ava [Microsofti .NET Framework 4.8 leht](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48), vali **Runtime**, käivita allalaaditud paigaldaja ja järgi selle juhiseid. Developer Packi pole rakenduse kasutamiseks vaja. Kui uuem ühilduv 4.8.1 on juba olemas, ei pea 4.8 eraldi paigaldama. |
| Microsoft Edge WebView2 Runtime | Ava [Microsofti WebView2 allalaadimisleht](https://developer.microsoft.com/microsoft-edge/webview2/#download). Vali **Evergreen Bootstrapper**, mis laadib sobiva Runtime'i alla, ning käivita paigaldaja. Vajadusel on samal lehel arhitektuuri järgi valitav Evergreen Standalone Installer. |

Pärast lisade paigaldamist käivita Spordivaade uuesti. Kui paigaldaja nõuab arvuti taaskäivitamist, tee seda enne rakenduse uut avamist. Komponentide paigaldamisel võib Windows küsida administraatori kinnitust.

### Töölaua otsetee

Leia lahtipakitud kaustast `Spordivaade.exe`, vajuta paremat hiirenuppu ning vali **Saada → Töölaud (loo otsetee)**. Windows 11-s võib esmalt vaja olla valida **Kuva rohkem suvandeid / Show more options**. Otsetee kasutab samasse kausta jäetud rakendust; ära tõsta EXE-t ennast töölauale.

<a id="android-telefon"></a>
## 3. Androidi telefon ja tahvel

Telefonile ja tahvlile sobib **sama APK**. Vajalik on **Android 11 või uuem**. Näiteks Android 13-ga Samsung Galaxy S20 FE vastab süsteemiversiooni nõudele.

### Samm 1. Laadi APK telefoni või tahvlisse

1. Ava seadmes Chrome, Samsung Internet või muu veebibrauser.
2. Ava [Androidi APK otselink](https://github.com/TPAAT/spordivaade-updates/releases/latest/download/Spordivaade-Android.apk). Võid ka aadressiribale sisestada **`https://is.gd/spordivaade`**.
3. Kui brauser küsib APK allalaadimiseks kinnitust, kontrolli, et avasid selle juhendi lingi, ja kinnita allalaadimine.
4. Oota faili `Spordivaade-Android.apk` allalaadimise lõpuni.

### Samm 2. Ava APK

Puuduta brauseri allalaadimiste loendis faili. Kui allalaadimise teadet enam näha pole, ava telefoni **Failid / Files** või Samsungis **Minu failid / My Files**, seejärel **Allalaadimised / Downloads**, ja puuduta APK-d.

### Samm 3. Anna vajadusel paigaldusluba

Android võib teatada, et sellest allikast ei ole lubatud rakendusi paigaldada. APK puhul tähendab **allikas rakendust, mis faili avab**: näiteks Chrome, Samsung Internet või Minu failid.

1. Vali teates **Seaded / Settings**.
2. Leia avanenud vaates valik **Luba sellest allikast / Allow from this source** ja lülita see sisse just faili avanud rakendusele.
3. Mine tagasi APK paigaldamise vaatesse.
4. Vali **Paigalda / Install**. Kui paigaldusvaade sulgus, ava APK allalaadimistest uuesti.

Kui pead loa seadetest ise leidma, kasuta seadete otsingut: **Tundmatute rakenduste installimine** või **Install unknown apps**. Menüü asub olenevalt mudelist näiteks:

- **Seaded → Rakendused → Erijuurdepääs → Tundmatute rakenduste installimine**;
- uuemas Samsungis **Seaded → Turvalisus ja privaatsus → Veel turvaseadeid → Tundmatute rakenduste installimine**.

Menüüde tõlked ja asukohad erinevad Androidi ja One UI versiooniti. Luba antakse valitud rakendusele, mitte kõigile allikatele korraga. [Samsungi ametlik selgitus paigaldusloa kohta](https://www.samsung.com/ae/support/mobile-devices/how-to-enable-permission-to-install-apps-from-unknown-source-on-my-samsung-phone/).

### Samm 4. Ava Spordivaade

1. Kui paigaldus lõpeb, vali **Ava / Open**.
2. Edaspidi leiad rakenduste loendist **Spordivaate** ikooni.
3. Jätka osaga [Delfi sisselogimine](#esimene-kasutus).

Pärast paigaldamist võid brauseri või failihalduri paigaldusloa samast seadete vaatest tagasi välja lülitada. See ei takista Spordivaate kasutamist. Rakenduse enda kaudu tulevaste uuenduste paigaldamiseks antakse vajadusel eraldi luba **Spordivaatele**; vt [uuendamine](#uuendamine).

<a id="android-tv"></a>
## 4. Android TV ja Google TV

Kõige lühema sisestamisega variant on APK allalaadimine otse TV-s **Downloader by AFTVnews** abil. Telefoni ega USB-kaablit ei ole selle meetodi jaoks vaja.

### Samm 1. Paigalda Downloader

1. Ühenda TV või Android TV boks internetti.
2. Ava TV-s **Google Play pood** või Google TV vaade **Rakendused / Apps** ja rakenduste otsing.
3. Otsi nime **Downloader by AFTVnews**. Arendaja on **AFTVnews.com**. Kontrollimiseks: [ametlik Google Play leht](https://play.google.com/store/apps/details?id=com.esaba.downloader).
4. Vali **Paigalda / Install**, oota lõpuni ja ava Downloader. Play poest abirakenduse paigaldamiseks võib olla vaja TV-sse lisatud Google'i kontot.

### Samm 2. Sisesta lühilink

1. Ava Downloaderis **Home / Avaleht**.
2. Vali aadressi või URL-i sisestamise väli ja ava puldi OK-nupuga ekraaniklaviatuur.
3. Sisesta täpselt järgmine aadress, väikeste tähtedega ja tühikuteta:

   **`https://is.gd/spordivaade`**

4. Vali **Go / Mine** ja oota APK allalaadimist.
5. Kui avaneb failitoimingu vaade, vali **Install / Paigalda**.

See on veebiaadress, mitte Downloaderi numbriline lühikood. Link suunab GitHubi uusima väljalaske failini `Spordivaade-Android.apk`. Üldjuhul pole kogu pikka GitHubi aadressi teleris vaja sisestada.

### Samm 3. Luba Downloaderil APK paigaldada

Kui TV ütleb, et sellest allikast ei saa rakendusi paigaldada:

1. Vali teates **Seaded / Settings**.
2. Luba rakendusele **Downloader** tundmatute rakenduste paigaldamine.
3. Vajuta puldil **Tagasi**, et naasta paigaldusvaatesse.
4. Vali **Paigalda / Install**. Vajadusel ava Downloaderi jaotisest **Files / Failid** allalaaditud APK uuesti.

Kui luba tuleb käsitsi leida, on tavalised menüüteed:

- **Seaded → Rakendused → Rakenduste erijuurdepääs → Tundmatute rakenduste installimine**;
- **Seaded → Seadme eelistused → Turvalisus ja piirangud → Tundmatud allikad**.

Vali loendist **Downloader**. Seadme keelest olenevalt on pealkirjad **Special app access**, **Install unknown apps** või **Security & restrictions → Unknown sources**.

**Kui see valik on Google TV-s peidetud:** mõnel mudelil tuleb esmalt nähtavale tuua arendajavalikute menüü. Ava **Seaded → Süsteem → Teave → Android TV OS-i järgu number / Android TV OS build** ja vajuta sellel puldi OK-nuppu seitse korda. Seejärel ava paigaldusloa vaade uuesti ning luba Downloader. USB-silumist selle paigaldusviisi jaoks sisse lülitama ei pea. Lapse- või hallatud profiili piirangute korral kasuta seadme omaniku tavaprofiili ja selle lubatud seadeid. [Google TV kogukonna juhis peidetud valiku kohta](https://support.google.com/googletv/thread/269270509/install-unknown-apps?hl=en).

### Samm 4. Ava Spordivaade

1. Vali pärast paigaldamist **Ava / Open**.
2. Edaspidi ava TV **Rakendused / Apps** loend ja vali **Spordivaade**. Soovi korral lisa see TV avalehe lemmikutesse; toiming sõltub TV avalehe versioonist.
3. Liigu puldi nooltega, vali **OK**-ga ja naase **Tagasi**-nupuga.
4. Jätka osaga [Delfi sisselogimine](#esimene-kasutus).

TV-s asub **Uuendused** päises Delfi konto kõrval ja **↻** värskendusnupp spordiala filtri kõrval. Kõigi leitud otseülekannete nägemiseks vali **Kava** ja spordialaks **Kõik**.

Pärast esmast paigaldamist võib Downloaderi paigaldusloa välja lülitada. Kui edaspidi uuendad Spordivaate seest, küsitev paigaldusluba tuleb anda **Spordivaatele**, mitte Downloaderile.

### Varuvariant: saada APK telefonist TV-sse

Kui Downloader ei ole TV Play poes saadaval, saad kasutada rakendust [Send files to TV](https://play.google.com/store/apps/details?id=com.yablio.sendfilestotv).

1. Paigalda Send files to TV nii Androidi telefoni kui ka TV-sse. Ühenda mõlemad samasse koduvõrku.
2. Laadi telefoni [Spordivaate APK](https://github.com/TPAAT/spordivaade-updates/releases/latest/download/Spordivaade-Android.apk).
3. Ava TV-s Send files to TV ja vali **Receive / Võta vastu**.
4. Ava telefonis sama rakendus, vali **Send / Saada**, vali allalaaditud APK ning vastuvõtjaks oma TV.
5. Ava TV-s vastuvõetud fail ja vali paigaldamine. Kui vastuvõturakendus faili avada ei saa, ava see TV failihalduriga rakenduses määratud vastuvõtukaustast.
6. Anna paigaldusluba sellele rakendusele, mis TV-s APK avab, ning vali **Paigalda**.

<a id="esimene-kasutus"></a>
## 5. Delfi sisselogimine ja esimene video

### Logi Delfisse sisse

1. Ava Spordivaade ja lase videote loendil laadida.
2. Vali ülaservast **Delfi konto** (vanemas telefoni või tahvli versioonis **Konto**). Androidis pääseb samasse kohta ka **Seaded → Delfi konto / sisselogimine** kaudu.
3. Avaneb Delfi sisselogimisvaade. Kui Delfi küsib esmalt küpsiste eelistusi, tee valik ja jätka sisselogimist.
4. Sisesta Delfi vormile enda e-posti aadress või kasutajanimi ja parool. Delfi võib küsida e-posti ja parooli eraldi sammudes. TV-s vali väli puldi OK-nupuga ning sisesta tekst ekraaniklaviatuuriga.
5. Lõpeta Delfi küsitud kinnitused. Pärast õnnestunud sisselogimist vali rakenduses **Tagasi** või **Tagasi loendisse**.

Sisselogimise vormi pakub Delfi. Konto seanss säilib selles seadmes rakenduse sees, mistõttu tavaliselt ei pea järgmisel avamisel uuesti sisse logima. Delfi võib seansi aegumisel uut sisselogimist nõuda. Telefonis sisselogimine ei logi eraldi TV rakendust automaatselt sisse.

Kui TV-s mõni Delfi vormi nupp puldiga ei aktiveeru ja konto vaates on **Hiir**-valik, saad sellega kasutada ekraanikursorit: nooled liigutavad kursorit ja OK klõpsab.

### Vali ülekanne

- **Kava** näitab ülekandeid kuupäevade kaupa; **Järelvaatamine** lõppenud ülekandeid; **Podcast** nelja valitud podcasti episoode.
- Filtriga **Spordiala** saad loendit kitsendada.
- Kaardil on spordiala, liiga, mängu või saate nimi, aeg, olek ja lingiinfo. Puuduva info kohal näidatakse näiteks **Liiga teadmata**.
- Video avamiseks klõpsa või puuduta kogu kaarti; TV-s vali kaart ja vajuta **OK**.
- **Link pole veel avaldatud** tähendab, et kirjel pole praegu avatavat videolinki. See ei tähenda, et rakendus on valesti paigaldatud.
- Loendi uuesti laadimiseks vali **Spordiala / Saade** filtri kõrval **↻ Värskenda**. See värskendab Delfi sisu; rakenduse versiooni uuendatakse eraldi **Uuendused** alt.

Video juhtnupud asuvad ülaservas. Pausi ajal muutuvad juhtnupud nähtavaks. Android TV-s saab puldi paremat või vasakut noolt all hoides kiiresti edasi või tagasi kerida, kui ülekanne kerimist võimaldab. Otseülekande algusest vaatamine sõltub Delfi konkreetse ülekande võimalustest ja vaatamisõigusest.

### Nuppude paigutus ja Delfi allikad

Alates Windowsi **1.22** ja Androidi **0.23** versioonist paikneb **↻ Värskenda** kohe **Spordiala / Saade** filtri kõrval. **Uuendused** ja **Delfi konto** on päises; Androidis on seal ka **Seaded**. Kitsas telefoni püstvaates on rakenduse nimi esimesel real ning päise nupud teisel real.

Tavalise Delfi loendi jaoks skannitakse nelja allikat: [ülekannete kava](https://tv.delfi.ee/leht/ulekanded-kava/), [ülekanded](https://tv.delfi.ee/kategooria/67369880/ulekanded), [saated](https://tv.delfi.ee/kategooria/66960882/saated) ja [Delfi Sport](https://sport.delfi.ee/). Uudiste kategooriat `75507921` enam ei skannita. Podcastidel on allpool kirjeldatud eraldi allikad. Olemasolev kava ja Saadete / Delfi Spordi vahemälu säilivad uuendamisel.

### Podcast

See jaotis on nii Windowsis kui ka Android TV-s, telefonis ja tahvlis. Varasem **Videod ja saated** vahekaart kannab nüüd nime **Podcast**.

1. Ava **Podcast**. Rakendus laeb episoodide loendi alles selle jaotise avamisel, et TV avalehe laadimine ei pikeneks.
2. Filtrist **Saade** vali **Kõik**, **Mehed ei nuta**, **Pihtas põhjas**, **Pall ei valeta**, **Kuues mees**, **Unibet Stuudio Jalkasaade**, **Unibet Stuudio Kossusaade** või **Unibet Stuudio 1–1**.
3. Kaardil näed sarja nime, allikat, episoodi pealkirja ja ilmumiskuupäeva. **Ilmunud** tähistab episoodi avaldamise kuupäeva.
4. Vali episoodi kaart. Delfi TV ja Delfi Tasku episood avatakse rakenduse pleieris. **Kuues mees** ja Unibet Stuudio episoodid avanevad Spordivaate enda videovaates YouTube'i ametlikus pleieris. Eraldi YouTube'i rakendust või brauserit pole vaja avada. Vaates on **Tagasi**, **−10 s**, **Esita / Paus**, **+10 s** ja **Täisekraan**. Video käivitub võimalusel automaatselt heliga; kui automaatne käivitumine on piiratud, vajuta **Esita**.
5. Uute episoodide otsimiseks vali selles jaotises **Värskenda / ↻**. Kui mõni allikas ajutiselt ei vasta, jäävad varem salvestatud episoodid alles.

„Kuues mees” jaoks on kaks veebiallikat ja rakendusega kaasas 10 kontrollitud episoodi varuloend. Lingid on seetõttu nähtavad ka esmasel avamisel, kui episoodivoog ajutiselt ei vasta. Video vaatamiseks on internetti endiselt vaja. Võrguvea teates nimetatakse tõrkuv allikas; vali **↻ Värskenda**, et proovida uusi episoode uuesti otsida.

Android **0.23** avab YouTube'i video automaatselt **rõhtvaates ja täisekraanil**, peites Spordivaate nupurea ning Androidi süsteemiribad. Puldi või seadme **Tagasi** toob esmalt tagasi Spordivaate nupud; järgmine **Tagasi** väljub videost. Nupp **Täisekraan** peidab rakenduse nupud uuesti. Windowsi **1.22** YouTube'i vaates peidab **Täisekraan** samuti Spordivaate nupurea; **F11 / Esc** taastab tavalise vaate. YouTube'i enda juhtnupud jäävad kasutatavaks. Kui automaatne käivitumine on piiratud ja Spordivaate nupud on peidetud, vali YouTube'i pleieri keskel **Esita**.

YouTube'i enda juhtnupud, reklaamid ja vaatamispiirangud säilivad. Kui video omanik sisseehitatud esitamist ei luba, näidatakse pleieris vastavat teadet. Delfi taasesituse erinupud (kaadrisamm, tagurpidi aegluup ja A–B kordus) YouTube'i videovaates ei rakendu. **Tagasi** viib samasse Podcasti loendisse.

Allikad: [Mehed ei nuta – Delfi TV](https://tv.delfi.ee/kategooria/79264738/mehed-ei-nuta), [Pihtas põhjas – Delfi TV](https://tv.delfi.ee/kategooria/92533391/pihtas-pohjas), [Pall ei valeta – Delfi Tasku](https://tasku.delfi.ee/podcast/e6b5f510-1866-430b-a945-5b4d785728c7), [Kuues mees – Epicbet Eesti YouTube'i esitusloend](https://www.youtube.com/playlist?list=PLPK4W30z_L1c).

Loend koondab nendelt allikalehtedelt kättesaadavad episoodid ega pruugi sisaldada kogu ajaloolist arhiivi. YouTube'i kanalilt lisatakse ainult **Kuues mees**; kanali teisi saateid ja reklaame loendisse ei lisata. Kava otseülekanded jäävad eraldi **Kava** jaotisse.

### Unibet Stuudio: kolm eraldi saadet

Vali **Podcast → Saade** ja sealt **Unibet Stuudio Jalkasaade**, **Unibet Stuudio Kossusaade** või **Unibet Stuudio 1–1**. Jalgpalli- ja korvpallisaated on erinevad sarjad ning nende episoodid kuvatakse eraldi. „1–1” on intervjuusari.

Rakendus otsib uusi osi [Unibet Eesti Live-lehelt](https://www.youtube.com/@UnibetEesti/streams), [Videos-lehelt](https://www.youtube.com/@UnibetEesti/videos) ja kanali avalikust episoodivoost. „1–1” osad on Videos-lehel. Vajuta **↻ Värskenda**, et leitud uusi episoode lisada. Igal videol on üks link ning loend on järjestatud uuemast vanemani.

Kaasas on 68 selle väljalaske ettevalmistamisel kontrollitud Unibeti episoodi: **41 jalkasaadet**, **18 kossusaadet** ja **9 intervjuud**, koos avaldamiskuupäevadega. Nii on lingid nähtavad ka esmakordsel avamisel, kui YouTube'i loendi laadimine ajutiselt ei õnnestu. Video vaatamiseks on internetti vaja. Värskendamine säilitab varem salvestatud episoodid; tulevased leitavad osad lisanduvad samasse sarja.

Videod avanevad rakenduse sees YouTube'i ametlikus pleieris, sama täisekraani käitumisega nagu „Kuues mees”. YouTube'i enda juhtnupud, reklaamid ja sisupiirangud säilivad.

<a id="uuendamine"></a>
## 6. Järgmiste versioonide paigaldamine

Windowsi versioon **1.22** ja Androidi versioon **0.23** kontrollivad GitHubist uuendusi käivitamisel ja avatud loendivaates ligikaudu kord tunnis, kui automaatne kontroll on sisse lülitatud. Uuema versiooni leidmisel ilmub aken **Paigalda / Hiljem**. Video vaatamist see aken ei katkesta.

**Paigalda** alustab allalaadimist ja uuendamist. **Hiljem** lükkab sama versiooni automaatse meeldetuletuse vähemalt ööpäevaks edasi; sama käivituse ajal automaatset küsimust uuesti ette ei tooda. Uuem väljalase võib tuua uue teate. **Uuendused** alt saad kontrolli ja paigaldamise igal ajal käsitsi käivitada. Android küsib lisaks süsteemset paigalduskinnitust.

Kui kasutad varasemat versiooni ja hüpikakent ei ilmu, ava uue versiooni saamiseks **Uuendused → Kontrolli uuesti** ning käivita paigaldamine sellest vaatest. Siin kirjeldatud uus Androidi küsimus rakendub pärast versiooni **0.23** paigaldamist.

### Windows

1. Lõpeta video vaatamine ja ava videote loend.
2. Vali **Uuendused** ja vajadusel **Kontrolli uuesti**.
3. Kui uus versioon on saadaval, vali **Uuenda ja taaskäivita**.
4. Oota allalaadimise ja kontrollimise lõppu. Rakendus suletakse, failid asendatakse samas kaustas ja rakendus avatakse uuesti.

Konto ja seaded säilivad. Kui kaustas puudub kirjutamisõigus, kasuta oma kasutaja kausta paigutatud tervet rakenduse paketti. Käsitsi uuendamiseks sulge vana rakendus ja paki uue ZIP-i **kogu sisu** olemasolevasse rakenduse kausta, kinnitades samanimeliste failide asendamise.

Androidi **0.23** telefonis, tahvlis ja TV-s ilmub sama **Paigalda / Hiljem** küsimus ka siis, kui avad **Uuendused** ja valid **Kontrolli uuesti** ning leitakse uuem versioon. Käsitsi kontroll võib uuendust uuesti pakkuda ka pärast varasemat **Hiljem** valikut. Juba paigaldatud või vanemat versiooni ei pakuta. Automaatne teade ei ilmu video vaatamise ega sisselogimise ajal.

### Android TV, telefon ja tahvel

1. Ava avalehel **Uuendused** või **Seaded → Tarkvara uuendused**. Kui nupp näitab **Uuenda**, on uus versioon leitud.
2. Vali vajadusel **Kontrolli uuesti**. Uuema versiooni leidmisel vali hüpikaknas **Paigalda**. Varasemas rakenduse versioonis kasuta selle asemel nuppu **Laadi alla ja uuenda**.
3. Kui küsitakse paigaldusluba, vali **Ava seaded** ning luba tundmatute rakenduste paigaldamine **Spordivaatele**.
4. Tule tagasi ja vali vajadusel **Paigalda uuendus**. Kinnita Androidi vaates **Paigalda / Install**.
5. Kui paigaldus on lõppenud, ava Spordivaade uuesti.

See luba on eraldi brauseri, failihalduri või Downloaderi loast, sest nüüd avab APK rakendus Spordivaade ise. Käsitsi uuendamiseks laadi uus APK samast lingist ja paigalda **olemasoleva peale**.

**Ära eemalda vana rakendust ega kustuta rakenduse andmeid tavapärase uuendamise käigus.** Nii säilivad Delfi seanss ja seaded. Uuenduste kontrolli saab uuenduste vaates sisse või välja lülitada. Video vaatamist uuendaja ise ei katkesta.

<a id="probleemid"></a>
## 7. Probleemide lahendamine

| Probleem | Mida kontrollida või teha? |
| --- | --- |
| Windowsis on puudu DLL või rakendus ei leia oma faile | Paki **kogu ZIP** lahti ja käivita EXE sellest kaustast. Ära käivita seda ZIP-i seest ega eraldi kopeeritud EXE-na. |
| Windows teatab WebView2 puudumisest | Paigalda ülal viidatud Microsofti **Evergreen WebView2 Runtime**, seejärel käivita rakendus uuesti. |
| Windows teatab .NET Frameworki puudumisest | Paigalda **.NET Framework 4.8 Runtime**, kui ühilduvat 4.8 / 4.8.1 pole juba olemas. |
| APK asemel laadisin lähtekoodi ZIP-i | Ava väljalaske **Assets** ning vali **Spordivaade-Android.apk**. Source code ei ole APK. |
| Android ei luba paigaldada | Anna **Tundmatute rakenduste installimine** luba just sellele rakendusele, mis APK avas. Rakenduse enda uuendamisel on allikas **Spordivaade**. |
| Android ütleb „Rakendust ei installitud” või „Paketi parsimisel ilmnes probleem” | Kontrolli Androidi versiooni: vaja on **11 või uuemat**. Kontrolli vaba salvestusruumi ning laadi APK uuesti lõpuni alla. Kui sama nimega rakendus on juba olemas ja teade räägib paketikonfliktist või allkirjast, ära eemalda seda kohe: pane täpne veateade kirja ja küsi abi. |
| TV-s paigaldusloa menüüd ei leia | Proovi APK paigaldamine esmalt Downloaderis avada ja mine loa juurde selle teatest. Vajadusel kasuta [TV juhendi](#android-tv) menüüteid ja peidetud valiku selgitust. |
| TV-s Spordivaate ikooni ei näe | Vaata kogu **Rakendused / Apps** loendit. Süsteemi **Seaded → Rakendused → Spordivaade** alt saab kontrollida, kas rakendus on paigaldatud, ja vajadusel selle avada. |
| Sisselogimisvaade ei avane lõpuni | Kontrolli internetti ning vali konto vaates **Proovi uuesti**, kui see on saadaval. Kui näed Delfi vormi, lõpeta seal küsitud küpsiste või konto kinnitused. |
| Tasuline video ei avane | Kontrolli, kas oled **selles seadmes** Delfi kontoga sisse logitud ja tellimus sisaldab valitud ülekande vaatamisõigust. Kui sama video ei tööta ka Delfi enda lehel, kontrolli teenuse või tellimuse olukorda. |
| Mäng on kavas, kuid link puudub | Vajuta **Värskenda / ↻**. Tulevase ülekande link ei pruugi veel olla avaldatud. Kui mäng juba käib ja Delfi lehel on link olemas, lisa abipalvesse mängu nimi, aeg ja Delfi lehe aadress. |
| Android TV loend ei lae või jääb laadima | Proovi **↻ Värskenda**, seejärel sule ja ava rakendus uuesti. Vaata **Seaded → Delfi loendi diagnostika** infot ning lisa see abipalvesse. Ära kustuta esimese sammuna kontoandmeid. |
| Uuenduste kontroll ebaõnnestub | Kontrolli internetti ja proovi **Kontrolli uuesti**. Vajadusel kasuta selle juhendi allalaadimislinki ja uuenda käsitsi olemasoleva peale. Kontrolli tõrge ei kinnita, et versioon on uusim. |

Kui paigaldamine jääb turvahoiatuse tõttu pooleli, pane kirja hoiatuse täpne tekst ja kontrolli, et fail pärineb selle hoidla väljalaskest. Küsi nõu konkreetse teate põhjal.

Abi küsides lisa seadme mudel, operatsioonisüsteemi versioon, Spordivaate versioon ja veateade. Ära lisa oma parooli ega kontoseansi andmeid. Rakenduse versiooni näed **Uuendused** vaates; Androidis ka süsteemi rakenduse teabest.

<a id="jagamine"></a>
## 8. Juhendi ja rakenduse jagamine

Tuttavale võid saata [selle paigaldusjuhendi](https://github.com/TPAAT/spordivaade-updates/blob/main/PAIGALDAMINE.md) või [hoidla avalehe](https://github.com/TPAAT/spordivaade-updates). TV-sse otse sisestamiseks sobib **[is.gd/spordivaade](https://is.gd/spordivaade)**. Need lingid jäävad kasutatavaks ka järgmiste versioonide ilmumisel.

Iga kasutaja logib rakenduses sisse enda Delfi kontoga. Jaga rakenduse allalaadimislinki, mitte enda sisselogimisandmeid ega rakenduse kontoandmete kausta.
