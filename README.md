# BP2.Razor

Omskrivning af **Barnepige Timeregistrering** (BP2) til Blazor og .NET (Razor).  
Funktionaliteten og forretningsreglerne matcher den eksisterende React/Express-løsning.

## Krav

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

## Opret løsning (første gang)

Hvis denne repo kun indeholder planen og ingen `.sln`/projekt endnu, kan du oprette en ny Blazor Web App (Interactive Server) sådan her:

```bash
# I mappen BP2_razor (roden af repo)
dotnet new blazor -n BP2.Razor -o src/BP2.Razor -f net8.0
dotnet new sln -n BP2.Razor -o .
dotnet sln add src/BP2.Razor/BP2.Razor.csproj
```

Herefter kan du bygge og køre:

```bash
dotnet build
dotnet run --project src/BP2.Razor
```

Og åbne fx `https://localhost:5001` (eller den port som vises i konsollen).

## Plan for omskrivning

Se **[docs/MIGRATION-PLAN.md](docs/MIGRATION-PLAN.md)** for den fulde plan: faser, data, forretningslogik, UI-sider og succes-kriterier.

## Reference

Den oprindelige løsning (React + Express + SQLite) ligger i søster-repoet **BP2**. Schema og regler derfra portes til .NET og Blazor som beskrevet i migrationsplanen.
