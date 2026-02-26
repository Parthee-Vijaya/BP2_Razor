# Plan: Omskrivning af BP2 til Blazor og .NET (Razor)

## Formål

At omskrive hele **Barnepige Timeregistrering** (BP2) fra nuværende stack (React + Vite + Express + SQLite/Node) til en .NET-løsning med **Blazor** og **Razor**, så funktionaliteten og forretningsreglerne bevares, med én fælles codebase og deployment.

---

## 1. Nuværende løsning (kort)

| Område | Teknologi |
|--------|-----------|
| Frontend | React 19, Vite, Tailwind CSS |
| Backend | Node.js, Express |
| Database | SQLite (better-sqlite3) |
| API | REST (JSON), proxy fra Vite til Express |

**Funktioner:** Rollebaseret UI (Admin, Godkender, Barnepige), timeregistrering med tillægsberegning, bevillingslogik (uge/måned/kvartal/halvår/år/specifikke ugedage/ramme/ekstrabevilling), godkendelse/afvisning, månedsinterval, eksport CSV, dansk UI.

---

## 2. Målløsning: Blazor + .NET

### 2.1 Anbefalet arkitektur

- **Ét Blazor Web App-projekt** (.NET 8+) med **Interactive Server** som primær rendering (enklere deployment, samme “alt på serveren” som nu med Express).
- **Valgfrit:** Senere tilføje **Interactive WebAssembly** for udvalgte sider hvis der er behov for mere client-side uden round-trips.
- **Database:** SQLite med **Entity Framework Core** (Code-First eller import af eksisterende schema).
- **API:** Enten kun Blazor Server (ingen separat REST-api) eller et **minimal API / MVC controllers** lag, så samme app kan betjene Blazor og evt. fremtidig mobil/andre klienter.

Anbefaling: Start med **Blazor Server** og EF Core + SQLite; alle forretningsregler (tillæg, bevilling, månedsinterval) ligger i .NET services og genbruges fra Razor-sider.

### 2.2 Teknisk stack (mål)

| Område | Teknologi |
|--------|-----------|
| UI | Blazor (Razor components), .NET 8+ |
| Routing | ASP.NET Core routing, role-based visning |
| Data lag | Entity Framework Core (SQLite) |
| Forretningslogik | C# services (tillæg, bevilling, månedsinterval) |
| Styling | CSS (evt. Tailwind via .NET integration eller custom CSS med Kalundborg-tema) |
| Eksport | C# (CSV-generering i backend) |

---

## 3. Faseopdeling af omskrivningen

### Fase 1: Grundlag og data

1. **Oprette .NET løsning**
   - Nyt repository `BP2_razor`.
   - Blazor Web App (Interactive Server), .NET 8.
   - Projektstruktur: `BP2.Razor` (web), evt. `BP2.Razor.Core` (domæne/services) og `BP2.Razor.Infrastructure` (EF, SQLite) – eller alt i ét projekt til at starte med.

2. **Database og modeller**
   - Importere/omskrive schema fra `backend/src/db/schema.sql` til **EF Core**:
     - `Caregiver`, `Child`, `ChildCaregiver`, `TimeEntry`, `Settings`, `MonthIntervalHistory`, `ExtraGrant`.
   - Bruge SQLite (samme filformat muligt for migrering af data fra BP2).
   - Evt. **migration** fra eksisterende `database.sqlite` (script eller one-off import).

3. **Repositories / DbContext**
   - `AppDbContext` med DbSets for alle tabeller.
   - Read/Write gennem EF; ingen direkte SQL i UI-lag.

### Fase 2: Forretningslogik (C#)

4. **Tillægsberegning**
   - Portér `allowanceCalculator.js` → C# service (fx `AllowanceCalculatorService`):
     - Tidsintervaller (hverdage, lørdage, søn/helligdage), rundning til kvarter, danske helligdage (inkl. 21-01-2026), eksponer `CalculateAllowances(date, startTime, endTime)`.

5. **Bevillingslogik**
   - Portér `grantCalculator.js` → C# service (fx `GrantCalculatorService`):
     - `GetGrantPeriod`, `GetUsedHours`, `CheckGrant`, rammebevilling, specifikke ugedage, ekstrabevilling.
     - Bruge `MonthIntervalHistory` (eller tilsvarende) til månedsperioder (fx 16.–15.).

6. **Indstillinger og historik**
   - Månedsinterval: læs/skriv gennem EF; “gælder fra d.d.” ved nye poster i `MonthIntervalHistory`.
   - Evt. `Settings`-service til generelle nøgler.

### Fase 3: UI – layout og roller

7. **Layout og navigation**
   - Hovedlayout med Kalundborg-branding (logo, farver #B54A32), rolle-switcher og navigation.
   - Rollebaseret menu:
     - **Admin:** Oversigt, Godkendelse, Børn, Barnepiger.
     - **Godkender:** Godkendelse, Børn (read-only), Barnepiger (read-only).
     - **Barnepige:** Mine børn, Registrer timer, Mine registreringer.
   - Ved skift til Barnepige: naviger til “Registrer timer” (som i nuværende krav).

8. **Rolle- og routing-logik**
   - Brugerrolle holdes i state (session/cookie eller in-memory til demo); routing guards så kun tilladte sider vises.
   - Startside pr. rolle: Admin → oversigt, Godkender → godkendelse, Barnepige → registrer timer.

### Fase 4: Sider og funktioner

9. **Admin/Godkender – Godkendelse af timer**
   - Svarer til `ApprovalPage.jsx`:
     - Faner: Afventer, Godkendte, Afviste.
     - Filtre: barn, barnepige, periode (fra/til) for godkendte; søgning; sortering (barnepige/barn/dato).
     - Opsummering: antal stk, **normaltimer** som samlet tal; fordeling kun **tillæg** (Aften, Nat, Lørdag, Søn/Hellig) – uden “Normal” i fordelingen.
     - Nulstil filtre-knap.
     - Batch-godkendelse, godkend/afvis enkeltvis, angiv afvisningsårsag.
     - Klikbare navne (barnepige/barn) der sætter filter.
     - Månedsinterval (admin): fra/til-dag, gem med “gælder fra d.d.”.
     - Registreret i løn: mulighed for at sætte dato (manuelt); modal med datovælger.

10. **Admin – Børn**
    - Liste med søgning; opret/rediger/slet barn.
    - Formular: fornavn, efternavn, fødselsdato, bevillingstype, timer, specifikke ugedage, rammebevilling, tilknyttede barnepiger.
    - **Ekstrabevilling:** CRUD pr. barn (timer, fra-dato, til-dato, kommentar); visning i eget panel/modal.

11. **Admin – Barnepiger**
    - Liste med søgning; opret/rediger/slet barnepige, MA-nummer, tilknytning til børn.

12. **Barnepige – Mine børn**
    - Oversigt over tilknyttede børn og bevillingsstatus (read-only).
    - Links til “Registrer timer” pr. barn.

13. **Barnepige – Registrer timer**
    - Formular: barn, dato, start/sluttid, kommentar.
    - Live-beregning af tillæg (gennem `AllowanceCalculatorService`) og bevillingsstatus (gennem `GrantCalculatorService`).
    - Visning af normaltimer og tillæg (som i nuværende design); advarsel ved overskridelse med fast tekst.
    - Kun tillad registrering for børn barnepigen er tilknyttet; hvis ingen børn: vis besked, ingen formular.

14. **Barnepige – Mine registreringer**
    - Liste over egne timeregistreringer med status (afventer/godkendt/afvist).

15. **Eksport**
    - CSV-eksport af timeregistreringer og evt. børn (som i nuværende export-routes); trigger fra godkendelses-siden eller admin.

### Fase 5: Detaljer og test

16. **PSP-element**
    - Ikke vises i UI (som i BP2); evt. felt i databasen beholdes til legacy.

17. **Tekst og formatering**
    - Alle tekster på dansk.
    - Kapitalisering: kun første ord med stort i titler (fx “Mine børn”, “Registrer timer”).
    - Datoformat dd-MM-yyyy, klokkeslæt HH:mm hvor relevant.

18. **Test og accept**
    - Manuel test af alle roller og flows.
    - Evt. unit tests for `AllowanceCalculatorService` og `GrantCalculatorService` (eksisterende regler som reference).
    - Søgning efter regressionsfejl i forhold til BP2-krav (tillæg, bevilling, måned, ekstrabevilling, afvisning m.m.).

---

## 4. Fil-/projektstruktur (forslag)

```
BP2_razor/
├── src/
│   └── BP2.Razor/
│       ├── Components/
│       │   ├── Layout/
│       │   ├── Pages/
│       │   │   ├── Admin/
│       │   │   ├── Godkender/
│       │   │   └── Caregiver/
│       │   └── Shared/
│       ├── Data/
│       │   ├── AppDbContext.cs
│       │   └── Entities/
│       ├── Services/
│       │   ├── AllowanceCalculatorService.cs
│       │   ├── GrantCalculatorService.cs
│       │   ├── MonthIntervalService.cs
│       │   └── ExportService.cs
│       ├── wwwroot/
│       │   └── css/
│       ├── App.razor
│       ├── Program.cs
│       └── BP2.Razor.csproj
├── docs/
│   └── MIGRATION-PLAN.md
├── README.md
└── BP2.Razor.sln
```

Evt. opdeling i **Core** (domæne + interfaces) og **Infrastructure** (EF, SQLite) kan tilføjes, når løsningen vokser.

---

## 5. Risici og beslutninger

| Punkt | Beslutning / risici |
|-------|----------------------|
| SQLite vs. SQL Server | Start med SQLite for paritet med BP2 og nem migrering; skift til SQL Server senere er muligt med EF. |
| Blazor Server vs. WASM | Start med Blazor Server for enkelhed og hurtigst mulig feature-paritet. |
| Tailwind i .NET | Enten brug Tailwind CSS med .NET tooling, eller ren CSS/SCSS med Kalundborg-variabler. |
| Auth | Som i BP2: demo uden rigtig login; rolle vælges i UI. Senere: ASP.NET Core Identity eller ekstern IdP. |

---

## 6. Succeskriterier for færdig omskrivning

- Alle tre roller (Admin, Godkender, Barnepige) kan bruge de beskrevne sider uden fejl.
- Tillægsberegning og bevillingslogik giver samme resultat som BP2 (inkl. månedsinterval, ekstrabevilling, helligdage).
- Godkendelse/afvisning, batch-godkendelse, “Registreret i løn” med valgfri dato fungerer.
- Nulstil filtre, periode-filter for godkender og “normaltimer kun som oversigt” er implementeret.
- Dansk UI og navngivning (inkl. “Mine børn”) overholdes.
- CSV-eksport svarer til nuværende funktion.
- README beskriver hvordan man kører og (evt.) migrerer data fra BP2.

---

## 7. Næste skridt

1. Oprette `BP2_razor`-repo og initial Blazor Web App (Interactive Server).
2. Tilføje EF Core + SQLite og oprette modeller/migration fra BP2-schema.
3. Implementere Fase 2 (services) og derefter Fase 3–4 (layout og sider) i rækkefølge ovenfor.
