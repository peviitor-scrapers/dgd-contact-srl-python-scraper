# DGD CONTACT S.R.L. — scraper peviitor.ro

Scraper Python pentru ofertele de muncă publicate de **DGD CONTACT S.R.L.**
(CIF `46325701`) pe [ANOFM mediere](https://mediere.anofm.ro).
Joburile sunt publicate în API-ul [peviitor.ro](https://api.peviitor.ro).

## Ce face

1. Citește ofertele active din API-ul public ANOFM, filtrate după CIF.
2. Elimină codul COR din titlurile ANOFM (ex. `333907 - AGENT SERVICII CLIENT`
   devine `AGENT SERVICII CLIENT`).
3. Ignoră ofertele expirate sau mai vechi de 180 de zile.
4. Publică joburile în `POST /v1/scraper/jobs/upload/`.
5. Șterge din peviitor doar joburile proprii (prefix ANOFM) care nu mai apar
   în sursă sau răspund cu 404/410.
6. Regenerează `docs/jobs.md`, `docs/company.json`, `docs/index.html`.

## Rulare

```bash
python -m unittest discover -s tests -v
python -m scraper.index               # dry-run
python -m scraper.index --upload      # publicare + cleanup
```

Fără dependențe externe; necesită Python 3.9+.

## Structură

- `scraper/index.py` — orchestrare.
- `scraper/anaf.py` — citirea ANOFM (sursa de date).
- `scraper/api.py` — API-ul peviitor (upload, delete, company core).
- `scraper/job_validator.py`, `scraper/validate_jobs.py` — verificare joburi.
- `scraper/recover.py` — refacerea documentului de companie.
- `scraper/markdown_generator.py` — generarea paginii `docs/`.
- `scraper/config/` — `company.json`, `scraper.json`.
- `tests/` — teste unitare, fără rețea.
- `docs/` — pagina GitHub Pages.
- `ai/` — note de mentenanță.

## Workflow-uri

| Workflow | Rol |
| --- | --- |
| `job-seeker-ro-spider.yml` | rulează zilnic scraperul și publică joburile |
| `automation-testing.yml` | teste la push/PR + verificare company core |
| `job-deep-validate.yml` | verificare săptămânală a URL-urilor de job |
| `automation-template-sync-check.yml` | verifică fișierele obligatorii de template |
| `job-recovery-from-disaster.yml` | reface compania în company core la nevoie |

## Linkuri

- [Company JSON](docs/company.json)
- [Jobs](docs/jobs.md)
- [Pagina](docs/index.html)
- [peviitor.ro](https://api.peviitor.ro/v1/scraper/jobs/?cif=46325701)
