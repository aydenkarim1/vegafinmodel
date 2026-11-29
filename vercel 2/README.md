# HERD financial model

Static web app. No build step.

- `index.html`: the model page (engine, charts, levers, Excel export)
- `model.txt`: the spreadsheet template (HERD_financial_model_v0.2.xlsx, base64) used by the Excel export

Deploy: import this folder or repo on vercel.com/new (framework preset: Other, no build command), or run `npx vercel --prod` inside it.
