# Instagram automation · Which Reel can go live?

[All examples](examples.md) · [WhatsApp order support](whatsapp.md)

A fictional agency runs three Instagram accounts. Two clients have a campaign called Monsoon Sale. A designer replaces the music on a Reel after the client approves it. On Monday morning, the scheduler still has the earlier cut queued.

## Ask the skill

> $design-workspace We plan Reels, collect client approvals and schedule Instagram posts. Campaign names repeat across clients. We need to know which exact video and caption were approved and whether a change has reached the scheduler. Design the folders, show a sample approval record and explain how tomorrow's shift picks up the work. Keep this a design exercise.

## How the answers shape the folders

| Discovery question | Example answer | Design decision |
|---|---|---|
| Who can see each brand? | Each client has a separate team. | Start inside one access-controlled client space. Keep other clients out of its index. |
| What repeats? | A campaign has multiple posts. One Reel can have several edits. | Give each post a stable ID. Put revisions under the post. |
| What gets approved? | The video and caption as a pair. | Pin both to a revision in one approval record. |
| Where is the live schedule? | An external scheduling tool. | Keep the job ID locally. Check the live queue before acting. |

## Proposed workspace

This tree shows one fictional client's space. Repeat it inside each client's authorized storage. Enforce access through the storage provider.

    river-shoes/
    ├── AGENTS.md
    ├── brand/
    │   └── voice-v3.md
    ├── workflows/
    │   └── approve-and-schedule.md
    └── campaigns/
        ├── index.md
        └── C-14-monsoon-sale/
            ├── brief.md
            └── posts/
                └── P-07/
                    ├── CONTEXT.md
                    ├── approvals.md
                    ├── v1/
                    │   ├── reel.mp4
                    │   └── caption.md
                    └── v2/
                        ├── reel.mp4
                        └── caption.md

### What goes in the files

**AGENTS.md**

> Find the requested campaign and post in campaigns/index.md. Open the post's CONTEXT.md and follow its links. For scheduling work, read workflows/approve-and-schedule.md. Leave the queue unchanged during reviews.

**campaigns/index.md**

    Monsoon Sale · C-14 · Rain test Reel → C-14-monsoon-sale/posts/P-07/CONTEXT.md

**P-07/CONTEXT.md**

    Account     River Shoes India
    Brief       ../../brief.md
    Voice       ../../../../brand/voice-v3.md
    Candidate   v2/ · replacement music, caption unchanged
    Approval    approvals.md
    Queue       Scheduler job Q-481 · verify current contents in scheduler
    Next        Account lead to check Q-481 for the held cut and request v2 approval

**P-07/approvals.md**

| Decision | Exact assets | Evidence |
|---|---|---|
| Approved | v1/reel.mp4 + v1/caption.md | Client review CR-18 |
| Hold v1 and review replacement | v2/reel.mp4 + v2/caption.md | Music change request CR-19 |

## Try resuming in a fresh chat

> Can P-07 go live today? Check the approved assets and the queue. Report only.

The assistant follows the index to P-07, reads the change request and checks Q-481 if authorized. If it still contains v1, flag the scheduled post for immediate review. The hold supersedes the original approval and v2 still needs a decision. If the queue is unavailable, report its state as unknown. No publishing or queue changes follow from this question.

**After approval.** Append the new decision with the precise pair and evidence. If authorized to reschedule, update the existing job, verify the scheduled revision and time zone, then record the outcome. For an ambiguous timeout, look up Q-481 before retrying. A second post gets P-08 and reuses the campaign brief. Neither post needs a copy of the brand guide.
