# chic_and_cheap

## Rôle
Logiciel de gestion d'une boutique de prêt-à-porter (ventes, stock, factures PDF), pour un client.

## Stack
Python, SQLite, bcrypt, ReportLab, Pillow ; paquet PyInstaller (`ChicAndCheap.spec`).

## Lancer
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python app.py
./build_linux.sh   # exécutable Linux (build_exe.bat sous Windows)
```

## Tester
```bash
.venv/bin/python -m pytest tests
```
