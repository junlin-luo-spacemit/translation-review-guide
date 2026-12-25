# Reviewing a Chinese-to-English translation

Read the English as a developer would. Then use the Chinese to check what the English promises. If there is no translation to review, use the [Chinese review guide](./zh-review-workflow.md) instead.

## 1. Read the English on its own

First establish the review scope: identify the English passage and its Chinese source, and treat the Chinese as the source of truth for what the translation claims. Preserve headings, lists, tables, warnings, examples and all distinct technical details. Do not move content across sections or merge separate blocks without approval.

Can you tell what the component does or what you need to do next? Mark the first phrase that makes you read backwards. If two components could be “it”, repeat the name. If a string of nouns hides an action, look for who does what before rewriting it.

Note what you had to look for: the actor, a condition, the purpose or mechanism of an action, the result, or the order of two steps. In connected prose, each sentence should give the reader a reason for why it follows the previous sentence and prepares for the next. Parallel list items do not need to lead into one another, but they should share the same logical level and have a clear lead-in. Use these observations to guide the edit. Sentence length is not the target; split a sentence only if the relationship becomes easier to follow. Do not add transition words mechanically.

Read whole paragraphs too, not just single sentences. The sentences may each be correct but still feel detached: one fact, then another, with no sign of why they belong together. Identify the paragraph's spine—what it explains, what follows from what—and make that relationship visible through ordering or a connective. Do not invent a causal link the source does not support; if the Chinese itself is disjointed, flag it for the author.

## 1.5 Review paragraph flow and logical coherence

Do not review sentences in isolation. Read each paragraph as a complete explanation and check whether its ideas develop in a clear order.

- **Choose the format:** Use numbered steps for sequential operations and dependencies, bullets for parallel facts at the same level, tables for direct comparisons, and connected prose for cause, purpose, mechanism, and result. Do not force parallel information into continuous prose or present sequential information as an unordered list.
- **Sentence-to-sentence logic:** In connected prose, check whether each sentence naturally follows from the previous one and advances the explanation. Make relevant cause, purpose, mechanism, condition, or result visible. The goal is not to add a transition word to every sentence; if the relationship is unclear, reorder or flag the gap instead.
- **Identify the main point:** Can you summarize what the paragraph explains? Does each sentence contribute to that point?
- **Check sentence roles:** Identify whether each sentence gives context, explains a mechanism, states a condition or result, or adds an example. For lists, check whether the items are parallel and belong at the same information level. Avoid stacking related facts without showing how they fit together.
- **Check the progression:** Choose an order that helps the reader build understanding. For example, introduce components, explain how they work together, then describe the resulting capability. Check that each paragraph also connects naturally to the previous one.
- **Make supported relationships clear:** Express necessary causal, conditional, sequential, contrastive, or explanatory relationships, but do not add transition words mechanically or imply a relationship the source does not establish.
- **Restructure before polishing:** Split or reorganize when multiple ideas compete for attention, and change the format when it hides the relationship between facts. Do not shorten sentences simply to meet a length target. Check coherence at three levels: sentence clarity, paragraph development, and section/document progression.

## 2. Compare each passage with the Chinese

Work through the Chinese in order. Each heading, paragraph, list item, table row, warning and example needs an identifiable English counterpart. Keep lead-ins such as “参数说明：”, parenthetical details, meaningful emphasis and “see also” references. Restore missing material; do not merge or summarize separate blocks without approval. Sentence breaks within a paragraph may change.

- **Conditions and sequence:** Put a prerequisite before the step it governs. Keep exceptions with the right case. “After” tells the reader when; use “because” only if the source gives a cause.
- **Logic between sentences:** If the Chinese states related facts without naming the relationship, reorganize them when the technical meaning remains unambiguous, and add a connective only when the source supports it. If the source order or relationship is genuinely unclear, ask the author or engineering team rather than guessing. A paragraph split into disconnected fragments is not more faithful than a connected one.
- **Actors and results:** Check who requests an operation, who performs it and what the result actually shows. A successful register write does not by itself prove the hardware changed state. Check direction too: reading the hardware clock is not the same as writing to it.
- **Terms and constraints:** Use the project glossary, but don't collapse distinct states such as shutdown and power-off. Preserve requirements, limits and units. If the Chinese leaves a technical question open, ask the author rather than supplying a plausible answer.

For example, “上传会把该资源提交到开发者平台，提交前确认资源内容适合公开。” can read: “Before uploading the resource, check that its contents are suitable for public sharing. Uploading submits the resource to the developer platform.” The explanation puts the check first without changing the execution order. It says what uploading does, but does not promise publication.

### Decide whether to accept a rewrite

Change only what improves clarity, coherence or accuracy; if the English is already clear and accurate, leave it alone. If the Chinese is clear but the English is ambiguous, fix the English. If the Chinese itself is ambiguous, flag the passage for the author instead of resolving it by inference. If resolving it requires knowing how the product behaves, request engineering confirmation rather than changing the claim. For each unresolved issue, identify the relevant passage and state whether it is a source-clarity issue, translation issue or technical question.

- **Did the claim change?** Keep every qualifier and consequence. “Must” is not “should”. A state reported by an interface is not an independent hardware measurement. Do not add behavior that the source does not state.
- **Are similar terms actually equivalent?** Check the glossary and existing English docs. Preserve distinctions such as suspend, resume, shutdown and hardware power-off. If two terms seem to overlap, flag them for engineering review rather than silently choosing one.
- **Is the English natural and still precise?** Replace literal phrasing where it helps the reader. If a smoother phrase loses a technical distinction, keep the precise term and rewrite the words around it.
- **What might a reader infer?** Reject wording that implies a guarantee, dependency or capability the source does not establish. If the existing English is already clear and accurate, leave it alone.

## 3. Check the edited document

Compare the final English with the Chinese in source order. Check that no block was omitted, duplicated or moved under the wrong heading or condition. Then verify the details most easily damaged by editing:

- Check numbers, commands, identifiers and configuration syntax, including case and escaping. Translate explanatory comments without changing the example.
- Follow links to their sections and verify the anchors. For a file in another source tree, identify the repository and give the path within it, not a path on the author's computer. Check vendor and product capitalization without changing case-sensitive identifiers.
- Run `git diff --check` and any relevant project checks. Report what changed, what needs confirmation and what you actually tested. Inspecting a command is not the same as running it on hardware. Claim a complete review only if you checked the whole source.

## Repo-specific configuration

| Setting | Fill in for your project |
|---|---|
| Glossary | Link to the project's term list. |
| Reference documentation | Link to established English docs and writing conventions. |
| Validation commands | List the documentation build or link checker. |
| Notes | Record project-specific conventions. |
