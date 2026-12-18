# Docker operations

Use Docker Desktop in Linux container mode or Docker Engine 28 or newer with Compose. The build pins Node 22.16.0 and Python 3.12 by digest. Node builds the dashboard, then the Python runtime serves the compiled files and API on one origin. The runtime uses UID/GID 10001 and hash-locked Python dependencies.

```powershell
docker compose --env-file .env.example build app
docker compose --env-file .env.example run --rm --no-deps refresh
docker compose --env-file .env.example up --detach app

$base = 'http://127.0.0.1:8000'
Start-Process $base
Invoke-RestMethod "$base/health"
Invoke-RestMethod "$base/api/v1/kpis"
Invoke-RestMethod "$base/api/v1/chat/status"
(Invoke-WebRequest "$base/docs" -UseBasicParsing).StatusCode
```

Stop any native FastAPI process on port 8000 before starting Docker. The published host port binds only to `127.0.0.1`. Use that address for containerized chat. Compose places the app on a dedicated bridge and the chat routes verify its gateway, host, and browser origin. Keep this service local and the bridge dedicated to this application. If `172.30.80.0/24` conflicts with a local network, set `ECOMMERCE_SUBNET` to an unused private subnet and `ECOMMERCE_GATEWAY` to its gateway address. [Docker port binding](https://docs.docker.com/engine/network/port-publishing/)

The warehouse volume is writable only for maintenance. The separate usage volume stays writable while serving. Both named volumes survive stop, restart, replacement and `down`. Keep the same Compose project name and avoid `down --volumes`. Stop all readers before refresh.

```powershell
docker compose --env-file .env.example stop app
docker compose --env-file .env.example run --rm --no-deps refresh
docker compose --env-file .env.example up --detach app
docker compose --env-file .env.example restart app
# Stop and remove the service container while preserving both volumes.
docker compose --env-file .env.example down
```

## Load the full dataset

Use the default fixture refresh for fast, repeatable tests. For demonstrations, explicitly refresh the full synthetic DummyJSON dataset over the network. Run the following in the same Compose project and stop all warehouse readers first.

```powershell
docker compose --env-file .env.example stop app
docker compose --env-file .env.example run --rm --no-deps refresh python -m ecommerce.refresh --live
if ($LASTEXITCODE) { throw 'DummyJSON refresh failed' }
docker compose --env-file .env.example up --detach app
```

A full refresh on 25 November 2026 contained 208 carts and 2,417 items, with gross simulated value **3,834,278.63** and average value **18,434.03**. Later refreshes reflect the source at the time they run. [Verification record](verification.md)

## Optional AI at runtime

Compose defaults to AI disabled with no key. Use `--env-file .env.example` for the documented baseline to avoid automatically loading a local `.env`. To enable the assistant, first [migrate any native usage ledger](ai-assistant.md#migrate-the-native-usage-ledger) while both apps are stopped. Use a dedicated PowerShell terminal for the masked prompt. Docker administrators can inspect runtime environment variables.

```powershell
$key = Read-Host 'Anthropic API key' -AsSecureString
try {
    $env:ANTHROPIC_API_KEY = [System.Net.NetworkCredential]::new('', $key).Password
    $env:AI_ENABLED = 'true'
    docker compose --env-file .env.example up --detach --force-recreate --no-build app
} finally {
    Remove-Item Env:ANTHROPIC_API_KEY -ErrorAction SilentlyContinue
    Remove-Item Env:AI_ENABLED -ErrorAction SilentlyContinue
    $key.Dispose()
}
```

To return to disabled mode, clear any AI overrides, then recreate the service with the example file. A regular restart retains the existing container configuration. Recreating the same service keeps both named volumes. [Runtime settings and ledger migration](ai-assistant.md)

## Repeat the image checks

```powershell
docker compose --env-file .env.example build app
docker run --rm --network none --tmpfs /tmp:rw,nosuid,nodev,mode=1777 ecommerce-fullstack:local python -m pytest -q --basetemp /tmp/pytest-ecommerce -p no:cacheprovider
& .\scripts\Test-FullStack.ps1 -Image ecommerce-fullstack:local -CleanupVolumes
# If needed, add -Port 18080 and -SubnetPrefix 172.29.90 to isolate the test.
```
