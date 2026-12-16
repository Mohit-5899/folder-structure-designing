# WhatsApp automation · One order, two support issues

[All examples](examples.md) · [Instagram approvals](instagram.md)

A fictional online store takes order questions over WhatsApp. A customer asks about a late parcel, then sends a photo of a damaged product after delivery. The morning agent closed the delivery ticket. An automated reply now risks telling the customer that everything is resolved.

## Ask the skill

> $design-workspace Our WhatsApp support team works in shifts. Customers can have several orders, and one order can have multiple issues. We use a help desk and an order system. Design a workspace that helps agents resume a case and prepare a reply without copying chats or customer details into Git. Show how to handle duplicate events and human escalation. Do not send messages.

## How the answers shape the folders

| Question | Example answer | Decision |
|---|---|---|
| How does a shift find work? | By assigned help desk ticket. | Use the ticket as the unit of work. Phone numbers change and can expose personal information. |
| Can two cases share an order? | Delivery and damage claims can overlap. | Link separate tickets to one order in the help desk. |
| Who owns the current truth? | Help desk owns messages and case status. Order system owns delivery and refund status. | Keep reusable policies and templates in the repo. Put the live handoff on the ticket. |
| What needs human review? | This store requires a reviewer for damage claims. | Route that branch to a named queue. Keep the rule in one policy file. |

## Proposed workspace

    store-support/
    ├── AGENTS.md
    ├── systems.md
    ├── workflows/
    │   ├── incoming-message.md
    │   └── shift-handoff.md
    ├── policies/
    │   └── damaged-orders.md
    ├── replies/
    │   ├── delivery-update.en.md
    │   └── damage-received.en.md
    ├── templates/
    │   └── handoff.md
    └── tests/
        ├── duplicate-event.json
        └── same-order-two-issues.json

The two test fixtures contain synthetic IDs only. The template is reusable. Its completed instances stay in the restricted help desk. The repository can stay small even as the store handles thousands of tickets.

### Sample entry file · AGENTS.md

> Read systems.md to locate the authorized ticket and order records. Select the workflow for the request. Check the issue on the current ticket before choosing a reply. Keep customer photos, phone numbers, message bodies and credentials in their authorized systems.

### Sample handoff · completed on fictional ticket T-502

    Order reference    O-81
    Related ticket     T-501 · delivery enquiry only
    Issue              Damaged item
    Evidence           Attachment A-9 on this ticket
    Last action        Routed to the claims queue
    Next action        Claims reviewer to assess the photo before offering a remedy
    Reply history      Check the help desk thread before drafting a follow-up

## Trace an incoming message

1. The authorized integration resolves the conversation and order. If several orders match, ask which one the customer means before discussing details.
2. Check the incoming event ID in the integration's durable processing history. A repeated delivery of an already completed event should produce no new reply or case. If the outcome is uncertain, reconcile with the help desk first.
3. The message reports damage. Open or locate T-502 for O-81. Keep T-501 closed if its delivery issue is resolved. Refer to policies/damaged-orders.md and assign a reviewer.
4. Prepare a draft from replies/damage-received.en.md. For example, “Thanks for sending the photo. Our claims team will review it here. You won't need to send it again.” Use this only once the attachment and routing are confirmed. Sending requires separate authorization and the applicable messaging rules.
5. Save the handoff on T-502. If a reply was authorized and sent, retain its provider message ID in the support system. Keep the template unchanged.

## Try resuming in a fresh chat

> The customer says we closed their complaint. What is still open on O-81? Draft a response for review.

The assistant checks both tickets and confirms the current order state. The delivery enquiry is complete. The damage claim still awaits review in this scenario. If the help desk is unavailable, the assistant should identify what it cannot confirm. A reply template cannot establish whether a refund was issued.

**Test the design.** Replay the same synthetic event twice and expect one case and at most one authorized acknowledgement. Send a distinct damage report for an order with a closed delivery ticket and expect a separate issue. These are acceptance scenarios for a future integration. This example contains no running bot.
