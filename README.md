<img src="assets/header.svg" alt="Soe Yan Naing, full-stack and AI developer in Singapore. Animated flows of two projects: Vouch and the IT Helpdesk Agent." width="100%">

Hi, I'm Yan Naing. 👋 I like building software for moments where a mistake is expensive: money that must move only once, and AI that must not make things up.

I finished my Diploma in IT at Temasek Polytechnic in 2026, and I'm looking for a **software engineering, full-stack or AI role in Singapore**.

[**Portfolio**](https://synaing-dev.vercel.app/) · [**LinkedIn**](https://www.linkedin.com/in/soe-yan-naing-9899a7272)

## What I've been building

### 🤝 [Vouch](https://github.com/SOEYANNAING5101/vouch)

Escrow for deals between strangers. The buyer pays first, and the money stays in escrow until the item is delivered.

- Each payment request has its own key, so a retry can't charge twice
- Database locks stop two people from changing the same deal at once
- Unpaid deals expire, unshipped deals refund the buyer, and nothing waits forever

`React` `Node.js` `Express` `PostgreSQL` `Stripe (test mode)` `Clerk` `Jest`

> **The bug that taught me the most:** I slowed my network down and double-clicked the pay button. It paid twice. That's why every payment now has its own key.

### 🎧 [IT Helpdesk Agent](https://github.com/SOEYANNAING5101/autonomous-it-helpdesk)

Answers IT questions from a support manual. If the manual doesn't have the answer, it drafts a ticket and waits for a person to approve it.

- Scored **4.93 out of 5** for sticking to the manual, across 14 test questions
- Judged correctly whether it could answer in **12 of 14**
- Costs about $0.0002 per message

`Python` `LangGraph` `PostgreSQL + pgvector` `OpenAI API` `Pydantic`

### More projects

- 🎬 **[NextWatch](https://github.com/SOEYANNAING5101/next-watch)** picks a random movie when you can't decide. Built with Next.js, TypeScript and Drizzle.
- 🏠 **[HDB Resale Price](https://github.com/SOEYANNAING5101/MLDP_HDB_SALE)** predicts HDB resale prices from about 19,000 sales. Built with Python, scikit-learn and Streamlit.

## What I work with

- **Frontend:** React, Next.js, TypeScript, Tailwind CSS, TanStack Query
- **Backend:** Node.js, Express, Python, PostgreSQL
- **AI:** RAG, tool calling, LangGraph, OpenAI and Gemini APIs
- **Testing and delivery:** Jest, GitHub Actions, Docker, Vercel

If you're hiring, or just want to talk about any of these, message me on [LinkedIn](https://www.linkedin.com/in/soe-yan-naing-9899a7272).
