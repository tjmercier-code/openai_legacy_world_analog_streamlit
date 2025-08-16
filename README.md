
# World Analogs — Streamlit App (Legacy .xls version)

**Use this if you must upload an original `.xls` workbook.**  
This pins **Pandas==1.5.3** with **xlrd==1.2.0** to maintain `.xls` support.

## Deploy on Streamlit Community Cloud
- App file: `app.py` (upload your `.xls` in the UI)
- Requirements pin old Pandas/xlrd to ensure `.xls` reading

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Notes
- `.xlsx` is also supported via `openpyxl`.
- This stack is older and heavier; prefer the Modern version when possible.
