# Reviewing a Chinese-to-English translation

Read the English as a developer would. Then use the Chinese to check what the English promises. If there is no translation to review, use the [Chinese review guide](./zh-review-workflow.md) instead.

## 1. Read the English on its own

Can you tell what the component does or what you need to do next? Mark the first phrase that makes you read backwards. If two components could be “it”, repeat the name. If a string of nouns hides an action, look for who does what before rewriting it.

## 2. Compare each passage with the Chinese

Work through the Chinese in order. Each heading, paragraph, list item, table row, warning and example needs an identifiable English counterpart. Keep lead-ins such as “参数说明：”, parenthetical details, meaningful emphasis and “see also” references. Restore missing material; do not merge or summarize separate blocks without approval. Sentence breaks within a paragraph may change.

- **Conditions and sequence:** Put a prerequisite before the step it governs. Keep exceptions with the right case. “After” tells the reader when; use “because” only if the source gives a cause.
- **Actors and results:** Check who requests an operation, who performs it and what the result actually shows. A successful register write does not by itself prove the hardware changed state. Check direction too: reading the hardware clock is not the same as writing to it.
- **Terms and constraints:** Use the project glossary, but don't collapse distinct states such as shutdown and power-off. Preserve requirements, limits and units. If the Chinese leaves a technical question open, ask the author rather than supplying a plausible answer.

For example, “上传会把该资源提交到开发者平台，提交前确认资源内容适合公开。” can read: “Before uploading the resource to the developer platform, check that its contents are suitable for public sharing.” The reader sees the check first. The English does not imply that uploading publishes the resource.

When reviewing a suggested rewrite, check it against the surrounding passage:

- **Did the claim change?** Keep every qualifier and consequence. “Must” is not “should”. A state reported by an interface is not an independent hardware measurement. Do not add behavior that the source does not state.
- **Are similar terms actually equivalent?** Check the glossary and existing English docs. Preserve distinctions such as suspend, resume, shutdown and hardware power-off. If two terms seem to overlap, flag them for engineering review rather than silently choosing one.
- **Is the English natural and still precise?** Replace literal phrasing where it helps the reader. If a smoother phrase loses a technical distinction, keep the precise term and rewrite the words around it.

## 3. Check the edited document

Compare every block with the source once more. Keep edits that make the English clearer without changing the facts; leave already clear passages alone.

- Check numbers, commands, identifiers and configuration syntax, including case and escaping. Translate explanatory comments without changing the example.
- Follow links to their sections and verify the anchors. For a file in another source tree, identify the repository and give the path within it, not a path on the author's computer. Check vendor and product capitalization without changing case-sensitive identifiers.
- Run `git diff --check` and any relevant project checks. Report what changed, what needs confirmation and what you actually tested. Inspecting a command is not the same as running it on hardware. Claim a complete review only if you checked the whole source.

## Repo-specific configuration

| Setting | Fill in for your project |
|---|---|
| Glossary | Link to the project's term list. |
| Validation commands | List the documentation build or link checker. |
| Notes | Record project-specific conventions. |
