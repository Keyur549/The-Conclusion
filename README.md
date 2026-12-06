# જ્ઞાન શોધ - The Conclusion

Gujarati real-time Quiz-Bingo game. Host projector par Question ane 3x3 Card Draw chalave, Players potana phone par 5x5 Card ma sacho jawab dabave. Surprise, Power Cards, Chaos, Keys / Vault, Mystery Image ane Line / Full House / Score / Zone na Winners sathe ant ma Scratch Card + Certificate male.
Stack: Node.js + Express + Socket.IO (backend), `host.html` ane `player.html` (frontend). Render par deploy karay.

## Game flow
1. Host `/host` (athva `/admin`) par login kari **Room** banave (Room Code `GYAN` + 4 akshar). Lobby ma Room QR / link dekhay, Players Join kare. Host "Join Timer" (5:00, +1 min) mukhi shake.
2. Game **4 Phase** nu che, darek Phase ma **`PHASE_LEN` = 9 Question** (kul 36). Default Phase na naam (`PHASE_NAMES_DEF`): આરંભ, મનન, સાધના, સિદ્ધિ. Host Create Room ma athva pachhi naam badli shake (max 40 akshar). Default ma 36 Question server ma built-in che; potana Question nakho to te vapray.
3. Phase 1 = Question 1-9, Phase 2 = 10-18, Phase 3 = 19-27, Phase 4 = 28-36 (list na kram pramane). 36 thi vadhu Question hoy to vadharana Question chhella Phase ma jay.
4. **Card = 25 jawab** (5x5). Darek Phase na pool ma thi random jawab Card par aave: `CARD_QUOTA` = `[6,6,6,7]` (6 + 6 + 6 + 7 = 25). Etle Phase 1-3 na 9 ma thi 6 ane Phase 4 na 9 ma thi 7 jawab Card par hoy; baaki Question na jawab Card par nathi hota. Kya khana ma kayo jawab - darek Player mate random.
5. Game shuru thay tyare ane **darek Phase pehla** "Special Card Round" aave: darek Player 4 face-down card (🎁) ma thi **ek** pasand kare (`SP_SEC` = 10 sec), Host projector par badha Surprise Reveal kare, pachhi Go. Pachhi **Phase Intro** (`INTRO_SEC` = 7.5 sec) chale ane pehlo Question aapo-aap aave.
6. **3x3 Card Draw:** projector par 9 card nu 3x3 grid. Host **DRAW** dabave to te Phase na baaki Question ma thi random ek Question nikde, card ulte ane grid na khana ma betho; Phase ni Image (`phase1.jpg` ... `phase4.jpg`, Host upload kari shake athva default file) dhire dhire khulti jay. Pachhi ~1.6 sec (`REVEAL_MS`) no moto number popup, pachhi Question (photo / audio sathe) projector ane Player phone par aave ane **Timer** chalu thay.
7. Player Card par jawab wala khana par tap kare (ek Question mate ek j khanu; khanu pachhi badli shakatu nathi - sivay 🔄 Change card). Timer puro thay tyare Question **Lock**.
8. Timer default **30 sec**; Host 10-60 sec ma set kari shake (10, 15, 20, 30, 45, 60). Darek Phase no **9mo (chhello) Question "Fast Question"** che: Timer maximum **20 sec** (`FAST_SEC`). Host Timer **Pause / Resume / Skip** kari shake. **Undo Spin**: jyaare sudhi koi Player e Claim na kari hoy tyare sudhi chhello Question pacho khenchi shakay.
9. Phase na 9 Question puru thay pachhi Host "PHASE N શરૂ કરો" dabave (Surprise Round > Intro > Draw). 36 Question pachhi game puri thay; Host **Result Reveal** kare: Winners ek pachhi ek (Next Winner), pachhi Dashboard, Scratch Card Reveal ane Excel / Certificates.

Card na khana na rang: green = sacho, red = khoto, yellow = e jawab puchhayo hato pan Player e dabavyo nathi (chukai gayo).

## Mystery Image (4x4 puzzle)
- Image 4x4 = **16 piece** (`PUZ_PH` = 4 Phase x 4 piece). Darek Phase ma Card na 6 (athva 7) jawab ma thi **koi pan 4 sacha** to te Phase na **4 piece** male.
- Piece Phase puro thay tyare j dekhay; Image game darmiyan blur rahe ane chhelle khulle. Image Host upload kare (`puzzle`), nahi to default `puzzle.jpg`.
- **Image Winner** = je Player pehla badha 16 piece purta kare (chhella piece nu tap time; barabar hoy to je pehla Join thayo).

## Scoring (Final / Net Score)
`Net Score = sacha - khota (Shield ni bachat pachhi) + Fast bonus + Bonus Streak + Speed points + Surprise + Vault + Comeback Booster`

| Item | Points | Code |
|---|---|---|
| Sacho jawab | +1 | basic |
| Khoto jawab | -1 | basic |
| Fast bonus | +1 | `FAST_BONUS`: darek Question (Fast Question sivay) no **sauthi pehlo sacho** jawab (server clock, chhella tap no samay) |
| Bonus Streak | +10 (fakt safal thay to; saja nathi) | `STREAK_LEN` = 3, `STREAK_BONUS` = 10 |
| Speed points | +3 / +2 / +1 | `SPEED_PTS` = `[3,2,1]`: Fast Question (Phase no 9mo) na pehla 3 sacha Players |
| Surprise | juo niche | `SURP_TYPES` |
| Vault | 0 / 2 / 5 / 10 / 20 | `VAULT_PTS` (keys ni sankhya pramane) |
| Comeback Booster | sacho +1 vadhu, khoto 0 | Host button |

### Surprise (darek Phase mate, personal)
Phase pehla pasand karelu 🎁 card je Surprise aape te **te Phase na badha 9 Question** par lagu padse. Phase mate sacha = `cor`, khota = `red`:
- **x2** = +`cor` vadhu (darek sacho jawab 2 points)
- **x3** = +2 x `cor` vadhu (darek sacho jawab 3 points)
- **m2** = -`red` vadhu (darek khoto jawab -2)
- **pen** = -3 x `red` vadhu (darek khoto jawab -4)
- **safe** (No Minus: khota jawab nu -1 nahi) ane **fast** (Phase na je Question ma tame sauthi pehla sacha, tena +3) - e be type scoring ane player screen ma coded che, **pan `pickSurp()` fakt `x2, x3, m2, pen` j nikaale che**, etle hal e be aavta nathi.

### Keys ane Final Vault
Je Phase ma **`KEY_NEED` = 4** (athva vadhu) sacha jawab hoy tene **1 🗝 Key** male. Chaar Phase ni Keys ni sankhya pramane Vault points: 0 Key = 0, 1 = +2, 2 = +5, 3 = +10, 4 = +20.

### Fast Question, Bet
- Speed points upar mujab chalu che. **Bet** (`BET_WIN` = 10, `BET_LOSE` = -5) na constants ane scoring code che, pan server ma "Fast-Round Bet removed" (koi `player:bet` handler nathi), etle **Bet hal chalu nathi**.

### Comeback Booster (Host button)
Host ek Question mate chalu kari shake (5-50%, default 25%). Sauthi ochha Score vala Online Players (jemne ochha ma ochha 3 jawab aapya hoy) ne e Question ma **sacho jawab double (+1 vadhu, kul +2)** ane **khota jawab ni saja nahi (-1 ne badle 0)**. Biji var dabavo to Off.

## Power Cards / Life Lines (darek Card game ma ek j var)
`CARD_KEYS` = shield, fifty, change, streak, copy. Fakt Question chaalu (Timer chaalu, Pause nahi) hoy tyare. **Ek Question ma ek j Power Card**, ane **Bonus Streak chaalu hoy tyare biju Card nahi** (Streak na 3 Question puru thay tyare sudhi). Phase 1 thi chalu (`PWR_MIN_PHASE` = 1).

| Card | Su kare |
|---|---|
| 🛡 Shield | Te Question ma khoto jawab hoy to **-1 nahi** (0). |
| 50-50 (`fifty`) | Card na **2 khana** highlight kare: ek ma sacho jawab, biju random khali khanu. |
| 🔄 Change | Pehla ek khanu dabavo, pachhi Change vapro: te Question mate **ek var** biju khanu pasand kari shako. |
| 🏆 Bonus Streak (`streak`) | Je Question par chalu karyu tyathi **tamara Card par jawab hoy tevaa 3 Question**; teen e teen sacha => **+10**. Koi khoto athva khali => 0 (saja nathi). 3 puri thata pehla game puro thay to kai nathi. |
| 👥 Copy | Question no jawab **api didha pehla** vapro. Je Players e jawab api didho te ma thi **sauthi vadhu pasand karela 2 jawab (% sathe)** dekhay. Ochha ma ochha **`COPY_MIN` = 5** biji Players e jawab apyo hovo joie, nahi to Card vaprayu gantu nathi ane pachhi try karo. |

**Mukhya niyam:** Shield, 50-50 ane Change mate jo e Question no jawab **Player na Card par nathi**, to message aave "Card વપરાયું નથી" ane Card bachi rahe. Copy mate Card par jawab hovani sharat nathi (te Question na jawab par aadharit nathi). Bonus Streak jo Card par nathi evaa Question mate vaparo to te Question window ma ganato nathi (skip), pachhi na 3 Card-wala Question ganay.

## Chaos Card ane Kavach
- Darek Player ne **1 Chaos Card** per game. **Kul Question #15 thi** (`CH_AUTO_Q`) aapo-aap chalu; Host projector thi **On / Off** kari shake.
- Chaos **fakt ek Player par** (nam thi, picker ma random `CH_LIST` = 12 naam; search pan) - **bija Zone na**, Online, ane ek Question ma ek j var, game ma ek Player par maximum **`CH_MAX_HITS` = 2** var. Pura Zone par Chaos nathi (server `kind==='zone'` reject kare che). Potana Zone na Player par nahi.
- Asar: Victim na Card na **fakt khali (na dabavela) khana** shuffle thay; je khana ma jawab dabavelo hoy te jagya e j rahe.
- **🛡 Kavach (silent Shield):** je Player e **3 sacha jawab satat** (fakt jena jawab potana Card par hoy tevaa Question ginay) apya hoy tene chhupa Kavach male (jetli 3 ni run puri, etla - vaparya vagar na). Teni ne khabar na pade. Kavach hoy to Chaos **pacho phare**: **hamla-kar na** khali khana shuffle thay, ane e hit ganato nathi. Hamla-kar ne "Kavach" message dekhay.

## Zone
- Host Room banavti vakhte (athva Lobby ma) **Zone ni list** nakki kare. Default: શક્તિનાથ, ભોલાવ, મંગલદીપ, ઝાડેશ્વર, અંકલેશ્વર (max 24 Zone, ek naam 40 akshar).
- Player Join karti vakhte Zone dropdown (Host ni list, `/api/zones/<code>`) ma thi pasand kare. Dropdown ma **"➕ અન્ય Zone (જાતે લખો)"** option pan che, ane server Zone ne Host ni list sathe check karto nathi - etle Player potano navo Zone pan lakhi shake. Join mate Zone pasand karvo farajiyat che (player.html).
- Player screen par **Zone vs Zone** live bar dekhay (Question daramiyan darek Zone na ketla Players e jawab apyo).
- **Zone Winner** = jena Players no **sarerash (average) Net Score** sauthi vadhu. Barabar hoy to kul Score vadhu valo. Jo best sarerash **0 ke ochho** hoy to Zone Winner **koi nahi**. (Zone Winner ma Claim-time no niyam nathi.)

## Winners
Reveal no kram: **1 Line, 2 Line, 3 Line, 4 Line, 5 Line, Full House, 3rd Score, 2nd Score, Overall Champion, Zone Winner, Image Winner.**
- **Line** = 5x5 ma 12 line (5 row, 5 column, 2 diagonal), jema badha khana **green (sacha)** hova joie. Player **Claim** button dabave; Claim ni sachai Claim dabavta j nakki thay.
- "N Line" Claim karo to 1..N-1 Line pan sathe nondhay (darek potani sachai par).
- **Claim time rule:** darek Line / Full House category ma **sauthi pehlo sacho (valid) Claim** jite. Ek var valid thay pachhi te badalto nathi. Khoto Claim pachhi fari karo to navo time ganay. Winner no samay game start thi ganay; bilkul sarkho samay hoy to Tie dekhay.
- **Full House** = Card na badha 25 khana green.
- **3rd / 2nd / Overall Champion** = Net Score na kram. Tie: vadhu sacha, pachhi ochha khota, pachhi je pehla Join thayo.
- **Zone Winner** ane **Image Winner** upar mujab.

## Host / Projector controls
- **Host Dashboard** + **Projector** overlay (alag screen par).
- Controls: Join Timer, Start, Surprise Reveal / Go, DRAW, Pause / Resume, Skip Timer, Question Time (10-60), Undo Spin, PHASE N શરૂ કરો, Game પૂરી, Result Reveal, Next Winner, Dashboard, Scratch Card Reveal.
- Host Tools: Test Players (Bots) - Lobby ma nakli Players add karine pre-test, "Bots play" sathe full dry-run; Kick / Rename Player; Online Players ni sankhya; Comeback Booster; Chaos On / Off; Blur-to-Clear photo Questions On/Off; Phase naam, Phase / Mystery Image upload (ane Phase caption); Game Title / Subtitle; Colour Theme; Zone list edit; Scratch Card note.
- **Backup:** Host nu browser room nu backup rakhe che. Server sleep / restart thay to Host game **Restore** kari shake.
- **Hall of Fame:** Host ne browser ma (localStorage) saved Winners ni yadi; CSV download.

### Certificates ane Excel report
- Result Reveal pachhi darek Winner nu **Certificate**: Host PNG athva badhanu ek **PDF**; Player potana phone par pan potanu Certificate joi / download kari shake.
- Host Certificate edit kare: Title, Subtitle, Message, Event, Org, Signer, Colour, **Logo** ane **Signature** (image upload).
- **Event Report (PDF, `event-report-<RoomCode>.pdf`)** ane **Excel Report (`quiz-report-<RoomCode>.xlsx`)** (Zone-wise Join / Score, Winners, Top 10 Players vagere) Host Dashboard thi download.

## Question format
Questions Host Create Room vakhte textbox ma lakho (khali hoy to built-in 36 default Question). Excel / CSV / TXT thi Import pan thay (Column A = Question, B = Answer, C = Image, D = Audio; "Sample Excel Template" download). Questions **kram ma** Phase 1 (1-9), Phase 2 (10-18), Phase 3 (19-27), Phase 4 (28-36) ma vahenchay.

```
Gujarat ni rajdhani kai?::ગાંધીનગર
Gujarat no sauthi lambo dariyakinaro kyo? - ગુજરાત
Aa kayu mandir che? [img:q1.jpg]::સોમનાથ
Geet olkho [audio:sample.mp3]::Jawab
```
- Format: `Question::Answer`, athva `Question - Answer`. (Ek j `:` hoy to te pan chale.) Ek line = ek Question.
- Darek jawab Card par aave che etle jawab **alag (unique)** rakho.
- Photo: `[img:file.jpg]` (file `public/qimg/` ma) athva `[img:https://...]`. Audio: `[audio:file.mp3]` (file `public/qaudio/` ma) athva `[audio:https://...mp3]`. Photo Question ma Blur-to-Clear Host On/Off kari shake. Namuna file: `questions-with-images-sample.txt`, `questions-audio-sample.txt`.

## Scratch Card (Result pachhi)
Host "Scratch Card Reveal" kare tyare darek Player ne potanu **Scratch Card** (ungali thi ghasvu) male: Level ni image + Head + preranadayi lines + 1 tip + Host ni note. Level **Net Score** par thi nakki thay.

| Level | Image | Tier | Net Score |
|---|---|---|---|
| L1 | `scratch/level1.png` | 👑 જ્ઞાન સમ્રાટ | 52+ |
| L2 | `scratch/level2.png` | 🌟 જ્ઞાન ચેમ્પિયન | 37-51 |
| L3 | `scratch/level3.png` | ⭐ તેજસ્વી તારલો | 26-36 |
| L4 | `scratch/level4.png` | 🚀 ઉગતો સિતારો | 14-25 |
| L5 | `scratch/level5.png` | 🌱 નવું અંકુર | 1-13 |
| L6 | `scratch/level6.png` | 🔥 સંઘર્ષ યોદ્ધા | 0 |
| L7 | `scratch/level7.png` | 💪 હિંમતવાન | below 0 |

Level nu aadhar: game no nominal maximum ~75 (25 sacha + Vault 20 + Bonus Streak 10 + Surprise/Speed average ~20; Bet code ma hoy pan chalu nathi). Level 1 ~70%, Level 2 ~50%, Level 3 ~35%, Level 4 ~18%. Speed ane Fast bonus luck par aadharit che.

Image `public/scratch/` ma (flat upload hoy to project root ma pan chale); badalva mate same naam thi file replace karo.

### `messages.json`
- `levels` = barobar **7** items (upar thi niche, moti `min` thi nani). Darek ma: `min` (ochha ma ochho Net Score; chhella level ma `null`), `emoji`, `tier` (naam), `head` (heading), `texts` (preranadayi lines) ane `spiritual` (adhyatmik lines). Player na naam + Room code thi ek `texts` ane ek `spiritual` line fix thay. First level jena `min` <= Score te lagu; koi na hoy to chhello level.
- `tips`: `manyWrong`, `fewWrong`, `missed`, `invalid`, `noClaim` ane `default` (list). **`{n}`** = sankhya (khota / chukaya jawab) ma badlay. Eman thi ek tip Player ne dekhay.
- `messages.json` ane `player.html` ni andar no built-in **fallback (`SC_DEF`) ma same values** che (7 levels, same `min` / `tier`). `messages.json` fetch na thay athva structure khoto hoy to Player fallback vapre. Ek badalo to biju pan same rakho.

## Run / Deploy
```
npm install
npm start          # http://localhost:3000
```
- **Render (free):** GitHub repo -> New Web Service -> Build `npm install` -> Start `npm start`. Public URL badha players ne aapo.
- **Ek j event mate:** `ngrok http 3000` (laptop chalu rakhvu padse).
- Darek game ni **alag repo / alag Render service** rakho (ek ma bijani files upload na karo).
- **Host login:** `admin` / `gyan2026`. Badalva mate `server.js` na top par `HOST_ID` / `HOST_PW`, athva environment variables `HOST_ID` / `HOST_PW`.
- **Limitation:** data server ni RAM ma rahe che. Restart/redeploy thay to rooms clear. 500-700 players mate Render free plan nu load-test nathi thayu; moti event pehla 5-10 (pachhi 100-200) players sathe rehearsal karo, ane paid plan vichari juo.
- Players: login nathi. Name + Avatar + Zone + Room Code (QR/link) nakhi Join. Same Name + same Zone ek room ma ek j var; duplicate name "Name (2)" bane.

## Files
- `server.js` - backend (Express + Socket.IO), badhi game logic
- `host.html` - Host dashboard + Projector (overlay)
- `player.html` - Player screen
- `config.json` / `messages.json` / `layout.json` - settings, Scratch Card messages, layout
- `package.json` - dependencies (express, socket.io)
