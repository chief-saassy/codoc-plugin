# Codoc format reference

Read this when `SKILL.md` doesn't settle a question about the text you were given.

Contents, in order. Search for the heading to jump to one:

- Agent Markdown
- Not in Codoc: line breaks
- Block quotes
- Links in comments
- Changing text that already carries suggestions
- Whole-block replacement
- Images
- Code blocks
- Mermaid diagrams
- Page breaks
- Structure attributes
- Numbering
- `open_review` result
- `submit_review` result
- A new document's Markdown
- `create_document` result
- Label results
- `read_document` result

## Agent Markdown

Standard Markdown (a strict subset of Pandoc's `commonmark_x`), one sentence per line, plus:

| you see | it is | you may |
|---|---|---|
| `## Fees {#fees}`, `{#late}` alone on a line, `- {#b}` | a block's name. A block without one shows none | use it as `block`, `window` and in `[](#fees){.live}` |
| `<!-- 1.1 -->`, `<!-- (b), cited as 1.1(b) -->` | a computed number, and for a list item how to cite it | quote it to people; it is ignored on write |
| `[](#fees){.live} <!-- section 1.1 -->` | a live reference: it shows the number, or a title or first words | write `[](#fees){.live}`; the number follows. Exports write "(see Rollout)" for a heading with no number |
| `[the fees](#fees)` | a link in its own words to a block here. It warns if the block goes | write it. `[](#fees)` is refused |
| `[new]{.insertion #__s13 author="sam/claude"}` | suggested insertion | copy as is |
| `[old]{.deletion #__s14 author="adrian"}` | suggested deletion | copy as is |
| `[old]{.deletion #__s12 author="adrian"}[new]{.insertion suggestion="__s12" author="adrian"}` | suggested replacement | copy as is |
| `[60]{.deletion #__s16 author="sam/claude" of="__s12"}` | a deletion of text `__s12` proposed | copy as is |
| `[]{.insertion #__s3 author="adrian"}`, `[]{.deletion …}` on its own line | the whole block below is proposed, or proposed for removal | copy as is |
| `[]{.comment-start #__c7}`, `[]{.comment-end #__c7}` | where thread `__c7` is anchored | copy as is; can't be moved over words you keep, only round words you reword |
| `[]{.comment #__c8}` on its own line | a thread on the whole block below | copy as is, once, above that block's text, however much of the text you rewrite. It can't go above a block your edit adds, or stay on a block you make another kind (a paragraph into a heading): both are new blocks |
| `<!-- __c7 @adrian 2026-10-24: … -->` | one comment, read-only | ignored on write; use a `reply` item |
| `[words](https://…)`, `[words](codoc:abc#fees)`, `[words](codoc:abc?thread=c14)` | a link; `codoc:{docId}` is another Codoc document, `codoc:{docId}#label` a section of it, `?thread=c14` or `?suggestion=s3` a comment or suggestion in it. A full Codoc address you write (`https://codoc.sassysaas.cc/d/{docId}#label`, `…?thread=c14`) is read as this form | keep it as it is; a bad address is refused with `invalid_link` |
| `[words](#fees){highlight="…" block="…"}`, `[words](#fees){border}` | a highlight link. Only in a comment or reply: in text it is refused with `highlight_in_text` | write it in comments (*Links in comments* below) |
| `[words][label]`, `[words][]`, `[words]`, with `[label]: https://…` on a line of its own in the same text | a reference link, read as `[words](https://…)`; the definition line gives no block, and labels ignore case | write one when it reads better, with its definition in the same edit, after a blank line. You read it back as `[words](https://…)`. Brackets with no definition stay words |
| `` `RELEASE_VERSION` ``, ``` `` a ` b `` ``` | inline code: a file path, a name, a command | write it with backticks, as in any Markdown. Inside, nothing is formatting and backslashes are text, except `\|` in a table |
| `\newpage` alone on a line, a blank line either side | a page break: what follows starts a new page in the exports. The app shows a dashed line | write or delete the line; *Page breaks* below |
| `\*`, `\{`, `\$`, `` \` `` | a backslash escape: plain text, never markup | copy it in `old`; don't add one in your own `new` |

A span's `author` reads `user`, then `/client` for anything but the web editor, and `hat="security"` if it has one. Decided suggestions and resolved threads aren't shown; `thread(doc, thread)` has their history. In tool results ids are spelled `__c7` and `__s12`; in tool parameters `c7` and `__c7` both work. Each comment and suggestion also has a `url`, which is what you give a person.

Only this format is read. The older forms (`{#sec:x}`, `@sec:x`, `block: "sec:x"`, `thread: "c7"`, CriticMarkup) are refused with `outdated_plugin`.

### Not in Codoc: line breaks

- **A line break inside a paragraph.** A paragraph, a list item's text and a table cell are each one run of text. A single newline joins the lines with a space, as in any Markdown: that is how one sentence per line stays one paragraph. A hard break, a backslash or two spaces at a line's end, is refused in an edit with `unsupported_syntax`, and joined with a space by `create_document` (`line_break_joined`). For lines of their own, such as an address or a sign-off, write each line as its own paragraph, with a blank line between them.

## Limits to plan around

- **A block's name is retired with it.** Once a block with `{#fees}` has been deleted, no later edit can give `fees` to another block: it is refused. Give the new block another name. Only within one call in edit mode can a new block take the name of one that call deletes, and then it takes that block's place.
- **Delete nested list items before their parent.** Deleting a list item whose nested items stay is refused when they would be left more than one level deeper than the item above them. Delete or outdent the nested items first, in an earlier edit of the same call or in the same edit as the parent.
- **Two new sections that link to each other go in one edit.** Edits apply in order, so in separate edits the first one's link to a section only the second adds is refused. Write both sections in the same `new`, or add them first and put the links in later edits.

## Block quotes

A block quote is Markdown's: `> ` before every line of each block in it. Any block can be quoted: paragraphs, headings, lists, tick boxes, code, diagrams, charts, tables, images and page breaks. In the app a quote is indented behind a rule down its left side.

```markdown
Before the quote.

> {#their-claim}
> The supplier shall deliver within 30 days.
>
> - on time
> - in full
>
> > A quote inside the quote.

After it.
```

- **Every line of the block gets its `> `**, including its `{#name}` line, its review lines (`[]{.comment …}`, `[]{.insertion …}`) and thread lines. Blocks in one quote are joined by a line holding only `>`, a quote inside a quote is `> > `, and a blank line ends the quote. Codoc keeps up to six quotes deep.
- **Keep the `> ` when you edit words in a quote.** `old` and `new` are matched on the Markdown, so quote a few words from inside the line, or copy the `> ` with them. Removing a block's `> ` takes it out of the quote; adding `> ` puts it in.
- **Quoting or unquoting an existing block is structure**, like a heading's level: refused in suggest mode with `structural_not_suggestible`. A new block in a quote can be suggested like any new block.
- **Headings in a quote are someone else's text:** they take no number, aren't in the outline and don't count. A reference to one shows its title. A list in a quote counts by itself, and a quote ends a list outside it.
- **A page break in a quote** is `> \newpage` at the quote's margin; it breaks the page in the exports and the quote carries on after it.
- Lines read as CommonMark reads them: a line without its `>` straight after quoted text (a lazy line) carries on that paragraph, and `>` with no space after it counts. `read_document` always writes the full form.

## Links in comments

A comment or reply shows no Markdown but links and inline code. Text in backticks is code, as in Markdown (a run of backticks closes at the next run as long), and is never read as a link, a bare address or a highlight link. `\[` is a `[` that starts no link, `\\` a backslash and `` \` `` a backtick; any other backslash stays as written. So `` `[words](#label)` `` or `\[words](#label)` shows the syntax itself. `[words](#label)` is a place in this document, `[words](codoc:{docId})`, `(codoc:{docId}#label)` and `(codoc:{docId}?thread=c14)` are as in text, `[words](https://…)` goes out, a bare `https://` address is a link to itself, and `[words]($e1)` cites an earlier item in the batch. A Codoc address is read as its `codoc:` form. A place in this document goes by `#label` only: its `codoc:` or web address is refused `invalid_link`. A `#label`, comment or suggestion of this document that isn't there is refused `unknown_ref`.

A highlight link adds `{…}` straight after the `)`, with no space: `[words](place){highlight="…" block="…" highlight="…"}`, `[words](#label){border}`, or both: `{border highlight="…"}`.

- `place` is `#label` in this document, or `codoc:{docId}#label` or `codoc:{docId}` in another, never a comment, a suggestion or a web address.
- Each `highlight="…"` starts a passage: its words as they read on the page, with no Markdown. A `block="…"` straight after it names the block whose section holds it; a `block` anywhere else is refused. These are `show`'s `quote` and `block`.
- A passage with a `block` is looked for only in that section; one without, in the place's section first and then the whole document. The first match counts.
- `border`, once and with no value, puts a border round the place (a heading's goes round its section's body, below the heading), as `show`'s `border` does. It needs a place: `#label` or `codoc:{docId}#label`, not `codoc:{docId}` alone.
- At least one passage or `border`. Up to 10 passages, none blank. Inside a value, `\"` is a quote and `\\` a backslash.
- Each passage in this document must be in the text as it stands after the earlier items of the batch, pending suggestions' text included, or the item fails `highlight_not_found`, listing the missing ones. Passages in another document are looked for only when the link is followed. A `{…}` that says `highlight=` or `border` and breaks these rules is refused `invalid_link`, with why.

## Changing text that already carries suggestions

Change someone else's proposed text and you make your own suggestion on top of theirs. Say `[30]{.deletion #__s12 author="adrian"}[60]{.insertion suggestion="__s12" author="adrian"}` should be 45:

```json
{"edit":{"block":"fees-due","old":"[60]","new":"[45]"}}
```

The result reads `[30]{.deletion #__s12 author="adrian"}[60]{.deletion #__s16 author="sam/claude" of="__s12"}[45]{.insertion #__s16 author="sam/claude"}`. Changing your own proposed text amends it. Deleting your own proposed text removes it.

One edit that changes someone's proposed text and plain text as well is still one suggestion: it depends on theirs as a whole, so rejecting theirs rejects all of it. To keep the plain change independent, send it as its own edit. One suggestion can show several marked spans with the same id.

## Whole-block replacement

`{"edit":{"block":"fees","text":"…"}}` replaces the block. On a heading or a list item, text holding just that line (`# New title {#fees}`) replaces the heading or item alone: the blocks under it stay. Text holding the heading and what is under it, as `blocks` shows a section, replaces the section. Send it as you read it, with every span and marker intact, and with your changes as plain text. A rewrite that leaves a comment's markers out and rewords its words puts the comment on the whole block. It is refused if anyone else changed the block since you read it. Deleting a paragraph may take its thread lines with it; those threads become orphaned.

## Images

An image is a line `![alt text](codoc-image:sha256-…)` with its caption on the lines after it, up to a blank line. To add one, send it to a link first (`files-and-assets.md`), or without a shell call `upload_image(doc, data)` (base64 of the file, or the text of an SVG with `encoding: "utf8"`), then put the `markdown` line it returns, followed by a caption, in an edit, with a blank line before and after. Uploading the same bytes again gives the same `src`. The caption is text like any other; changing the alt text or the picture is a direct edit, refused in suggest mode. A `src` that was never uploaded is refused.

## Code blocks

A fenced block with its language, ```` ```ts ````, is shown as code with line numbers. Change the language on the fence line, in edit mode.

A list item holds only its words: a code block or a table can't sit inside one. Put it after the item, at the margin with no spaces before it. Indented under an item, an edit refuses it (`block_in_list_item`).

## Mermaid diagrams

A ```` ```mermaid ```` fence is drawn as a diagram. Codoc parses every diagram an edit, a suggestion or `create_document` adds or changes, and refuses one that doesn't parse (`invalid_diagram`), so the owner never opens a document to a parse error. Diagrams you don't touch are never held against you, even broken ones.

- **No `;` in message, note or label text.** Mermaid reads `;` as the end of a statement, even after `:` in `A->>B: text`. Write a comma, or `#59;` if you need the semicolon itself.
- **Quote labels with special characters:** `A["Read (cached); retry"]`, not `A[Read (cached); retry]`: parentheses, brackets, braces or `;` in an unquoted flowchart label break it.
- Start with the diagram type on its own line (`flowchart TD`, `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`, `erDiagram`, `gantt`, `pie`, `mindmap`, `timeline`, …).
- **Top to bottom is preferred:** write `flowchart TD`, not `flowchart LR`, and the same for other diagrams with a direction. A wide diagram shrinks to fit the page until it can't be read, on a tablet or phone most of all.
- **Title a diagram in the text, not inside it:** a short line just above or below the fence, such as a bold one-line `**Figure: Sign-in after the move**` or a sentence introducing it. No `title` front matter, `title` lines or title nodes in the diagram. A title in the text reads, searches and exports like the rest of the document, people can comment on it, and the diagram stays smaller.
- A refusal names the diagram, the line (counted in the fence, from 1) and Mermaid's message; for an edit they are also in `details: {block, line, message}`. Fix that line and send the edit again. The rest of the batch still applies.
- A diagram already in the document that doesn't parse (someone wrote it in the app, or it predates the check) is a warning, `{block, kind: "invalid-diagram", line, error, message}`, in `open_review` and `read_document`. Don't fix it unless it is yours or the user asks; tell them.


A ```` ```vega-lite ```` fence is a chart: the **charts** skill has its rules and tested examples.

## Page breaks

A page break is a line holding only `\newpage`, at the margin (or a quote's margin, `> \newpage`), with a blank line above and below, between two blocks. In the app it is a dashed line labelled *Page break*. Pages exist only in the exports: in the PDF, Word and the Google Doc what follows starts a new page, and a short page that stands alone (a cover, a divider, a chart alone) is set in the middle of its page. Codoc Markdown (`md-source`) writes `\newpage`; portable Markdown leaves breaks out.

- **Only where it is asked for.** Add one where the person asked for it, or where the document's kind clearly needs one: after a cover, before each schedule, before a signature page. Never lay out pages by guessing where they will end.
- **In a list** it sits at the margin between two items, and the list carries on below it: the next item keeps counting and keeps its depth, with no `{.continue}`. To start a new list after a break instead, give its first item `{start=1}`. `read_document` writes whichever is true.
- **Anywhere else it is refused** with `misplaced_page_break`, which names the line: inside a paragraph, in a list item's indented text, in a table, or without a blank line on each side.
- **In a code fence** it is code, as any text there is.
- **It takes no name:** nothing refers to a page break, so `{#name}` above one is refused (`misplaced_id`). `{when="…"}` above one puts it in a template's Choice part, as for any block.
- To remove one, delete its line. In suggest mode adding or removing one is a suggestion, as in the app.
- To show the word itself in text, write `\\newpage`.

## Structure attributes

Attributes go at the end of a heading line, on a list item's first line, and alone on the line directly above any other block. A new block needs a name only if something will refer to it: lowercase, unique, descriptive, and never starting `__`.

| attribute | on | meaning |
|---|---|---|
| `#label` | any block | its name |
| `.numbered`, `.unnumbered` | heading | number this heading or not, whatever the document's default |
| `numbering="schedule"` | heading | starts a series: "Schedule 1 — Services" |
| `.empty` | untitled heading | the number stands alone; what follows starts below it |
| `start=3` | numbered heading | this heading counts from 3: it reads 3, the next at its level 4, and the levels inside it count as usual under it. `start=1` restarts the numbering here |
| `format="(a)"` | item | this list's look from here. `(a)`, `a.`, `A`, `(i)`, `i`, `I`, `1.`, `(1)`, `01`, `bullet` |
| `start=3` | item | the list starts at 3 |
| `.continue` | item | carry on from the previous list, instead of restarting |

An item with `start=` or `.continue`, or a `format=` that changes the list's look, starts a new list, and a new question in a choice or decision list. Two lists with nothing between them read as one, as in Markdown, so to start a separate one give its first item `{start=1}`: `- [ ] {start=1 .decision}`, `1. ( ) {start=1}`. `create_document` does this for you where options, or the decision mark, start or stop; an edit is refused (`mixed_choice`, `mixed_decision`) until you write it.
| `depth=2` | paragraph | the list depth its text lines up with, where indentation can't say |
| `.empty` | alone, then a blank line | an empty paragraph: `{.empty}`, or `{#x .empty}` to name it |
| `.decision` | item with a box or option | the list is a question for the reader, on every item of it |

A list item can have a tick box: `- [ ] the text`, ticked `- [x] the text`, and `1. [ ] the text` on a numbered item. The box goes straight after the marker and before any attributes: `1. [ ] {#pay format="(a)"}`. Text that starts with brackets is escaped, `\[ ]`, so it stays words. Ticking and unticking are edits, never suggestions.

A list can be a choice list, whose items are options to pick one from: `- ( ) the text`, picked `- (x) the text`, `1. ( ) {#pay}` on a numbered item, in the box's place. Every item at the list's level is an option, or none is (`mixed_choice`), and at most one is `(x)` (`two_picks`); items nested under an option are its own, not options. Picking is an edit, as ticking is: in suggest mode a suggestion may add a `( )` option, or a whole new choice list, but never `(x)`, and turning an existing list into a choice list or back can't be suggested. Text that starts with `( )` is escaped, `\( )`, so it stays words.

A list of boxes or options that asks the reader to decide carries the decision mark, `{.decision}`, after the box or option on every item of the list, sharing the braces with a name: `- [ ] {.decision}`, `- ( ) {#cap .decision}`. The words go on the next line. Every item carries it or none does, and only boxes and options can (`mixed_decision`). A suggestion may add a marked list, or a marked item to one, but can't mark or unmark a list that is there. Markdown exported for elsewhere (portable Markdown, Word, Google Docs) drops the mark; Codoc's source Markdown keeps it.

An image's caption is the lines after it, up to a blank line, and its name goes on the line above.

In this example, "This includes…" continues (a), and "pay the Fees" starts a new list:

```markdown
# Obligations <!-- 3 --> {#obligations}

## <!-- 3.1 --> {#duty}
The Supplier owes these duties.

The Supplier shall:

1. {#skill-care format="(a)"}
   provide the Services with reasonable skill and care; <!-- (a), cited as 3.1(a) -->

   This includes keeping its staff trained.

   1. {format="(i)"}
      by annual courses; <!-- (i), cited as 3.1(a)(i) -->

1. comply with the Customer's policies. <!-- (b), cited as 3.1(b) -->

The Customer shall:

1. {#pay format="(a)"}
   pay the Fees; <!-- (a), cited as 3.1(a) -->
```

Writing `{#pay format="(a)" .continue}` would make that (c).

Comments carry no meaning. `<!-- empty -->` is not how to say a number stands alone, and `<!-- 7 -->` doesn't set a number.

## Numbering

A document on the defaults shows no block. Otherwise `read_document` opens with one, which you change with an ordinary edit in edit mode (in suggest mode it is refused; leave a comment). To add one, set `old` to the document's first line and `new` to the block plus that line:

```yaml
---
numbering:
  headings:
    - {format: "1", after: "."}
    - {format: "1", parents: true}
  lists:
    - {format: "a", before: "(", after: ")"}
  series:
    schedule: {prefix: "Schedule"}
---
```

`headings` turns heading numbers on and gives each level's look (add `numbered: false` to give levels with numbers off). A level's `format` is `1`, `01`, `I`, `i`, `A`, `a` or `none`; `parents: true` shows the numbers above it, joined by `separator` (default `.`). `lists` applies to the whole document, and a single list can still override it; its formats add `bullet`. Levels past the last go on as the last.

With no `lists`, a new document's list under a numbered heading counts `(a)`, `(i)`, `(A)` by depth, and one under an unnumbered heading or none counts `1.`, `a.`, `i.`. An older document's block says what it has. Never rely on this when you cite a number: the numbers come from the comments.

A new block whose text starts with a typed number, such as `(a) `, `5.1 ` or `2. `, is refused with `typed_number`, and so is a marker other than `1.`. A plain number and a word is a sentence: `210 calls` is fine.

## `open_review` result

`review`, `version`, `format_version`, `role` (the user's: `owner`, `editor`, `suggester` or `viewer`), `owner` (whose document it is), `handoff?`, `mine: {open_threads, pending_suggestions, urls}`, `blocks: {ref: markdown}`, `working: [{by, since, lastSeen, stale}]`, `warnings`, and:

```
agenda.replies   [{thread, url, block, quote, new: [comment], needs_reply}]
agenda.threads   [{thread, url, block, quote, by, body, for_you}]
agenda.decided   [{suggestion, url, decision, by, was}]
agenda.edited    [{block, by, diff, protect: [string]}]
agenda.resolved  [{thread, url, by}]
```

The agenda covers what is new since your last clean submit; a partial failure brings the same agenda back. `mine` comes from current state.

## `submit_review` result

`version`, `results: [{key?, index, status, created?, urls?, reason?, code?, block_now?, details?, note?}]`, `changed: {ref: markdown}` (with `numbering` when the numbering block changed), `also_changed?: {ref: markdown}`, `also_changed_since?`, `warnings`, `notes?`.

Use `changed` and `also_changed` as your current text. `warnings` lists problems your change introduced, such as a dangling reference (`dangling-ref`), a diagram that doesn't parse (`invalid-diagram`), a list that reads like a question with no decision mark (`unmarked_decision`: add `{.decision}` to each item, as `( )` options when one is to be picked, or reword a to-do list), a marked list of boxes that reads like a pick (`boxes_for_a_pick`: make it a choice list, `- ( ) {.decision}`), or a number the document shows typed as words, such as "Section 4.1" (`number_in_words`, whose `message` says which `[](#label){.live}` to write, or `[words](#label)` in a comment); the change still applied, so fix them yourself, in this round or the next. The `warnings` of `open_review` and `read_document` are every current problem, `{block, kind, target?, line?, error?, message}`: tell the user about those you didn't cause, and leave them unless asked. Common failure codes:

| code | do |
|---|---|
| `old_not_found` | Read `block_now`. If the reason says the text is in another block, name that one. If someone changed the text, redo your edit on it and keep their words. |
| `old_ambiguous` | Add surrounding words. |
| `markup_altered` | You changed a suggestion span or a comment marker, or put a `[]{.comment #__c8}` line above a block other than its own. Copy them as they are, or choose an `old` that avoids them. The message names the line and the text it is above. Only that edit fails: the others to the same block still apply. |
| `invalid_link` | Use an `http`, `https` or `mailto` address, `codoc:{docId}` / `codoc:{docId}#label` for another Codoc document, or `#label` here: never this document's own `codoc:` or web address. For a block here, `[](#label){.live}` shows its number and `[words](#label)` is a link: a plain `[](#label)` is neither. |
| `unknown_ref` | A `#label`, comment or suggestion your link names isn't in this document. Take labels from the text, and a comment's or suggestion's address from its `url`; the message names the nearest labels. |
| `highlight_not_found` | A highlight link's passage isn't in the document; the message lists them. Quote the words as they read on the page, with no Markdown, and if you name a `block`, name the one whose section holds them. |
| `highlight_in_text` | A highlight link is only for a comment or reply. In the text link the place with `[words](#label)`, and put the highlight link in a comment. |
| `invalid_diagram` | A Mermaid diagram you wrote doesn't parse: fix the line in `details` (often a `;` in message text) and resend. See *Mermaid diagrams*. |
| `typed_number` | Write `1. ` for a list item, or an untitled heading line. |
| `outdated_plugin` | The server expects a newer plugin than this skill. Tell the user to update the plugin, as the error says, and stop; don't work around it. |
| `misplaced_id` | A `{#…}` is where no id can go, and would show as text. Put it alone on the line directly above the block, on a list item's first line, or at the end of a heading. If your `old` stopped just before a heading's id, include the id in `old` and `new`. To show it as words, write `\{#`. |
| `misplaced_page_break` | A `\newpage` is inside a paragraph, a list item's text or a table, or has no blank line above or below it. Put it alone on its line, at the margin, with a blank line on each side; in a list, at the margin between two items. See *Page breaks*. |
| `unsupported_syntax` | Your text has Markdown Codoc has no form for, which the message names with its line: a backslash or two spaces at a line's end is a line break, and Codoc has none inside a paragraph. Write the lines as separate paragraphs, with a blank line between them. See *Not in Codoc*. |
| `block_in_list_item` | A code block or a table is indented under a list item. Put it after the item, at the margin with no spaces before it. |
| `no_change` | The edit asked for a change and nothing could be written: most often a list item's words sent whole without its `- ` or `1. `, which keeps it. To make an item normal text, use `old` and `new` on its first line: `{ block, old: "- its words", new: "its words" }`. A block sent exactly as it reads is `applied` and writes nothing. |
| `misplaced_attributes` | A `{…}` line has nothing under it to describe, and would show as text. Put it directly above its block, or on a list item's first line. To delete a block, send its `block` with `text: ""`. |
| `structural_not_suggestible` | Comment instead, or ask the user for direct edits. |
| `tick_in_suggestion` | A suggestion can add a box, `[ ]`, or an option, `( )`, but not tick or pick it. Write `[ ]` or `( )`; the reader decides. |
| `tick_on_proposed` | That item is proposed by a pending suggestion, so its box or option can't change in an edit. Leave it until the suggestion is accepted. |
| `two_picks` | A choice list has at most one `(x)`. Move the pick, `(x)` to `( )` and another `( )` to `(x)`, in one edit; nothing was written. |
| `mixed_choice` | Every item of a choice list is an option, `( )` or `(x)`: a list can't mix them with `[ ]` boxes or bare items. Write the list you mean; to start a separate list right after another, give its first item `{start=1}`. Nothing was written. |
| `mixed_decision` | `{.decision}` goes on every item of a list of boxes or options, or on none, and never on an item with no box. An Approve box straight after another list is in that list unless its first item starts a new one: `- [ ] {start=1 .decision}`. Nothing was written. |
| `unread_comments` | Read the new comments before resolving. |
| `review_closed` | `open_review`, then resubmit. |
| `core_interrupted` | The call was cut off, as when Codoc restarts for a release. Send the same call again after a few seconds; nothing is done twice. A transport error such as a reset connection means the same. |
| `core_unavailable` | Codoc's service isn't connected. Tell the user; retrying won't help. |

## A new document's Markdown

`create_document`'s `markdown` is read the same way, with every block new, so it holds only plain content:

- headings, paragraphs, lists (`1.` and `-`), tables, fenced code (including ```` ```mermaid ````), block quotes (`> `), inline code, links, and images already uploaded;
- headings from `#`: the title is not in the text, so the top-level sections are heading 1 and their subsections heading 2, 3 and so on;
- `{#label}` on any block you will refer to, each label once; headings get one from their words if they have none (`cidr-ledger`, then `-2`, `-3`); `[](#label){.live}` and `[words](#label)` only to a block in the same text;
- the numbering block of a `md-source` export, if you start from one, is kept.

Markdown written elsewhere is turned into this first, and every change is listed in the result's `report`:

| written | becomes | `change` |
|---|---|---|
| `# Same as the title` at the very start | dropped | `title_dropped` |
| sections all `##` or deeper | moved up so the top level is `#` | `headings_promoted` |
| a heading without `{#…}` | labelled from its words | `label_assigned` |
| `## 2. Scope`, `### 4.1 Fees` | `Scope`, `Fees`: numbers are computed | `heading_number_removed` |
| `[w](../a.md)` with `base_url` | `[w](https://…/a.md)` | `link_resolved` |
| `[w](../a.md)` without `base_url`, or a scheme other than http, https, mailto | `w` | `link_kept_as_text` |
| `[w](#a-heading)` | a link in those words to that heading | `anchor_to_link` |
| `[w](#nothing-here)` | `w` | `anchor_kept_as_text` |
| `![alt](picture.png)` | a link to it (upload it to show it) | `image_kept_as_link` |
| two spaces, `\` or `<br>` at a line's end | a space: a paragraph is one run of text (*Not in Codoc*) | `line_break_joined` |
| block quotes, nested ones too | kept, with everything in them (*Block quotes*); more than six deep is kept at six | `kept_as_text` only past six |
| a code block or a table indented under a list item | the same block after the item, at the margin | `moved_out_of_list` |
| footnotes, task boxes, raw HTML | kept as text | `kept_as_text` |
| `{#…}` where no id can go | kept as text. In a draft of your own this is a mistake: fix it with an edit | `kept_as_text` |
| `[]{#x}` at the start of a paragraph | the paragraph named `x` | none |
| HTML comments, `---` rules, YAML front matter | dropped | `dropped` |
| `\newpage` or `\pagebreak` alone on a line | a page break, kept | none |

Also, without a report entry because nothing a reader sees changes: `1. 2. 3.` lists are read as numbered lists, `_x_` and `__x__` as `*x*` and `**x**`, `~~~` fences as ```` ``` ````, setext headings as `#`. Code is never touched.

Refused, with nothing created: suggestion spans, comment markers and block comments (`markup_altered`), a typed number at the start of a paragraph (`typed_number`), a reference to a block that isn't there (`unknown_ref`, with a did-you-mean), an image `src` never uploaded (`invalid_image`), a Mermaid diagram that doesn't parse (`invalid_diagram`, naming which diagram, the heading it is under and the line), `numbering="…"` naming no series (`invalid_attribute`), a `base_url` or `source.url` that isn't https (`invalid`), and more than 128 KiB of Markdown (`invalid`).

## `create_document` result

`doc`, `url`, `version` (0), `title`, `labels: [{id, name}]`, `report: [{change, from, to?, count?, note?}]` (one entry per kind of change and text, with `count` when it happened more than once; empty for Codoc's own Markdown). The `url` opens it in Codoc for anyone who may read it; showing it is safe. The same `request_key` gives back the same `doc`, at its current `version`.

## Label results

`list_labels`: `labels: [{id, name, description, colour?, documents}]`. `update_label`: the label as it now is. `delete_label`: `{label, removedFrom}`.

| code | do |
|---|---|
| `label_duplicate` | A label with that name, or nearly, exists: `details.existing` is its id. Use it. |
| `unknown_label` | The message lists the labels. A label you deleted is gone. |
| `label_in_use` | `delete_label`'s `documents` was not the real number, which is in `details.documents`. Tell the user before sending it. |
| `forbidden` | A built-in label, which can't be deleted. |

## `read_document` result

`markdown`, `version`, `format_version`, `role`, `owner`, `source` (`{url, commit?}`, if it was imported with one), `working`, `warnings`, and `brief: {threads, suggestions, changes: {blocks, decided, resolved}, numbers, warnings}`. It never moves your cursor.
