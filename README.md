# Dusengimana Jean Bosco: Portfolio

My portfolio site: production projects with case studies, experience, skills, a contact form and a CV that is generated as a PDF in the browser.

**Live:** [boscodev.vercel.app](https://boscodev.vercel.app/)

## Stack

| Layer | Tech |
|---|---|
| Framework | React 19, TypeScript |
| Interface | MUI 9 with a custom theme, Emotion |
| Build | Vite 8 |
| CV | `@react-pdf/renderer`, loaded only when someone downloads it |
| Contact form | EmailJS |
| Fonts | Inter, Fraunces, JetBrains Mono |
| Hosting | Vercel |

## Projects shown

| Project | What it is | Where |
|---|---|---|
| Mbunda | Football fan support with MTN MoMo, on web and USSD | [mbunda.com](https://mbunda.com), `*933#` |
| UrutiMall | B2B marketplace with Passkeys login | [urutimall.com](https://urutimall.com) |
| ZahabuCore | Insurance brokerage platform | [zahabu.rw](https://zahabu.rw) |
| Locwise / SparkMonitoring | Credit-risk monitoring for e-motorcycle loans | Private client |
| ITRACOM-SIGD | Multi-country ERP | Private client |
| UrutiPay | Mobile ERP for HR and payroll | Private client |
| ClassPoint | Corporate site for an engineering firm | [classpointco.com](https://classpointco.com) |
| Hyppopeace | Booking platform for a coaching practice | [hyppopeace.com](https://hyppopeace.com) |

## Getting started

```bash
npm install
npm run dev        # development server
npm run lint       # ESLint
npm run build      # type-check and production build, into dist/
npm run preview    # serve the production build
npm run cv:check   # render the CV and check that its text can be read by recruiters' software
```

## Structure

```
src/
├── data/         # Content: portfolio.ts (site) and cv.ts (PDF)
├── sections/     # Page sections; work/ holds project cards and case studies
├── components/   # Shared pieces
├── cv/           # PDF template
├── lib/          # Routing, contact, CV download and record helpers
├── app/          # Notices and contact context
└── theme/        # Colours, type and MUI theme
```

## Updating content

The same facts appear in three places. Change all that apply:

1. `src/data/portfolio.ts`: everything on the page. Project screenshots go in `public/work/` at 1440 × 900.
2. `src/data/cv.ts`: the PDF. Run `npm run cv:check` afterwards.
3. `index.html`: the description, structured data and crawler copy. Then update `lastmod` in `public/sitemap.xml`.

See [SEO.md](SEO.md) for search engine steps and [uiuxdesignsystemMD.md](uiuxdesignsystemMD.md) for the visual rules.

## Contact

[dusengimana06@gmail.com](mailto:dusengimana06@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jean-bosco-dusengimana-b67b6a401) · [GitHub](https://github.com/bosco250)
