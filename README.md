# Infra Simplă

Site one-page pentru Infra Simplă. HTML static, un singur fișier (`index.html`), fără build.

## Publicare pe Vercel

Add New Project, importă acest repo, Framework Preset „Other”, fără build command, apoi Deploy.
Domeniul se adaugă la Settings, Domains.

## Formularul de contact

În `index.html`, constanta `ENDPOINT` din script e goală. Se completează cu adresa serviciului de formulare ales
și, dacă serviciul cere, cu cheia publică într-un câmp ascuns din formular. Adresa de email nu se pune în cod.
