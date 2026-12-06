# Sahmi

**Practice trading with an AI coach, for 18 to 25 year olds, opened from CIH Mobile.**

CIH Bank University Hackathon Tour 2026 · Theme: Seamless Banking · Track: Financial Inclusion for Youth & Students

## ▶ [Try the live demo](https://elhanijad.github.io/Sahmi/)

**https://elhanijad.github.io/Sahmi/** · works on phone and laptop, no install, no account.

**Sahmi Budget (companion demo):** [https://claude.ai/artifact/YBVGoF7RGUAPueYiv5V7gZ](https://claude.ai/artifact/YBVGoF7RGUAPueYiv5V7gZ) · a budgeting screen that shows what is safe to spend and fills an invest pocket. Best opened in a browser; on a phone with the Claude app, long-press the link and choose "Open in browser".

The whole app is one HTML file (`index.html`) with no framework and no external library. It can also be downloaded and opened in any browser.

## Languages

Sahmi is available in **three languages**, switchable at any time in the app:

| Language | Script |
| --- | --- |
| Darija (Moroccan Arabic) | Arabic script, right to left |
| English | Latin |
| French | Latin |

The interface is translated into all three. The AI coach replies in the language the user chose; its built-in offline answers (used outside the live demo) are in English for now.

## What it does

1. **Training ground.** Trade a fictional market with play money: orders, stop-losses, portfolio limits, profit and loss.
2. **Lessons.** Short investing modules tied to what the user is doing on screen.
3. **AI coach.** Watches screen events, highlights the next button, corrects mistakes, explains trades and nudges an inactive user. It is read-only and has no route to a banking endpoint.
4. **Go real.** After five habits are built on play money, the user can open a CIH account and invest a first small amount (100, 200 or 500 MAD). In this prototype these bank calls are simulated.

## Integration with CIH

The user opens Sahmi from a button in CIH Mobile, which redirects to the Sahmi web app with a single sign-on token, so there is no second login. All CIH calls go through one adapter. In the demo the adapter answers from a mock; with sandbox credentials it calls the CIH Wallet API, with no change to the app.

| Status | What |
| --- | --- |
| Functional | Practice engine, lessons, AI coach, adapter and mock layer, failure simulation |
| Simulated | Client creation, wallet balance, cash-in, operation status |
| Planned | Wallet transfer, payment link, securities orders, live market data |

Full details: [API integration note](docs/API_INTEGRATION_NOTE.md) (architecture, authentication, endpoints, payloads, errors, security, open points).

![Architecture](docs/architecture.png)

## Note on the AI coach

Inside claude.ai the coach answers with Claude. Opened anywhere else (a file, GitHub Pages), it switches automatically to its built-in rules-based answers, shown as "Offline answers". Every other feature works the same.

## Repository

```
index.html                     the app
docs/API_INTEGRATION_NOTE.md   API integration note
docs/architecture.png          architecture diagram
```
