---
name: design-workspace
description: Design, audit, or scaffold a folder structure and context files for a real workflow in any industry. Use when a user wants to organize projects, clients, cases, research or recurring operations, or help AI assistants resume work across chats. Covers greenfield and existing workspaces, scoped instructions, templates and migration plans.
---

# Design a workspace around the work

## Understand the problem

Start with the user's outcome and one concrete task they repeat. For an existing workspace, read its instructions and inspect a shallow tree, relevant indexes and a representative work item when permitted. Skip credentials, unrelated clients, large media and generated dependencies. For a new workspace, work directly from the brief. Treat examples as evidence about this user's work.

Trace one item from arrival to delivery. Identify what people ask for by name, what repeats, which facts are shared, what changes independently, who approves or receives an output, and where context gets lost. Find the system that already owns each record. If a CRM, database or other service owns live state, keep a stable reference and explain when to consult it.

Ask only questions whose answers materially change the layout. Prefer a concrete question such as “When a repair comes back, do you look it up by customer, machine serial number or job ticket?” Infer routine choices, label assumptions and continue with a provisional design. Clarify actual access boundaries before placing sensitive records.

## Choose the structure

- Pick a stable primary path from how people find and resume work. Test it against the hardest exception. For two competing paths, compare the common lookup, cross-project reuse and access boundaries, then recommend one. Use links or indexes for secondary lookups.
- Keep mutable status in the record when moving a folder would break references. Split a subfolder only for distinct ownership, lifecycle, access or repeated retrieval. For a one-off job, a single brief and deliverable may suffice.
- Give each shared fact one authoritative home. Link work items to it. Pin a version or preserve a snapshot when an approved output must remain reproducible. Preserve the distinction between a proposal, a decision and a delivery.
- Reuse the team's language and conventions. Prefer short portable paths, stable identifiers and relative links. Keep sensitive names out of public indexes. A folder name cannot enforce permissions. Use appropriate existing storage boundaries and avoid inventing compliance or retention rules.
- Consult [worked examples](references/examples.md) when the right grouping is unclear, several teams share records or the workspace is unusually small.

## Make the next chat useful

For AI-assisted work, show how a fresh assistant finds the right item, reads the minimum context and records a change. Reuse existing entry files. Keep root instructions short. Put detailed procedures in task-specific guides and local state next to the work. Add a second assistant's pointer only when relevant. Never replace existing instructions wholesale.

A useful local note usually gives the goal, current state, latest approved result and evidence, unresolved question, and next action. Omit unused fields. Explain which event updates each record and who does it. Avoid duplicating status across indexes. Link directly to the local note when it owns status. Keep shared rules independent of a single project's decisions.

## Deliver at the requested scope

For a design request, return a compact annotated tree, key assumptions, why the primary grouping fits, and one worked example using plausible fictional IDs. Include a short sample context note and a concrete retrieval path. Leave the filesystem untouched.

For a creation request, scaffold the agreed or clearly implied target. Use additive changes, create only useful folders and populate the navigation, relevant guides and a starter record or repeatable template. Reuse existing files and preserve user edits. Check the resolved destination and avoid traversing symlinks outside it. Keep sample data separate from real work. Add a generator only when recurring setup warrants one.

For an existing workspace, map current paths to proposed destinations, explain collisions and identify inbound links, scripts and integrations that depend on old paths. Keep ambiguous items where they are. A new layout alone does not authorize a migration. When moves are explicitly requested, preserve history, plan rollback, update affected references and verify results. Do not publish or change access as part of organization alone.

## Test before finishing

Walk through three relevant operations using actual paths or a paper walkthrough for a proposal.

1. Resume a specific task in a fresh chat. Name the files opened and show how to identify the latest approved output.
2. Record a change and locate it from another entry point without creating competing versions of the truth.
3. Add a second similar item. Check that shared context remains shared and private details cannot leak through shared notes. For a one-off, test handoff instead.

If files were created, check local links, inspect the resulting tree, confirm existing work was preserved and test any generator twice in a disposable directory. Report what was created, what remains proposed, and any unverified permissions or references. Keep the answer proportional to the user's workflow.
