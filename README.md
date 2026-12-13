# AI Financial Advisor

A budgeting prototype that lets you change a monthly expense and immediately see how it affects your savings. The dashboard calculates the numbers in TypeScript. An optional Gemini integration can explain the budget, generate a goal plan, or answer follow-up questions.

**My contribution** — I built the React dashboard, implemented the financial calculations, and integrated Gemini for explanations and chat.

[Budget calculations](src/utils/finance.ts) · [Gemini integration](src/services/geminiService.ts) · [PDF reports](src/utils/pdfExport.ts)

## Run the dashboard locally

Use Git, Node.js 22 or later, and npm. You can try the budget calculations without an API key.

```sh
git clone https://github.com/Ritik-hub2024/ai-financial-advisor.git
cd ai-financial-advisor
npm install
npm run dev
```

Open [the local app](http://127.0.0.1:3000/) or use the address Vite prints. Register a disposable demo account with a made-up email address and a unique test password.

> [!IMPORTANT]
> The [sign-in flow](src/context/AuthContext.tsx) stores demo account details in browser local storage. The [app](src/App.tsx) also saves the budget and goal under keys shared by that browser origin. Use fictional data only. Signing out leaves saved data in the browser. Clear the site's storage after testing.

## Try a budget change

1. In **Data Entry Panel**, set **Monthly Income** to ₹50,000 and leave extra income off.
2. Set **Housing** to ₹20,000 and **Food** to ₹10,000. Leave the other expenses at zero.
3. Check the **Dashboard** summary, then increase **Housing** to ₹25,000.

| Monthly expenses | Monthly savings | Savings rate |
| ---: | ---: | ---: |
| ₹30,000 | ₹20,000 | 40% |
| ₹35,000 | ₹15,000 | 30% |

The calculation floors savings at zero. For example, expenses of ₹52,000 against the same income show zero savings. The savings figure alone therefore hides the ₹2,000 shortfall.

## Optional Gemini features

For a local experiment, put the variable `VITE_GEMINI_API_KEY` in a private `.env.local` file in the project root and restart Vite. The selected model must be available to your account.

Gemini requests can send budget and goal information to the provider. Vite exposes client-side variables to the browser. Keep keys out of commits and public builds. A hosted version should make model requests through a server that holds the key.

## Development checks

| Command | What it does |
| --- | --- |
| `npm run lint` | Checks TypeScript types without emitting files |
| `npm run build` | Runs TypeScript and builds the Vite app |
| `npm run preview` | Serves the built app locally |

This project is an educational demonstration. Treat generated suggestions as examples only.
