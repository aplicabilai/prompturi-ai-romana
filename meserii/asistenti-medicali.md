# Prompturi ChatGPT, Claude și Gemini pentru asistenți medicali, în română

10 prompturi gata de copiat pentru asistenți medicali, scrise direct în română. Merg în ChatGPT, Claude, Gemini, Grok sau Copilot. Înlocuiește ce e între [paranteze drepte] cu situația ta.

> Versiunea cu buton de copiere, actualizată zilnic: [aplicabilai.ro/prompturi/asistenti-medicali/](https://aplicabilai.ro/prompturi/asistenti-medicali/?utm_source=github&utm_medium=referral&utm_campaign=prompturi-asistenti-medicali)

## Cuprins

- [Comunicare cu pacienții](#comunicare-cu-pacienții)
- [Documentele turei](#documentele-turei)
- [Educație pentru sănătate](#educație-pentru-sănătate)
- [Examene și formare](#examene-și-formare)

## Comunicare cu pacienții

### Recomandări pentru îngrijirea acasă după externare, pe înțelesul pacientului

```text
Ești asistent medical și pregătești o foaie pentru un pacient care pleacă acasă. Mai jos îți dau recomandările de externare scrise de medic și pașii din protocolul secției, fără date despre pacient. Rescrie-le pe înțelesul unui pacient și al familiei lui, fără să adaugi, să scoți sau să schimbi nimic din conținut: [lipește recomandările și pașii, fără nume, diagnostic sau date de identificare]. Format: un titlu scurt, apoi secțiunile „Ce faci în fiecare zi”, „La ce fii atent” și „Când suni sau revii la spital”, fiecare cu 3–6 puncte de câte o frază. Fără termeni medicali neexplicați, maximum o pagină. Unde textul meu nu e clar, nu ghici: scrie [DE COMPLETAT DE ASISTENT].
```

- **Când îl folosești:** Când transformi recomandarea de externare într-o foaie cu pași simpli pentru pacient și aparținători.
- **Ce verifici:** Fiecare punct față de recomandarea medicului și protocolul secției: tratamentul, dozele, orarul și semnele de alarmă rămân exact cum le-a scris medicul; dacă AI-ul a adăugat ceva, ștergi.
- **Ce nu pui în chat:** Numele, CNP-ul, adresa, diagnosticul, numărul foii de observație, salonul sau orice altă dată după care pacientul poate fi recunoscut; doze și scheme de tratament nu cere de la AI.

### Răspuns calm pentru pacientul care refuză o procedură

```text
Sunt asistent medical. Un pacient refuză [procedura, de ex. o recoltare, o injecție, mobilizarea din pat] și spune că [motivul, în cuvintele lui, fără date despre el]. Scrie-mi 3 variante scurte (câte 3–4 fraze) de ce îi pot spune, pe ton calm și respectuos: îi recunosc temerea, îi explic simplu de ce s-a recomandat procedura, îi spun că are dreptul să refuze și că anunț medicul, care vorbește cu el. Fără presiune, fără amenințări, fără promisiuni despre rezultat și fără explicații medicale pe care nu le-a dat medicul. La final, 3 puncte despre ce notez după discuție, conform procedurii unității.
```

- **Când îl folosești:** Când un pacient refuză o îngrijire și vrei să găsești cuvintele potrivite înainte să intri în salon.
- **Ce verifici:** Că ce spui nu depășește ce a explicat medicul și că urmezi procedura unității pentru refuzul unei îngrijiri (cine anunță medicul, ce se consemnează și unde).
- **Ce nu pui în chat:** Numele pacientului, diagnosticul, vârsta exactă, salonul sau detalii din discuție după care poate fi recunoscut.

### Instrucțiuni pe pași pentru pacientul care folosește acasă tensiometrul sau glucometrul

```text
Sunt asistent medical și pregătesc o foaie pentru un pacient care își va măsura singur acasă [tensiunea arterială / glicemia]. Mai jos îți dau indicațiile medicului și pașii din instrucțiunile aparatului sau din protocolul unității, fără date despre pacient: [lipește indicațiile și pașii]. Rescrie-le pe înțelesul pacientului și al familiei, fără să adaugi, să scoți sau să schimbi nimic din conținut. Format: un titlu scurt, apoi „Înainte de măsurare”, „Cum măsori, pas cu pas” (pași numerotați, câte o frază), „Cum notezi valorile” (cu un tabel gol de completat: data, ora, valoarea, observații) și „Când suni medicul”, doar cu ce scrie în indicațiile mele. Maximum o pagină, litere mari, fără termeni neexplicați. Unde textul meu nu e clar, nu ghici: scrie [DE COMPLETAT DE ASISTENT].
```

- **Când îl folosești:** Când îi explici unui pacient la externare sau în cabinet cum își măsoară singur valorile acasă și vrei să-i dai și pașii pe hârtie.
- **Ce verifici:** Fiecare pas față de instrucțiunile aparatului și indicația medicului: orarul măsurătorilor, valorile la care sună medicul și ce face cu medicamentele rămân exact cum le-a scris medicul; nicio valoare-țintă sau doză venită de la AI.
- **Ce nu pui în chat:** Numele pacientului, diagnosticul, valorile lui reale, tratamentul și orice dată după care poate fi recunoscut; valori-țintă, doze sau ajustări de tratament nu cere de la AI.

## Documentele turei

### Șablon de raport pentru predarea turei

```text
Propune un șablon de raport pentru predarea turei într-o secție de [tipul secției, de ex. medicală, chirurgicală, pediatrie], pe care îl completez apoi eu, în afara AI-ului. Doar rubricile, fără date de pacient: pentru fiecare pacient (identificat doar prin codul intern al secției) situația pe scurt, intervențiile făcute în tură, ce rămâne de făcut și ce trebuie urmărit; apoi evenimentele din tură, materialele și aparatura, mesajele pentru tura următoare. Format: tabel sau listă pe care o pot tipări pe o pagină A4. La final, o listă de verificare de 5 puncte pe care o parcurg înainte să semnez predarea.
```

- **Când îl folosești:** Când vrei o structură fixă pentru predarea turei, ca nimic important să nu se piardă între ture.
- **Ce verifici:** Că rubricile se potrivesc cu ce cer regulamentul secției și asistentul-șef; dacă unitatea are deja un formular, îl folosești pe acela.
- **Ce nu pui în chat:** Nume de pacienți, diagnostice, tratamente, valori ale analizelor, numere de salon și pat: le completezi doar în formularul secției sau în sistemul unității.

### Raport scris despre un incident în tură, fără date de pacient

```text
Sunt asistent medical și trebuie să consemnez pentru asistentul-șef un incident din tura mea: [tipul incidentului, de ex. căderea unui pacient din pat, o defecțiune a unui aparat, un pacient care a plecat de pe secție fără să anunțe]. Îți dau faptele pe scurt, fără nume, diagnostice sau numere de salon: [ce s-a întâmplat, în ordinea în care s-a întâmplat, la ce oră aproximativ, ce ai făcut imediat, pe cine ai anunțat]. Ordonează-le într-un raport clar, la persoana I, în stil neutru, doar cu faptele mele: ce s-a întâmplat, ce am constatat, ce măsuri am luat, pe cine am anunțat și când, ce rămâne de urmărit. Fără presupuneri despre cauze, fără vină pusă cuiva și fără concluzii medicale. Maximum o jumătate de pagină. La final, întreabă-mă ce lipsește din fapte, ca să completez eu.
```

- **Când îl folosești:** Când trebuie să pui pe hârtie un eveniment din tură și vrei ca faptele să fie în ordine, fără interpretări.
- **Ce verifici:** Că raportul conține doar ce s-a întâmplat cu adevărat, cu orele reale, și că îl treci în formularul sau registrul prevăzut de procedura unității pentru evenimente (nu în forma de la AI, dacă unitatea are formular).
- **Ce nu pui în chat:** Numele pacientului sau al colegilor, diagnosticul, salonul și patul, consecințele medicale exacte, orice detaliu după care pacientul poate fi recunoscut; le completezi doar în documentul oficial al unității.

### Email către asistentul-șef pentru aparatură defectă pe secție

```text
Scrie un email scurt de la un asistent medical către [asistentul-șef / serviciul tehnic / administrația spitalului] prin care semnalez că [aparatul, de ex. un monitor, un aspirator, un pat electric, frigiderul pentru medicamente] de pe secția [tipul secției] nu funcționează corect. Ce am observat: [simptomul defecțiunii, de când, ce am încercat]. Ce înseamnă pentru activitate: [de ex. folosim aparatul de pe altă secție, întârzieri la …]. Ton politicos, direct, fără reproșuri. Structură: subiect clar, ce s-a întâmplat, ce impact are, ce cer (verificare, reparație, înlocuire temporară), cine e persoana de contact pe tură. Maximum 120 de cuvinte. Fără cifre sau date pe care nu ți le-am dat.
```

- **Când îl folosești:** Când trebuie să anunți în scris o defecțiune a aparaturii, ca să rămână urmă și să se rezolve mai repede.
- **Ce verifici:** Denumirea și seria aparatului, data și ce ai observat, față de ce e notat în registrul secției; dacă unitatea are o procedură sau un formular de sesizare a defecțiunilor, trimiți pe acolo.
- **Ce nu pui în chat:** Date despre pacienții la care era folosit aparatul, nume de colegi puse în legătură cu defecțiunea, informații interne pe care unitatea nu le face publice.

### Raport lunar de activitate al asistentului medical

```text
Sunt asistent medical pe [secția / cabinetul / serviciul] și trebuie să predau raportul de activitate pe [luna / anul]. Îți dau doar ce am făcut, fără date despre pacienți: [activitățile principale, numărul de proceduri sau acțiuni din evidența mea, cursuri sau credite EMC, instruiri, acțiuni de educație pentru sănătate, probleme întâlnite]. Ordonează-le într-un raport clar, pe secțiuni: activitatea curentă, activități suplimentare, formare profesională, probleme și propuneri. Folosește doar cifrele pe care ți le-am dat, fără să adaugi altele. Ton profesional, fraze scurte, maximum o pagină. Dacă unitatea are un formular, îți dau rubricile lui și le urmezi exact: [rubricile, dacă există].
```

- **Când îl folosești:** Când trebuie să predai asistentului-șef raportul de activitate pe lună sau pe an și vrei să-l ai ordonat repede.
- **Ce verifici:** Fiecare cifră față de registrele și evidența ta; că propunerile sunt ale tale și că raportul urmează formularul cerut de unitate.
- **Ce nu pui în chat:** Nume de pacienți, diagnostice, cazuri concrete după care un pacient poate fi recunoscut, aprecieri despre colegi pe nume.

## Educație pentru sănătate

### Pliant de educație pentru sănătate pentru cabinetul școlar

```text
Sunt asistent medical în cabinetul unei școli. Fă-mi textul unui pliant despre [tema, de ex. spălatul corect pe mâini, păduchii, gustarea sănătoasă, somnul] pentru [elevii din clasele …/ părinți]. Pornește doar de la informațiile pe care ți le dau eu din materialul oficial: [lipește pasajele din ghidul sau campania pe care o folosești]. Format: titlu care atrage atenția, 5–7 puncte scurte, o casetă „Ce faci acasă” și o frază de încheiere. Limbaj potrivit vârstei, fraze scurte, maximum o pagină A5. Propune și 2 idei de desen sau pictogramă pentru fiecare secțiune.
```

- **Când îl folosești:** Când pregătești un material pentru avizierul cabinetului, o oră de educație pentru sănătate sau un mesaj pentru părinți.
- **Ce verifici:** Fiecare recomandare față de sursa oficială din care ai pornit (Ministerul Sănătății, INSP, campania în curs); fără sfaturi de tratament sau produse recomandate de AI.
- **Ce nu pui în chat:** Nume de elevi, clase sau situații ale unor copii anume (cazuri de păduchi, boli, absențe).

## Examene și formare

### Întrebări de verificare pentru examenul de grad principal sau concursul de post

```text
Mă pregătesc pentru [examenul de grad principal / concursul de post / testul de la cursul de EMC]. Mai jos îți dau un capitol din bibliografia oficială: [lipește textul capitolului]. Pornind DOAR din acest text, fă-mi 10 întrebări grilă cu câte 4 variante (un singur răspuns corect) și 3 întrebări cu răspuns scurt. Pune toate răspunsurile la final, separat, și lângă fiecare fraza din text pe care se bazează. Dacă o întrebare nu se poate formula doar din text, n-o pune.
```

- **Când îl folosești:** Când înveți din bibliografia de examen și vrei să te verifici pe capitolul pe care tocmai l-ai citit.
- **Ce verifici:** Fiecare răspuns corect față de fraza citată din bibliografie; dacă AI-ul a adăugat informații din afara textului, nu te baza pe ele.
- **Ce nu pui în chat:** Cazuri reale din secție, cu date de pacient; nici subiecte de examen care nu sunt publice.

### Listă de verificare pentru colegul nou venit pe secție în prima săptămână

```text
Sunt asistent medical pe o secție de [tipul secției] și primesc un coleg nou [asistent angajat / elev sau student în practică]. Fă-mi o listă de verificare pentru prima lui săptămână, pe zile, pe care o bifăm împreună: unde găsește materialele și aparatura, ce proceduri și protocoale ale secției citește (îți dau titlurile lor: [lista protocoalelor secției]), cum se face predarea turei, ce documente completează și unde, pe cine anunță în situații neprevăzute, regulile despre confidențialitate. Format: tabel cu ziua, ce află sau vede, cine îi arată, căsuța de bifat. La final, 5 întrebări scurte pe care i le pun la sfârșitul săptămânii, ca să văd ce a reținut. Nu inventa proceduri: unde nu ți-am dat protocolul, scrie [DUPĂ PROTOCOLUL SECȚIEI].
```

- **Când îl folosești:** Când primești pe secție un asistent nou sau un elev în practică și vrei să nu uiți nimic din ce trebuie să afle.
- **Ce verifici:** Că lista se potrivește cu programul de integrare stabilit de asistentul-șef și că fiecare procedură trimite la protocolul real al secției, nu la ce a presupus AI-ul.
- **Ce nu pui în chat:** Numele colegului nou, date despre pacienți, codurile de acces sau parolele sistemului informatic, documente interne ale unității.

---

[← Toate meseriile](../README.md) · Licență [CC BY 4.0](../LICENSE) · Sursa: [aplicabilai.ro](https://aplicabilai.ro/?utm_source=github&utm_medium=referral&utm_campaign=prompturi-asistenti-medicali), cursuri gratuite de AI pe meserii
