# grc-dotnet

## Kom i gang

```bash
mise trust && mise install
mise run db:migrate
mise run dev
```

Krever mise, Docker og 1Password CLI (med desktop-integrasjon slått på).

## Læringsressurser

### 1. Razor Pages og CRUD
- [Introduction to Razor Pages](https://learn.microsoft.com/aspnet/core/razor-pages/)
- [Tutorial: Get started with Razor Pages](https://learn.microsoft.com/aspnet/core/tutorials/razor-pages/razor-pages-start)
- [Razor Pages with EF Core (Contoso University-serien)](https://learn.microsoft.com/aspnet/core/data/ef-rp/intro) – CRUD, relasjoner, sortering, paginering, concurrency
- [Partial views](https://learn.microsoft.com/aspnet/core/mvc/views/partial)

### 2. Database
- [EF Core – dokumentasjon](https://learn.microsoft.com/ef/core/)
- [EF Core – migrasjoner](https://learn.microsoft.com/ef/core/managing-schemas/migrations/)
- [Npgsql EF Core provider](https://www.npgsql.org/efcore/)
- [PostgreSQL – dokumentasjon](https://www.postgresql.org/docs/)

### 3. Autentisering
- [Introduction to Identity](https://learn.microsoft.com/aspnet/core/security/authentication/identity)
- [Scaffold Identity](https://learn.microsoft.com/aspnet/core/security/authentication/scaffold-identity)

### 4. Autorisasjon
- [Introduction to authorization](https://learn.microsoft.com/aspnet/core/security/authorization/introduction)
- [Simple authorization](https://learn.microsoft.com/aspnet/core/security/authorization/simple)
- [Role-based authorization](https://learn.microsoft.com/aspnet/core/security/authorization/roles)
- [Policy-based authorization](https://learn.microsoft.com/aspnet/core/security/authorization/policies)
- [Razor Pages authorization conventions](https://learn.microsoft.com/aspnet/core/security/authorization/razor-pages-authorization)
- [Resource-based authorization](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased) – f.eks. «deltaker i denne assessmenten»
- [Tutorial: App with user data protected by authorization](https://learn.microsoft.com/aspnet/core/security/authorization/secure-data) – roller + ressursbasert tilgang i Razor Pages

### 5. Sikkerhet
- [Prevent CSRF attacks (antiforgery)](https://learn.microsoft.com/aspnet/core/security/anti-request-forgery)

### 6. OIDC (senere)
- [External login providers](https://learn.microsoft.com/aspnet/core/security/authentication/social/)
- [Configure OpenID Connect web authentication](https://learn.microsoft.com/aspnet/core/security/authentication/configure-oidc-web-authentication)

### 7. htmx (senere)
- [htmx – dokumentasjon](https://htmx.org/docs/)
- [htmx – referanse](https://htmx.org/reference/) og [eksempler](https://htmx.org/examples/)
- [Hypermedia Systems](https://hypermedia.systems) – gratis bok fra htmx-forfatterne
- Supplement: [JetBrains – HTMX for ASP.NET Core Developers](https://www.jetbrains.com/guide/dotnet/tutorials/htmx-aspnetcore/what-is-htmx/)

### Verktøy og plattform
- [What's new in ASP.NET Core in .NET 11](https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-11)
- [.NET support policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core) – .NET 11 er STS (2 års support)
- [mise – dokumentasjon](https://mise.jdx.dev) og [.NET i mise](https://mise.jdx.dev/lang/dotnet.html)
- [1Password CLI](https://developer.1password.com/docs/cli/) og [secret references](https://developer.1password.com/docs/cli/secret-references/)
- [Docker Official Image: postgres](https://hub.docker.com/_/postgres) – merk at volumet monteres på `/var/lib/postgresql` for v18+