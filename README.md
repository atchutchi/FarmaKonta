![NôFarma by ABIPTOM](docs/design/brand/nofarma-logo.png)

# FarmaKonta · NôFarma by ABIPTOM

**Offline-first pharmacy management software for Guinea-Bissau.** FarmaKonta is the repository for NôFarma, a native Windows application built in C# and .NET. It gives pharmacy teams a way to manage products, suppliers, stock and cash shifts on the same computer, even when the internet is unavailable.

**Status: in development.** The core desktop workflows below are implemented in the repository. Sales, invoicing and the cloud services are not ready for production.

> **Em português:** O FarmaKonta é o repositório do NôFarma, uma aplicação Windows para farmácias da Guiné-Bissau. Já inclui configuração e acesso local, produtos, fornecedores, stock por lote, compras, importação de inventário e gestão de turnos de caixa. Vendas, faturação, sincronização e portal remoto continuam em desenvolvimento.

## What works today

| Area | Implemented in the Windows application |
| --- | --- |
| Setup and access | Pharmacy setup, administrator creation, local sign-in, recovery code and user administration. |
| Catalogue and suppliers | Product and supplier records, including product codes and barcodes. |
| Inventory and purchasing | Stock by batch and expiry date, stock entries and adjustments, and traceable receipt of purchases. |
| Initial inventory import | Read Excel or CSV, validate the data before confirmation and report import errors. |
| Cash shifts | Open and close a shift, consult the current shift and record manual cash movements. This does not yet include point-of-sale checkout. |
| Licensing | Activate from a signed licence file and apply local operation rules based on licence status. |

The desktop stores its operational data locally in SQLite. The [API](src/Nofarma.Api) currently exposes a liveness endpoint, the [Blazor admin web project](src/Nofarma.AdminWeb) provides the portal foundation, and the [sync worker](src/Nofarma.Sync) is a scaffold. PostgreSQL is provided for local cloud-side development; it is not required for the desktop's offline workflows. Synchronisation, remote reporting and backup services are product goals, not shipped features.

## Architecture

| Layer | Stack and responsibility |
| --- | --- |
| [Desktop](src/Nofarma.Desktop) | C#, .NET 10 and WinUI 3/XAML. Native Windows UI, navigation and view models. |
| [Domain](src/Nofarma.Domain) and [Application](src/Nofarma.Application) | Business rules and use cases for identity, inventory, purchasing, licensing and cash shifts. |
| [Infrastructure](src/Nofarma.Infrastructure) | EF Core and SQLite for local persistence; Open XML for reading Excel inventory files. |
| [Cloud foundations](src) | ASP.NET Core API, Blazor admin web, .NET background worker and shared contracts. Docker Compose provides PostgreSQL for development. |
| [Quality checks](tests) | xUnit unit, integration and architecture tests. The [Windows CI workflow](.github/workflows/ci.yml) checks formatting, builds the solution and runs the tests. |

## Run the Windows application

Use Windows 10 22H2 (64-bit) or Windows 11 and the .NET 10 SDK version specified in [global.json](global.json). The example below targets an x64 Windows environment. Run the commands from the repository root in PowerShell:

```powershell
dotnet restore Nofarma.slnx --locked-mode
dotnet build src/Nofarma.Desktop/Nofarma.Desktop.csproj --configuration Debug --no-restore -warnaserror
& ".\src\Nofarma.Desktop\bin\Debug\net10.0-windows10.0.19041.0\win-x64\Nofarma.Desktop.exe"
```

The development build runs unpackaged, without MSIX. On first launch, complete the setup wizard and keep the recovery code securely outside the workstation. The default build is unlicensed; see [licensing and release channels](docs/development/licensing.md) before testing workflows that require an active licence. Use fictitious data for development and demos.

### Run the API locally

The liveness endpoint can be checked without starting the desktop:

```powershell
dotnet run --project src/Nofarma.Api --no-launch-profile --urls http://127.0.0.1:5080
```

Open `http://127.0.0.1:5080/health/live` or use the [Postman collection](postman/Nofarma.postman_collection.json). To bring up the development PostgreSQL instance, copy [deploy/.env.example](deploy/.env.example) to `deploy/.env`, set a strong local password and run:

```powershell
docker compose -f deploy/compose.dev.yml --env-file deploy/.env up -d
```

Keep local environment files, operational data and credentials out of Git.

### Verify changes

From Windows, after restoring the solution:

```powershell
dotnet format Nofarma.slnx --verify-no-changes --no-restore
dotnet build Nofarma.slnx --configuration Release --no-restore -warnaserror
dotnet test Nofarma.slnx --configuration Release --no-build
```

## Product and technical documentation

- [Product brief](PRODUCT.md) and [functional and technical specification](docs/superpowers/specs/2026-07-27-nofarma-product-design.md)
- [Design system](DESIGN.md) and [visual preview atlas](docs/design/previews/README.md). The images show design references, not screenshots of completed features.
- [Local identity and offline access](docs/development/local-identity.md)
- [Inventory, purchases and initial import](docs/development/inventory.md), with an [example CSV](docs/development/inventory-import-template.csv)
- [Licensing and release channels](docs/development/licensing.md)
- [Verification notes](docs/development/verification.md)

Developed by [ABIPTOM](https://www.abiptom.gw/).
