# Worked decisions

Use these examples to reason about competing retrieval paths. Adapt the names and depth to the actual brief.

## Automation workflows

- [Instagram campaign approvals](instagram.md) shows how to separate clients, pin an approved video and caption together, and check a scheduled revision after an edit.
- [WhatsApp order support](whatsapp.md) shows when to keep live cases in an external system and use the workspace for routing rules, handoffs and reply drafts.

## Repair workshop · the machine changes owners

A technician searches by serial number. A customer may own multiple units, and a machine can return under a different owner. Keep service history under the machine. Keep contact and billing details in the existing restricted customer system. Check the team's access rules before sharing historical reports with a new owner.

    machines/index.md
    machines/M-042/CONTEXT.md
    machines/M-042/jobs/J-17/CONTEXT.md
    machines/M-042/jobs/J-17/inspection-v2.pdf
    procedures/inspection.md

The machine note links to job IDs. A fresh assistant follows M-042 to J-17. Its note might read “Inspection v2 accepted by the service lead on 12 May. Awaiting the customer's preferred collection date. Next shift should check ticket J-17 before calling.” Link the evidence and the ticket. Add J-18 as a sibling. If the ticket system owns status, retrieve it there and keep only the stable pointer in the note.

## Agency · two clients commission a spring launch

Client access governs the outer boundary. Inside each authorized space, keep a brand guide with version history and campaigns under stable IDs. Both clients can use the same campaign name. A shared procedure can explain export checks without mentioning either client.

    campaigns/C-07/brief.md
    campaigns/C-07/decisions.md
    campaigns/C-07/delivery/v1/
    brand/v3/guide.md

When the brand changes to v4, the old delivery still points to v3 through its decision record. New work can select v4. A cross-client schedule belongs in a separate authorized system if needed.

## Small research question · one decision

A founder choosing between two vendors may need only decision.md and the two dated quotes. Put the comparison, links, owner and next action in that note. Introduce a supplier index only when multiple decisions reuse the same supplier records. A new chat should be able to answer “Why did we pick B?” by reading one note and following the relevant quote.
