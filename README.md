# ABM: Automatic Business Maker

**A first prototype from Sunset Society, an upcoming tech group in Baltimore.**

> Tech should bring businesses and their communities closer together, not push them further apart.

## Why we are building this

A lot of websites and business tools are too complicated to build if you are not a technical person. Small businesses end up with something generic, something expensive, or nothing at all.

ABM is our answer. A customer tells us what they want in plain words: their ideas, the look they have in mind, and what their business needs. An automated system does the heavy lifting behind the scenes, and our team stays in the loop to make sure the result fits the person it was made for.

The goal is custom-designed tools for real people, built faster, without losing the personal touch.

## What the prototype does today

ABM is at the prototype stage. Version 1 shows the full journey of a project, from first conversation to a tested preview:

1. **Listen.** The customer's needs are captured in a guided intake.
2. **Plan.** The owner reviews the plan and approves it before anything is built.
3. **Build.** The system assembles the product from a tested foundation, with AI shaping it to the customer's brief.
4. **Test.** Every build is checked automatically on desktop and phone screen sizes.
5. **Review.** The owner opens a private preview, then accepts it or asks for changes.
6. **Keep.** Every version is saved, so nothing is lost and any change can be undone.

Version 1 builds one type of product. Widening what it can build is the focus of Version 2.

## It runs on an old laptop

One thing we set out to prove: you do not need expensive equipment to start.

- ABM runs on a budget laptop that we wiped and rebuilt with **Linux**.
- The laptop sits closed and plugged in, working as a small server.
- The owner runs everything from an **iPhone** over a private, encrypted connection.
- The AI model runs in the cloud, so the laptop only has to organize, build, and test.

Our team builds behind the scenes, and the owner stays connected to the people they serve from the phone in their pocket.

**Want to build the same foundation yourself?** Follow our step-by-step guide: [Build your own](docs/BUILD_YOUR_OWN.md).

## Tools we use

| Tool | What we use it for |
|---|---|
| Linux Mint | The operating system on the laptop |
| Node.js | The dashboard and the workflow engine |
| SQLite | Project records and history |
| Docker | A sealed sandbox for testing each build |
| Playwright | Automatic browser tests on desktop and phone sizes |
| Git and GitHub | Saving every version of every project |
| Tailscale | The private link between the laptop and the phone |
| Claude (Anthropic) | The AI model that helps shape each build |
| AWS | Planned hosting for finished products |

## Built with guardrails

Automation only helps if people can trust it. ABM is designed so a person stays in charge:

- **A human approves** the plan and the release. Nothing ships on its own.
- **Spending limits** are checked before the AI is ever called.
- **Working hours** are enforced, and there is a pause button.
- **Tests must pass** before a build can be previewed.
- **Access is private.** The dashboard is not on the open internet.
- **Practice data only.** The prototype uses fictional data.

## Roadmap

**Version 1 (now)**
- Phone-controlled dashboard
- Guided intake with owner approval
- Automated build from a tested foundation
- Automatic desktop and phone testing
- Saved versions, revisions, and review

**Version 2 (next)**
- Project plans and tests written from each customer's intake
- AI that writes and fixes code inside the sandbox
- More product types, starting with a booking app
- Hosting on AWS, so products stay online on their own
- Phone notifications when the owner's decision is needed

The full list is in [ROADMAP.md](ROADMAP.md).

## What is not in this repository

This is a public overview of the project. The source code, the intake questions, and the workflow logic are private while ABM is in development.

## About Sunset Society

Sunset Society is an upcoming tech group in Baltimore building practical technology for local businesses and the communities around them.

Interested in ABM, or want to work with us? Reach out on LinkedIn.
