# Prompturi ChatGPT, Claude și Gemini pentru asistenți medicali, în română

5 prompturi gata de copiat pentru asistenți medicali, scrise direct în română. Merg în ChatGPT, Claude, Gemini, Grok sau Copilot. Înlocuiește ce e între [paranteze drepte] cu situația ta.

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

## Documentele turei

### Șablon de raport pentru predarea turei

```text
Propune un șablon de raport pentru predarea turei într-o secție de [tipul secției, de ex. medicală, chirurgicală, pediatrie], pe care îl completez apoi eu, în afara AI-ului. Doar rubricile, fără date de pacient: pentru fiecare pacient (identificat doar prin codul intern al secției) situația pe scurt, intervențiile făcute în tură, ce rămâne de făcut și ce trebuie urmărit; apoi evenimentele din tură, materialele și aparatura, mesajele pentru tura următoare. Format: tabel sau listă pe care o pot tipări pe o pagină A4. La final, o listă de verificare de 5 puncte pe care o parcurg înainte să semnez predarea.
```

- **Când îl folosești:** Când vrei o structură fixă pentru predarea turei, ca nimic important să nu se piardă între ture.
- **Ce verifici:** Că rubricile se potrivesc cu ce cer regulamentul secției și asistentul-șef; dacă unitatea are deja un formular, îl folosești pe acela.
- **Ce nu pui în chat:** Nume de pacienți, diagnostice, tratamente, valori ale analizelor, numere de salon și pat: le completezi doar în formularul secției sau în sistemul unității.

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

---

[← Toate meseriile](../README.md) · Licență [CC BY 4.0](../LICENSE) · Sursa: [aplicabilai.ro](https://aplicabilai.ro/?utm_source=github&utm_medium=referral&utm_campaign=prompturi-asistenti-medicali), cursuri gratuite de AI pe meserii
