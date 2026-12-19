# Tando repository rename

The GitHub repository is now `deswandhi/tando`. This update completes the source-level rename after the earlier public Tando branding release. It updates service identifiers, environment settings, cookies, paths, component names, deployment examples and documentation. It uses the supplied `manage-repo/logo/Tando v3.png` unchanged in the frontend, app icon, docs and deck assets. AIOps remains the name of the product category.

## Identifier mapping

| Previous | New |
| --- | --- |
| `deswandhi/aiops` | `deswandhi/tando` |
| `aiops-backend`, `aiops-frontend` | `tando-backend`, `tando-frontend` |
| Compose project `aiops` | `tando` |
| `aiops-data`, `/data/aiops.db` | `tando-data`, `/data/tando.db` |
| `AIOPS_DB_PATH` | `TANDO_DB_PATH` |
| `AIOPS_EVALUATOR_ENABLED` | `TANDO_EVALUATOR_ENABLED` |
| `AIOPS_EVALUATOR_INTERVAL_SECONDS` | `TANDO_EVALUATOR_INTERVAL_SECONDS` |
| `aiops_session` | `tando_session` |
| `grafana.aiops.iohtechco.com` | Proposed `grafana.tando.iohtechco.com` |
| `AIOpsChat.tsx` / `AIOpsChat` | `TandoChat.tsx` / `TandoChat` |
| `/var/www/aiops-docs` | Proposed `/var/www/tando-docs` |

The primary product URL is `https://tando.iohtechco.com`. The checked-in Caddy template deliberately retains the previous portal hostname as an API compatibility alias and browser redirect. Other renamed URLs, image tags and paths describe the intended configuration, not verified live resources. API route contracts and generic `PORTAL_*` authentication settings are unchanged.

## Migrate an existing installation

1. Inspect the actual Compose project, recovered configuration, service names, image tags, mounts, volumes, networks, private environment settings and Caddy routes. The resolved `compose.recovered.json` is private and is not updated by this source change.
2. Back up the SQLite database consistently, telemetry volumes, private configuration, Caddy configuration and certificate storage. Record the running images and a tested rollback procedure.
3. Map the old data volume explicitly and preserve its existing SQLite filename during cutover, or perform a controlled database copy while writers are stopped. Set `TANDO_DB_PATH` to the actual preserved file. A new project, volume or default filename otherwise creates a separate empty store and seeds new default records.
4. Update service keys, nginx/Caddy upstreams, evaluator settings, automation scripts, image tags and environment consumers together. Build or tag the new images before attempting `--no-build`. The old metadata-only `Dockerfile.rebrand` was removed: this rename requires all backend source modules, not only `main.py`.
5. Retain existing credentials and authorization policy. The new cookie name and backend restart require a fresh sign-in; existing browser sessions do not migrate automatically.
6. Coordinate Grafana DNS, TLS, origin settings, OAuth/integration callbacks and documentation publication paths. The VM is shared with Lontara, so merge application-specific Caddy changes into its current configuration and validate before reloading. Do not replace the shared file from a historical snapshot or start the original proxy-container overlay on that host.
7. Verify authentication, admin/viewer authorization, database integrity and row counts, monitoring/evaluation, insights, telemetry access, alerts, dashboards and rollback before retiring old resources.

No production deployment, DNS, VM, credential, database or persistent-volume migration is performed by this repository rename. Operational examples in the relabeled docs require comparison with the actual installation before execution.

## Historical records

`RECOVERY.md` and `docs/rebranding-tando.md` are preserved historical reports. Their old runtime names, paths, image tags and verification results describe their recorded dates. They are not instructions to apply the renamed source directly to the running installation. Historical screenshots may show older branding; they have not been recaptured. Source-level changes in other operational docs do not constitute fresh inspection or test evidence from production.

## Local verification

Run backend offline tests with Python 3.11, matching the Docker runtime:

```sh
cd portal/backend
python -m pip install -r requirements-test.txt
python -m unittest test_auth test_platform test_insights -v
```

The test dependencies use the runtime constraints and omit forecasting packages not exercised by these tests. They do not validate Prophet/CmdStan forecasting or live ClickHouse/Gemini access. Frontend validation is `npm ci` followed by `npm run build` from `portal/frontend`. GitHub CI also renders the renamed Compose templates without starting services.
