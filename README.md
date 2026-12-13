# Aftur heim – v0.5 (frumgerð)

**Aftur heim** er einnar síðu vefur fyrir fólk sem hefur týnt gæludýri eða fundið dýr á vergangi.
Á síðunni má:

- sjá gæludýr sem enn er leitað að (Loki og Mía),
- bera kennsl á fundin dýr sem vantar eiganda,
- sjá dýr sem eru komin heim (Max),
- prófa sýnidæmi af tilkynningarformi.

Síðan er smíðuð úr merkingarfræðilegu HTML og CSS eftir hönnunar- og tæknilýsingu v0.5. Lýsingin fylgir ekki þessari geymslu; „bls.“ í athugasemdum og hér vísar í hana.
Í hönnunarlýsingunni heitir verkefnið „Heim aftur“, en vefurinn var endurnefndur „Aftur heim“.
Útlitið sækir fyrirmynd í Material Design 3 og stefnt er að WCAG 2.2 AA aðgengi.

**Þetta er sýniútgáfa.** Engin JavaScript, enginn bakendi og ekkert `<form>`. Ekkert er sent, vistað eða sett í vefslóð.

**Opinber slóð:** _bætist við þegar síðan hefur verið birt á GitHub Pages._

## Kröfur verkefnisins og hvar þær eru uppfylltar

| Krafa | Hvar |
|---|---|
| `<header>`, `<main>`, `<footer>` | `index.html` |
| Lógó og leiðarkerfi í haus | Loppa og „Aftur heim“, tenglarnir Týnd, Fundin og Tilkynna |
| Tengiliðaupplýsingar í fæti | Netfangið `afturheim@example.com`. `example.com` er frátekið fyrir sýnidæmi, svo póstur nær ekki til neins |
| Minnst tvö `<section>` | Fimm: inngangur, leit, fundin dýr, komin heim, tilkynning |
| `<p>`, listar, `<img>`, `<a>` | Notað í öllum hlutum |
| CSS og litapalletta | `css/styles.css`, allir litir sem breytur í `:root` |
| Google Fonts | Roboto (400–700) frá Google Fonts. `system-ui` er varaletur |
| Hover á tenglum | Undirstrikun á textatenglum, dekkri litur á hnöppum |
| Alt-texti | Lýsandi á dýramyndum, `alt=""` á kynningarmynd (skraut) |
| Ein `h1`, fyrirsagnir í röð | h1 → h2 → h3 |
| Lyklaborð og sýnilegur fókus | Allt gagnvirkt næst með Tab og fær 3 px fókuslínu |
| Athugasemdir í kóða | Við hvern meginhluta í HTML og hvern sjálfstæðan hluta í CSS |

## Skrár

```
├── index.html            Öll síðan: haus, fimm meginsvæði og síðufótur
├── css/styles.css        Breytur, grunnstílar, skipulag, íhlutir, ástand, skjábreiddir
├── assets/images/        Ljósmyndir af dýrunum í tveimur stærðum (sjá töflu)
└── README.md             Þessi skrá
```

## Skoða síðuna á Mac

1. Sæktu geymsluna (eða opnaðu möppuna hennar) í Finder.
2. Tvísmelltu á `index.html`. Hún opnast í sjálfgefnum vafra.
   Viljirðu Safari: hægrismelltu → **Open With** → **Safari**.
3. Allar slóðir eru afstæðar, svo enginn vefþjónn er nauðsynlegur. Nettenging þarf aðeins fyrir Roboto-letrið. Án hennar birtist kerfisletur.

Til að skoða símaútgáfu í Safari: **Safari → Settings → Advanced → Show features for web developers**,
síðan **Develop → Enter Responsive Design Mode** (⌥⌘R) og veldu breidd.

## Uppbygging síðunnar

| # | Hluti | Auðkenni | Athugasemd |
|---|---|---|---|
| – | Haus og leiðarkerfi | – | Týnd → `#tynd`, Fundin → `#fundin`, Tilkynna → `#tilkynna` |
| 01 | Inngangur | `#efni` (main) | Ein `h1`. Texti og aðgerðir á undan mynd í síma |
| 02 | Enn er leitað að þeim | `#tynd` | Loki og Mía, staða „Í leit“ |
| 03 | Þekkir þú þau? | `#fundin` | Fundin dýr, staða „Eiganda leitað“ |
| 04 | Komin heim | `#heim` | Max, engin aðgerð |
| 05 | Sendu inn tilkynningu | `#tilkynna` | Sýniform samkvæmt bls. 8 |
| 06 | Síðufótur | – | Merki, efni í vinnslu og netfang |

## Ákvarðanir og frávik frá hönnunarmyndum

Þegar myndir og texti stangast á ræður textinn í skjöluninni:

- **Ein aðgerð á fundarkortum.** „Hafa samband“ undir „Ég þekki þetta dýr“ er felldur niður (bls. 1).
- **Samskipti** eru opnanleg skýring með `details/summary` á hverju virku korti (bls. 8). Falinn texti greinir á milli Loka og Míu fyrir skjálesara.
- **Loppufar í stað persónutákns** við sérkenni fundinna dýra (bls. 3).
- **Skýring fyrir ofan reitina** í forminu, sem sést ekki á mynd 3 (bls. 4).
- **Hjálpartextar** undir reitum fyrir staðsetningu, dagsetningu, símanúmer og lýsingu (bls. 8).
- **Óvirkir hnappar** („Bæta við ljósmyndum“, „Senda tilkynningu“) eru daufari en á myndinni og með sýnilegri skýringu.
- **Horn á reitum** eru 8 px samkvæmt bls. 5, en virðast ávalari á myndinni.
- **Síðufótur:** atriðin þrjú (Leiðbeiningar, Um okkur, Persónuvernd) eru venjulegur texti, ekki tenglar, því efnið er ekki tilbúið. Leiðbeiningarnar tengjast ekki hönnunarskjalinu. Netfangið `afturheim@example.com` er sýninetfang.
- **Inngangshnappar** fara báðir að vali á tegund tilkynningar. Án JavaScript velja þeir ekki „Týnt“ eða „Fundið“ sjálfkrafa (bls. 8).
- **Letur:** Roboto er sótt frá Google Fonts með `display=swap`. Vafri gesta sendir því beiðni til Google. Án nettengingar er `system-ui` notað (San Francisco á Mac).
- **Viðbótarlitir** (`--ink-soft`, `--primary-hover`, `--primary-active`) eru dekkri tónar úr sama kerfi. Litaskil voru reiknuð (sjá prófanir).

## Myndir: uppruni og leyfi

Allar ljósmyndir eru með **CC0** eða **Public Domain Mark** og má nota án skilyrða, líka á opinberum vef.
Þær fundust í gegnum [Openverse](https://openverse.org). Höfundar eru nefndir hér af kurteisi þótt þess sé ekki krafist.

| Skrár | Notkun | Höfundur | Leyfi | Uppruni |
|---|---|---|---|---|
| `inngangur-640.jpg`, `-1024.jpg` | Inngangur (skraut, `alt=""`) | Lottie's pets & stuff | CC0 1.0 | [Flickr](https://www.flickr.com/photos/36943025@N07/16568072007) |
| `loki-640.jpg`, `-1024.jpg` | Loki | Image Catalog | CC0 1.0 | [Flickr](https://www.flickr.com/photos/132795455@N08/21390927346) |
| `mia-640.jpg`, `-1024.jpg` | Mía | 0959kedi | CC0 1.0 | [Flickr](https://www.flickr.com/photos/200064604@N08/54395204503) |
| `othekktur-kottur-640.jpg`, `-1024.jpg` | Óþekktur köttur | D Coetzee | CC0 1.0 | [Flickr](https://www.flickr.com/photos/29507259@N02/5523655465) |
| `othekktur-hundur-640.jpg`, `-1024.jpg` | Óþekktur hundur | rawpixel | CC0 1.0 | [rawpixel](https://www.rawpixel.com/image/6031991/photo-image-public-domain-blue-dog) |
| `max-400.jpg`, `-800.jpg` | Max | jmclellon | Public Domain Mark 1.0 | [Flickr](https://www.flickr.com/photos/60553786@N03/40051147575) |

**Tæknilegt:** hver mynd er til í tveimur breiddum. Vafrinn velur rétta stærð með `srcset` og `sizes`.
Kortin sýna myndirnar í hlutfallinu 2:1 og Max í 4:3 með `object-fit: cover`.
Á köttinn og hundinn er klasinn `.pet-card__image--high` sem sker minna ofan af svo eyrun haldist inni.

**Frávik frá hönnun:**
- Ljósmynd fannst ekki af rauðum ketti með græna ól. Sérkennin voru því breytt úr „Hvít bringa og græn ól.“ í **„Hvítt andlit og hvít bringa.“** svo lýsingin passi við myndina (bls. 3).
- Óþekkti hundurinn er hvítur, ekki ljósbrúnn og strýhærður eins og á hönnunarmynd. Bláa ólin passar við textann „Blá ól.“
- Inngangsmyndin er rétthyrnd með ávölum hornum, ekki í grænum „bletti“ eins og á hönnunarmynd.

**Til að skipta um mynd:** settu nýju skrárnar í `assets/images/`, breyttu `src`, `srcset`, `width`, `height` og `alt` í `index.html`. Gættu þess að lýsing á kortinu passi við myndina.

## Prófanir

### Prófað sjálfvirkt (13. des. 2026, Chrome án viðmóts á macOS)

| Atriði | Niðurstaða |
|---|---|
| Lárétt skrun við 320, 390, 768, 1.024 og 1.440 px | Ekkert. Breidd skjals = breidd glugga |
| Skjámyndir við sömu breiddir | Skoðaðar. Einn dálkur undir 768, tveir dálkar frá 768, inngangur í tveimur dálkum frá 1.024 |
| Tenglar | Allir 6 innri tenglar vísa á `id` sem er til. Fyrsti tengill fer í `#efni`. Auk þess einn `mailto:` tengill í fæti |
| Google Fonts | Slóðin svarar og skilar Roboto 400, 500, 600 og 700 með `font-display: swap`. Letrið birtist á skjámynd |
| `id` | Öll 43 einstök |
| `label for` | Öll 9 passa við reit. `aria-describedby` vísar á texta sem er til |
| Fyrirsagnir | Ein `h1`, fjórar `h2`, fimm `h3` í réttri röð |
| Myndir | Allar með `alt`, `width` og `height`. Allar skrár finnast. Aðalmynd hlaðin strax, aðrar `lazy` |
| Gögn | Ekkert `<form>`, engin `<script>`. Hnappar eru `type="button"` og `disabled` |
| Litaskil (reiknuð) | Meginlitur texta 12,49 og 11,51 · hvítt á dökkgrænu 7,89 · ferskjumerki 6,49 · grænt merki 8,1 · aukatexti 6,38–6,92 · útlínur 5,2 · ljós texti í fæti 6,47. Allt yfir 4,5∶1 |

Lagað eftir prófun: leiðarkerfið fór í þrjár línur við 320–390 px og tvískipta valið afmyndaðist í síma.

### Bíður handvirkrar prófunar (bls. 9)

Skráðu vafra, skjábreidd, niðurstöðu og frávik við hverja prófun.

- [ ] **01 Leiðarkerfi:** Smelltu á Týnd, Fundin og Tilkynna. Ýttu á Tab strax á eftir. Fókus á að halda áfram í réttum hluta. Prófaðu sleppitengilinn (Tab einu sinni efst → Enter).
- [ ] **02 Skjábreidd:** Responsive Design Mode við 320, 390, 768, 1.024 og 1.440 px. Prófaðu einnig 200% textastækkun (⌘+ nokkrum sinnum).
- [ ] **03 Lyklaborð:** Tab og Shift+Tab í gegnum alla síðuna. Bilslá opnar „Hafa samband“ og „Ég þekki þetta dýr“. Örvar færa val milli „Týnt“ og „Fundið“. Fókuslína sést alltaf.
  *Í Safari:* kveiktu á **Settings → Advanced → Press Tab to highlight each item**, annars sleppir Tab tenglum.
- [ ] **04 Skjálesari:** VoiceOver (⌘F5) í Safari. Athugaðu eina h1, röð h2/h3, alt-texta, heiti reita, valda tegund, stöðu hvers dýrs og að „Hafa samband við eiganda Loka“ og „…Míu“ greinist í sundur.
- [ ] **05 Litaskil:** Mældu í vafra, líka fókus- og hover-ástand.
- [ ] **06 Gögn:** Veldu „Fundið gæludýr“, slepptu nafni, ýttu á Enter í reit. Ekkert á að gerast. Staðfestu í **Develop → Show Web Inspector → Network** og **Storage** að engin beiðni eða vistun verði.
- [ ] **07 Efnispróf:** Finnur lesandi týnt dýr, dýr sem vantar eiganda og lokið mál? Max sýnir enga beiðni um aðstoð. Skýring fylgir óvirkum hnöppum.
- [ ] **Letur:** Athugaðu Þ, ð, æ og broddstafi.
- [ ] **Aðrir vafrar:** Firefox og Edge.

## Opin atriði fyrir næstu útgáfu

- Velja samskiptaleið (bls. 9).
- Staðfesta efni síðufótar: Leiðbeiningar (`assets/docs/leidbeiningar.pdf`), Um okkur, Persónuvernd.
- Íhuga að vista Roboto sjálf (WOFF2 í `assets/fonts/`) svo gestir sendi ekki beiðni til Google.
- Bæta opinberri slóð efst í þessa skrá eftir birtingu.
- Ákveða hvort lítil JavaScript-viðbót eigi að velja tegund tilkynningar út frá inngangshnappi.
