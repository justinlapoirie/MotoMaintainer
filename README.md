# MotoMaintainer
Motorcycle Maintenance Webapp

Flask + PostgreSQL backend. The front end is not built yet.

```
moto_tracker/
  apps/app.py           Flask server (all endpoints)
  databases/schema.sql  Tables, seed data, limited database role
  requirements.txt      Python packages
  .env.example          Template for your .env file
  API.md                Endpoint reference
```

## Setup

You need Python 3.10+, PostgreSQL and pgAdmin 4. Run terminal commands from the `moto_tracker` folder.

### 1. Database (pgAdmin 4)
1. Create a database named `moto_tracker`.
2. Open the Query Tool on that database, open `databases/schema.sql`, and execute the whole file with nothing highlighted. Connect as an admin such as `postgres`. Re-running it erases the data.
3. In the Query Tool, set the app role's password (do not save it in any submitted file):
   ```sql
   ALTER ROLE moto_app PASSWORD 'choose-a-strong-password';
   ```

If you see "current transaction is aborted", run `ROLLBACK;` and execute the file again. The first error shown is the one to fix.

### 2. Python environment
Windows (PowerShell):
```powershell
py -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
copy .env.example .env
```
macOS / Linux:
```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cp .env.example .env
```

### 3. Configure `.env`
- `DB_PASSWORD`: the password from step 1.3.
- `SECRET_KEY`: a random string. Generate one with `py -c "import secrets; print(secrets.token_hex(32))"` (use `python3` on macOS/Linux).
- `DB_PORT`: change it if your server is not on 5432 (see the server's Properties > Connection in pgAdmin).

### 4. Run
```
Windows:      .venv\Scripts\python apps\app.py
macOS/Linux:  .venv/bin/python apps/app.py
```
The server runs at http://127.0.0.1:5000. Opening it shows "Maintenance tracker API is running."

## Try it without a front end
Leave the server running and open a second terminal.

Windows (PowerShell):
```powershell
$base = "http://127.0.0.1:5000"
$body = @{ username = "alex"; password = "RideSafe!2026" } | ConvertTo-Json
Invoke-RestMethod "$base/api/login" -Method Post -ContentType "application/json" -Body $body -SessionVariable s
Invoke-RestMethod "$base/api/bikes" -WebSession $s
Invoke-RestMethod "$base/api/bikes/1/export" -WebSession $s
```
macOS / Linux:
```bash
curl -c cookies.txt -H "Content-Type: application/json" \
  -d '{"username":"alex","password":"RideSafe!2026"}' http://127.0.0.1:5000/api/login
curl -b cookies.txt http://127.0.0.1:5000/api/bikes
curl -b cookies.txt http://127.0.0.1:5000/api/bikes/1/export
```

## Demo accounts
| Username | Password |
|---|---|
| alex | RideSafe!2026 |
| jordan | TwistyRoads#7 |
| sam | WrenchTime$42 |

## Troubleshooting
| Symptom | Fix |
|---|---|
| `KeyError: 'SECRET_KEY'` | `.env` is missing or not in the `moto_tracker` folder. |
| "Server error." and `password authentication failed` in the terminal | `DB_PASSWORD` does not match step 1.3. |
| `connection refused` | PostgreSQL is not running, or `DB_PORT` is wrong. |
| `relation "users" does not exist` | `schema.sql` was run in a different database. |
| `No module named ...` | Use the `.venv` Python shown above. |

## Contribution
_TODO: write your contribution paragraph._
