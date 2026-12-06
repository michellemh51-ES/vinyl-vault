# CLAUDE.md

## Project
**Vinyl Vault** – A web application for vinyl record collectors to catalog and search their personal record collection (artists, albums, release years, pressings, condition, and full tracklists). Built so anyone can manage their collection directly in the browser, export/import backups as JSON, and optionally fetch album metadata from external music APIs.

## Tech Stack
- **Framework:** .NET 9 / C# – Blazor WebAssembly (Standalone SPA)
- **UI & Styling:** HTML5, CSS3, Bootstrap (or Razor component-scoped CSS)
- **Storage:** Browser `LocalStorage` (via `Blazored.LocalStorage` or JS interop) + JSON import/export
- **External Integration (Phase 2):** MusicBrainz public REST API for automatic tracklist lookup
- **Testing:** xUnit / bUnit for core business logic and components
- **Deployment:** GitHub Pages (static hosting)

## Code Conventions
- Follow standard C# naming conventions: `PascalCase` for classes, methods, properties, and public fields; `camelCase` for local variables and parameters; `_camelCase` for private fields.
- Use `nullable` reference types (`<Nullable>enable</Nullable>`) across the entire project.
- Keep Razor components (`.razor`) clean: place complex C# logic in code-behind files (`.razor.cs`) or dedicated service classes.
- Write clear, concise XML summary comments on public interfaces and core domain models.

## Architecture
- **Strict Separation of Concerns (Integration-inspired):**
  - `Models/` – Pure domain models and DTOs (`Album`, `Track`, `Artist`, `CollectionBackup`). No UI or storage logic here.
  - `Services/` – All business logic (filtering, sorting, duplicate detection, validation) lives here behind interfaces (`IVinylService`, `IStorageService`).
  - `Integrations/` – All external I/O (browser storage access, JSON file serialization, and external MusicBrainz HTTP calls) is isolated here. UI components must never call `HttpClient` or `LocalStorage` directly.
  - `Components/` & `Pages/` – UI presentation only.
- **Single Responsibility:** Keep methods small and focused on one task.
- **No Global Mutable State:** Use dependency injection (`builder.Services.AddScoped<...>`) for state and services.
- **Explicit Error Handling:** External API calls and JSON imports must handle errors gracefully and show clear feedback to the user.

## Rules (What the agent must NOT do)
- **Do not** add a backend server or external database (the app must remain 100% client-side so it can be hosted for free on GitHub Pages).
- **Do not** add third-party NuGet packages or JavaScript libraries without asking first.
- **Do not** mix business logic or raw HTTP calls directly into `.razor` markup files.
- **Do not** break existing JSON import/export schema compatibility without maintaining backward compatibility.
- **Do not** commit directly to `main` once the initial setup is done; work in feature branches.

## Project Structure
```text
/
├── CLAUDE.md
├── README.md
├── src/
│   └── VinylVault/
│       ├── Program.cs
│       ├── Models/          # Domain models (Album, Track, ExportContract)
│       ├── Services/        # Business logic & state management
│       ├── Integrations/    # LocalStorage, JSON import/export, MusicBrainz API
│       ├── Pages/           # Routable Blazor pages (Collection, AddAlbum, AlbumDetails)
│       └── Components/      # Reusable UI components (AlbumCard, TracklistEditor, SearchBar)
└── tests/
    └── VinylVault.Tests/    # Unit tests for services and models
```

## Setup & Run (Local)
```bash
dotnet restore
dotnet run --project src/VinylVault
```

## Test
```bash
dotnet test
```
