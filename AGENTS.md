# ClamGuard

Interfaz WinForms en C# para Windows que envuelve el motor antivirus ClamAV (`clamscan`, `clamd`, `freshclam`) con protección residente (servicio Windows), cuarentena, convivencia con Windows Defender, cortafuegos, IOCs (STIX2), auditoría de archivos y desinstalación completa. App e interfaz en español por defecto.

## Compilar y verificar

- Único paso de build: `.\build.ps1` (PowerShell, Windows + .NET Framework 4.x `csc.exe`; no hay SDK de .NET, no NuGet, no restauración, no `.csproj`/`.sln`).
- `.\build.ps1` → `dist\ClamGuard.exe` + `dist\ClamGuard-1.2.0-win.zip`. El script compila **todos los `src\*.cs`**, incrusta `app.manifest` (`requireAdministrator`), `app.ico` y `lang\*.json` como recursos `ClamGuard.lang.<idioma>.json`, copia `lang\` + `README.md` a `dist`, referencia ensamblados de .NET Framework 4.8 explícitamente, y **falla si el `.exe` no contiene `requireAdministrator`**.
- `.\build.ps1 -Test` → `dist\ClamGuard.Test.exe`, **sin manifiesto UAC**. Para automatización: `CLAMGUARD_NO_ELEVATE=1` o `--no-elevate`; **solo** omite la comprobación/elevación UAC (sin privilegios reales no podrá instalar servicio ni MSI; el `README` dice que no permite instalarlos) y no debe usarse en equipos reales. No es un modo de test automatizado.
- **No hay suite de tests, linter, formateador ni CI.** Verificación = build correcto. Añadir un `.cs` en `src` no requiere registrarlo en ninguna parte.
- Warning preexistente `CS0105` (`using System.Drawing` duplicado, `src\AuditDialog.cs`); no bloquea. `dist\`, `*.exe`, `*.zip`, `*.pdb`, `*.locked*`, `.vs/`, `*.user` están gitignored.

## Nivel de lenguaje C# (lo que rompe el build)

- Compilador = `csc.exe` de .NET Framework v4.0.30319 → **C# 5**. **No** usar interpolación `$"..."` (`CS1056`), `nameof`, null-conditional `?.`, `??=`, cuerpos de expresión en miembros (`int F() => 1`), `out var`, tuplas, pattern matching, records ni anotaciones de nulabilidad. **Sí** `async`/`await`, `??`, `delegate`, lambdas (`=>`). Concatenar con `+`, usar `string.Format`, declarar `out x` antes.
- Fuentes UTF-8; build con `/codepage:65001`. Código, comentarios y textos de UI en español por defecto.

## Arquitectura y puntos de entrada

- Todo en namespace `ClamGuard`. Entrada `src\Program.cs` `Main` (`[STAThread]`). **App exige administrador**: manifiesto + relanzado con verbo `runas` (`src\Elevation.cs`, `--elevated` interno; `CLAMGUARD_NO_ELEVATE=1`/`--no-elevate` desactivan solo para pruebas). Instancia única `Local\ClamGuardGui`.
- `--service` → servicio Windows **`ClamGuardResident`** (`ClamGuardService` en `src\ResidentService.cs`; instalado con `sc create ... start= auto obj= LocalSystem`, mismo exe + `--service`; por eso el código debe funcionar como `LocalSystem` sin perfil de usuario).
- `--uninstall` → `MainForm` en modo desinstalación completa (`src\Uninstaller.cs`); `ClamGuard.exe --uninstall`.
- **Datos en `%ProgramData%\ClamGuard`**; override con `CLAMGUARD_DATA` (leído una sola vez al iniciar; fijarlo antes; el servicio usa la misma carpeta; no cambiarlo tras instalar el servicio). `src\AppPaths.cs` centraliza rutas: `settings.json`, `state.json`, `defender-state.json`, `logs\`, `db\`, `quarantine\`, `downloads\`, `temp\`, `clamd.conf`, `freshclam.conf`; `ProductVersion="1.2.0"`, `ServiceName="ClamGuardResident"`, `ClamdPort=3310`. `clamd` solo `127.0.0.1`.
- **ClamAV no se incluye**: `src\Installer.cs` descarga MSI oficial Cisco-Talos + verifica SHA-256 + firmas; `AppPaths.FindClamAvDirectory` busca en Program Files, `%ProgramData%\ClamGuard\clamav`, `C:\ClamAV`, `PATH`; requiere `clamscan.exe` + `freshclam.exe` (+ `clamd.exe`). `src\ClamAv.cs` gestiona `clamd`. `src\ProcessRunner.cs` (clases `Cmd`/`Proc`: `Cmd.Quote`, `Proc.Run`, `Proc.RunStreaming`, `Proc.RunHidden`) para lanzar procesos.
- Módulos principales (`src\*.cs`): `MainForm`, `Dialogs`, `Controls`, `Theme`, `Firewall`/`FirewallDialog`/`FirewallState`, `Ioc`, `Audit`/`AuditDialog`, `AppSettings`, `AppLog`, `Scanner`, `Quarantine`, `Defender`, `ServiceManager`, `Uninstaller`, `UpdateChecker`, `L10n`. JSON propio: ajustes/estado con `DataContractJsonSerializer` + `[DataContract]` (`JsonStore`, `System.Runtime.Serialization.Json`); idiomas con parser plano propio (`L10n`); sin dependencias externas.
- **Zonas sensibles — no simplificar ni silenciar errores**: `src\Defender.cs` (añade exclusiones de Defender; **pausa/reanuda protección en tiempo real**; `defender-state.json`; restauración al detener/desinstalar/salir + orphan recovery + re-comprobación periódica; puede fallar por Tamper Protection; **siempre restaurar Defender**); `src\Quarantine.cs` (AES-256-CBC + HMAC-SHA256, clave DPAPI `LocalMachine`, metadatos JSON); `src\Uninstaller.cs`; `src\ServiceManager.cs`.

## Localización

- `src\L10n.cs`, `L10n.T(clave, args...)`, `L10n.Load(idioma)`; idioma por defecto `es-ES`; `string.Format` con `{0}`; cadenas sin traducción devuelven la clave.
- `lang\es-ES.json` (defecto; claves `app.title`, `menu.*`, `btn.*`, `settings.*`, `status.*`, `update.*`, `about.*`, `ioc.*`, `firewall.*`, `uninstall.*` + literales españoles; valores españoles) y `lang\en.json` (**clave = texto español literal**, valor en inglés; p. ej. `L10n.T("Análisis rápido")`).
- Orden de resolución: recurso embebido `ClamGuard.lang.<idioma>.json` → `lang\<idioma>.json` junto al exe → fallback `en`. Build incrusta `lang\*.json` **y** copia `lang\`. **Al añadir textos, actualizar `lang\es-ES.json` y `lang\en.json`.**
- Parser JSON propio: objeto plano `{"clave":"valor"}`; sin anidamiento/arrays; escapes `\"`/`\\`; UTF-8 sin BOM.

## Documentación y convenciones existentes

- `README.md` (usuario + compilación + UAC + `CLAMGUARD_DATA`/`CLAMGUARD_NO_ELEVATE` + desinstalación + seguridad + solución de problemas), en español. **Contiene datos obsoletos**: dice paquete `dist\ClamGuard-1.0.0-win.zip` (real `ClamGuard-1.2.0-win.zip`, `AppPaths.ProductVersion=1.2.0`) y `cd ClamGuard`. Fiarse de `build.ps1`, `AppPaths`, `src\*.cs`; `AssemblyVersion` es `1.0.0.0`.
- `SESSION_CONTEXT.md` (notas de sesión para OpenCode, español): útil como resumen, **pero con datos obsoletos** (dice versión 1.1.0/tag v1.1.0 y repo `davidcasascompetenciadigital-prog/ClamGuard`; real v1.2.0 + remotes `origin` `jsc03/ClamGuard_jsc03` y `upstream` `davidcasascompetenciadigital-prog/ClamGuard`). Verificar antes de usar.
- `app.manifest`: `requireAdministrator`, `dpiAware`, `longPathAware`, common-controls v6. `app.ico` (16/32/48/64/256, escudo+check) regenerable con `tools\make-icon.ps1`. `LICENSE`, `SESSION_CONTEXT.md`, `captura-clamguard.png`.
- No hay `.editorconfig`, `opencode.json`, hooks activos, `CLAUDE.md` ni `.cursorrules`. No hay flujo de PRs/releases definido en el repo; no inventar convenciones de ramas.
