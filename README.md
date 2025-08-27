# Dr Phone — Back-office (starter Cloud)

Stack: **Next.js 14 (App Router) + Prisma (Postgres)** + **Tailwind** + **PDFKit**  
Mode: **France, non-assujetti TVA** — mention automatique « TVA non applicable — art. 293 B du CGI ».  
Autosave **global** (formulaires) + conversion **Devis → Facture** en 1 clic.

## 🚀 Démarrage local
```bash
pnpm i # ou npm i / yarn
cp .env.example .env
# Remplis DATABASE_URL (Neon conseillé), puis :
npm run prisma:push
npm run dev
```

## 🌐 Déploiement Cloud (recommandé)
- Front+API: **Vercel**
- Base de données: **Neon Postgres**
- Fichiers (photos/justifs): **Cloudflare R2 / Backblaze B2** (intégrer plus tard)
- Emails: **Resend** (modèles MJML) (à brancher plus tard)

## ✨ Features incluses
- Modèles: Clients, Appareils, Tickets, Devis, Factures, Paiements, Pièces, Garanties.
- API: création devis, **acceptation** → **facture** (numérotation `FAC-YYYY-####`, transaction).
- **Autosave** sur le formulaire de ticket (exemple réutilisable partout).
- **PDF facture** (`/api/invoices/:id/pdf`) avec la mention légale non-assujetti.
- UI minimaliste (dashboard, liste tickets).

## 🔢 Numérotation
- Devis: `DEV-YYYY-####`
- Facture: `FAC-YYYY-####`
- Stock décrémenté à l’émission de facture.

## 🧮 Marge
Pour chaque ligne (pièce) du devis/facture : saisir **coût HT** + **TVA fournisseur** → **coût TTC** auto.  
Prix facturé = `unitPriceHT` (HT= TTC côté vente).  
**Marge ligne** = `(unitPriceHT − costTTC) * qty`.

## 📄 Mentions légales facture
- SIREN: 898575147
- Adresse: 4T rue Guillaume du Fay, 59400 Cambrai, France
- **France uniquement** — « TVA non applicable — art. 293 B du CGI »

## 📌 À compléter ensuite (roadmap)
- Auth + rôles (Admin/Tech/Front/Audit) via Auth.js
- Emails (envoi devis/facture) + gabarits
- Upload direct S3 (photos) + tagging aux tickets
- Kanban des statuts + reporting marge/CA
- Paiements (cash/carte/virement) + reçus
- Garanties par type (3/6/12 mois) + SAV/RMA UI
- Temps réel (Pusher/Ably) pour verrous d’édition/kanban live

---

Fait pour Dawson / Dr Phone — 2025-08-26

## V2 incluse
- Éditeur de devis **autosave** (lignes pièce/MO, marge instantanée, total live)
- Création de devis depuis un ticket (`/tickets/:id/devis`)
- Page facture avec bouton **PDF**

### Logo PDF
- Place ton logo dans `public/logo.png` (déjà inclus) ou définis `LOGO_PATH` dans `.env`.
- Les PDF Devis/Facture affichent automatiquement le logo en en-tête.

## 💳 Encaissement (V6)
- Route: `POST /api/invoices/:id/payments` avec `{ amount, method: cash|card|transfer, reference? }`
- Mise à jour auto du statut facture: `issued` → `part-paid` → `paid` (avec `paidAt`).
- Reçu PDF: `GET /api/invoices/:id/receipt`
- UI: Page Facture → bouton **Encaisser** (modale), **Reçu PDF**.
