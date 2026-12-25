# AI chats / prompt log — Company Search project

Tool used: Muse (AI assistant), 25 Dec 2026.

1. Brief given to the AI: FileSure AI Builder project — a "Company Search"
   page, roughly 3 hours of work, AI tools allowed. Deliverables: live
   page, code, AI chats, short video.
2. Design decisions made with the AI:
   - One self-contained HTML file so it deploys anywhere (GitHub Pages)
     with zero build step.
   - Search by name / CIN / LLPIN with type + status filters, instant
     results as you type.
   - Detail view per company: incorporation date, RoC, registered office,
     capital/contribution, business activity.
   - Annual compliance checklist that switches by entity type
     (LLP: Form 8 + Form 11; company: AOC-4 + MGT-7 + DIR-3 KYC) — this is
     the FileSure-relevant layer: search that leads into compliance.
   - Sample dataset in one array, clearly labelled, structured so an MCA /
     company-data API can replace it without UI changes.
3. The AI generated the code; I reviewed the structure, the sample records
   (including my own LLP, Klinixy LLP, LLPIN ADD-1277) and the checklist
   logic before submission.
