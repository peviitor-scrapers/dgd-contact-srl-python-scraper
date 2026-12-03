# Changelog

Toate modificările notabile ale proiectului sunt documentate aici.
Formatul urmează [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.1.0] - 2026-12-03

### Changed

- Titlurile preluate din ANOFM nu mai conțin codul COR din față
  (ex. `333907 - AGENT SERVICII CLIENT` → `AGENT SERVICII CLIENT`).

## [2.0.0] - 2026-12-02

### Changed

- Restructurare conform `18-scraper-components.md`: cod în `scraper/`
  (`index.py`, `anaf.py`, `api.py`, `job_validator.py`, `validate_jobs.py`,
  `markdown_generator.py`, `recover.py`, `config/`), teste, `docs/`, `ai/`.
- Workflow-uri separate: `job-seeker-ro-spider.yml`, `automation-testing.yml`,
  `job-deep-validate.yml`, `automation-template-sync-check.yml`,
  `job-recovery-from-disaster.yml`.

### Added

- Ștergerea automată a joburilor expirate sau dispărute din sursă, limitată la
  prefixul ANOFM al acestei firme.
- Validare `head`/`content` prin `python -m scraper.validate_jobs`.
- Pagina de prezentare `docs/index.html`, generată împreună cu `docs/jobs.md`.

## [1.0.0] - 2026-11-30

### Added

- Scraper Python pentru DGD CONTACT S.R.L. (CIF `46325701`), sursa ANOFM.
- Publicare în peviitor și workflow zilnic.
