# dgd-contact-srl-python-scraper

Scraper Python pentru joburile **DGD CONTACT S.R.L.** (CIF `46325701`), trimise către
[peviitor.ro](https://peviitor.ro).

Sursa: API-ul public [ANOFM](https://mediere.anofm.ro/) (`vw_public_job_posting`), filtrat după
`employer_tax_code = 46325701`. Anunțurile expirate (`job_expiry_date`) și cele mai vechi de
180 de zile sunt excluse. 9to5.ro oglindește aceeași ofertă, deci nu e sursă separată.

Repo dedicat deoarece runnerul central nu livrează joburile acestei firme în API
(`/v1/scraper/jobs/?cif=46325701` -> 404 la data verificării, 30.11.2026).

## Rulare

```bash
python scraper.py            # dry run
python scraper.py --upload   # trimite joburile către API
```

Workflow-ul `.github/workflows/scrape.yml` rulează zilnic și la `workflow_dispatch`.
