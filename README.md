# Happy Birthday Card 🎂

A customizable, animated web birthday card — balloons, photos, a scroll-through message, and a celebration at the end. Send someone a link instead of a plain "happy birthday" text.

> **Credit:** This project is based on [AnshumanMahato/Happy-Birthday-Card](https://github.com/AnshumanMahato/Happy-Birthday-Card) (ISC licence). This copy is my customized deployment of that template; all credit for the original card design and code goes to the upstream author.

## What it does

- An animated birthday-card page personalized with the receiver's name and photo
- Optional nickname, custom birthday message, and a scrolling message section
- Optional "open date" — set the card to go live on a specific date (DD-MM-YYYY)
- Fully customizable through environment variables, no code edits needed for the basics

## Customization

The card is configured with environment variables (see [`example.env`](example.env) and [`docs/variables.md`](docs/variables.md)):

| Variable | Required | What it does |
| --- | --- | --- |
| `NAME` | Yes | Name of the receiver |
| `PIC` | Yes | URL of the receiver's photo (remote builds) |
| `NICKNAME` | No | Nickname shown in the card |
| `HBD_MSG` | No | The birthday message text |
| `SCROLL_MSG` | No | The scrolling message |
| `OPEN_DATE` | No | Date the card goes live (DD-MM-YYYY) |

Deeper tweaks (colours, timing, content) are documented in [`docs/customizations.md`](docs/customizations.md).

## Deploy your own

### Remote (Vercel / Netlify)

Deploy this repository to Vercel or Netlify and set the environment variables above in the hosting dashboard (`netlify.toml` is included for Netlify). `NAME` and `PIC` are mandatory for remote builds.

### Local build

```bash
git clone https://github.com/Krishna-kumar-1/Happy-Birthday-Card1
cd Happy-Birthday-Card1
npm install
```

1. Add a 1:1 photo of the receiver to the `./local` directory.
2. Create a `.env` file in the project root with your variables (start from `example.env`).
3. Build and preview:

```bash
npm run build   # production build into dist/
npm run watch   # dev build with file watching
```

## Tech used

- HTML, SCSS, and vanilla JavaScript (`src/`)
- [Parcel](https://parceljs.org) for bundling (`builder/` generates the final markup and image assets)
- Node.js build scripts with `dotenv`, `axios`, and `sharp`

## Licence

ISC, following the upstream project. See the original repository for details.
