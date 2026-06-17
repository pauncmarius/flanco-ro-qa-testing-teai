# flanco-ro-qa-testing-teai

## Proiect TEAI – Testarea aplicației web Flanco.ro

Acest repository conține documentația și materialele realizate pentru proiectul TEAI privind testarea aplicației web **Flanco.ro**, o platformă de tip e-commerce destinată comercializării de produse electronice, electrocasnice, IT&C, gaming, auto, casă și grădină.

Proiectul urmărește analiza aplicației din perspectiva specificațiilor software, a cerințelor funcționale și nefuncționale, precum și definirea unui plan de testare software pentru principalele fluxuri ale platformei.

---

## Autor

- **Paun Marius**
- Proiect: **SIA-Echipa-24-FLANCO**
- Aplicație analizată: **Flanco.ro**
- Disciplina: **TEAI**

---

## Obiectivul proiectului

Scopul proiectului este verificarea conformității aplicației Flanco.ro cu cerințele definite și identificarea problemelor care pot afecta funcționarea corectă, securitatea, performanța sau experiența utilizatorului.

Testarea urmărește validarea fluxurilor principale ale aplicației, precum:

- crearea și autentificarea contului de client;
- navigarea prin catalogul de produse;
- vizualizarea detaliilor produselor;
- adăugarea produselor în coș;
- rezervarea produselor în magazin;
- alegerea metodelor de livrare și plată;
- accesarea paginilor de suport, retur, garanții și service;
- validarea formularelor;
- verificarea accesului securizat la zona „Contul meu”.

---

## Funcționalități analizate

Aplicația Flanco.ro a fost analizată pe baza următoarelor module principale:

### 1. Administrarea contului client

- creare cont client;
- autentificare în cont;
- recuperare parolă;
- acces la secțiunea „Contul meu”;
- abonare la newsletter.

### 2. Gestiunea catalogului și explorarea produselor

- navigare pe categorii și subcategorii;
- vizualizare produse;
- afișare prețuri, reduceri și ratinguri;
- consultare catalog digital;
- verificare disponibilitate produse.

### 3. Gestiunea coșului, rezervării și plății

- adăugare produse în coș;
- vizualizare coș de cumpărături;
- rezervare online și ridicare din magazin;
- selectare județ, oraș și magazin;
- alegere metodă de plată.

### 4. Livrare, retur, garanții și post-vânzare

- livrare la domiciliu;
- livrare la locker;
- retur extins;
- garanție extinsă;
- service și suport post-vânzare.

### 5. Informare, asistență și servicii comerciale

- pagină de contact;
- secțiune FAQ;
- termeni și condiții;
- informații despre plată;
- campanii financiare;
- newsletter.

---

## Tipuri de testare incluse

În cadrul proiectului au fost abordate următoarele tipuri de testare:

- testarea interfeței;
- testarea pozitivă;
- testarea negativă;
- testarea valorilor limită;
- testarea securității;
- testarea fluxurilor principale;
- testarea cerințelor de business;
- testarea White Box;
- testarea multibrowser;
- testarea de stres;
- testarea documentației;
- testarea calității documentelor comerciale.

---

## Componenta White Box

Pentru testarea White Box a fost realizată o simulare în Python a unui modul de coș de cumpărături.

Funcționalitățile simulate includ:

- adăugarea produselor în coș;
- calcularea TVA-ului;
- calcularea totalului general;
- eliminarea parțială sau integrală a produselor;
- aplicarea unui voucher;
- calcularea costului de transport;
- verificarea autentificării înainte de finalizarea comenzii;
- alegerea metodei de livrare și plată.

---

## Mediu de testare

Testarea este realizată pentru următorul mediu:

- Sistem de operare: Windows 10 / Windows 11;
- Browsere: Google Chrome, Mozilla Firefox, Microsoft Edge, Safari;
- Instrumente: DevTools, Python, Visual Studio Code, Playwright/TestCafe, JMeter, Word/Excel;
- Aplicație testată: https://www.flanco.ro/

---

## Structura recomandată a repository-ului

```text
flanco-ro-qa-testing-teai/
│
├── README.md
├── documentatie/
│   └── PaunMarius-TEAI.pdf
│
├── test-plan/
│   └── plan-testare-flanco.md
│
├── test-cases/
│   └── cazuri-testare-flanco.xlsx
│
├── white-box/
│   └── cos_cumparaturi.py
│
├── reports/
│   └── raport-testare-flanco.md
│
└── screenshots/
    └── dovezi-testare/
```

---

## Cerințe nefuncționale urmărite

Proiectul include cerințe privind:

- performanța aplicației;
- securitatea datelor personale;
- utilizarea conexiunilor HTTPS;
- compatibilitatea cu browsere moderne;
- portabilitatea pe desktop și mobil;
- mentenanța aplicației;
- integritatea și validarea datelor.

---

## Rezultate urmărite

Prin acest proiect se urmărește:

- validarea fluxurilor principale ale aplicației;
- identificarea defectelor funcționale și nefuncționale;
- verificarea accesului corect în funcție de rolul utilizatorului;
- verificarea securității și validării datelor;
- documentarea testelor și a rezultatelor;
- realizarea trasabilității între cerințe și cazurile de testare.

---

## Observații

Testarea este realizată pe funcționalitățile vizibile public ale aplicației Flanco.ro.

Nu sunt testate:

- infrastructura internă reală a aplicației;
- codul sursă oficial Flanco.ro;
- funcțiile interne de administrare;
- tranzacții sau plăți reale;
- integrări externe reale cu servicii bancare sau de livrare.

---

## Status proiect

Proiect realizat în scop academic pentru disciplina **TEAI**.
