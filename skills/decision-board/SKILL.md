---
name: decision-board
description: Put the points a user has to decide on a decision board, a private claude.ai page where they answer each point and Claude replies on its card, round after round. Use when there are four or more points for the user, or a point likely to need more than one round; offer it in one line first. Needs the Artifact tools; without them, ask in the chat.
---

# Decision board

A decision board is one Artifact page with a database. Claude writes the points into the database. The user answers each point on the page and submits the round, and Submit posts a comment that wakes the Claude session watching the board. Claude then replies on the cards, settles what was decided and opens the next round.

Beside this file: `board.html`, the page, which holds nothing about any topic, so every board uses it unchanged; `board.py`, which seeds a board, builds each round's writes, writes the cards for advisers and exports a board as Markdown; `advisers-brief.md`, a template of the advisers' brief; and `DESIGN.md`, the copy of the board on which this skill was designed.

The steps come first, from When to use it to Closing a board; the reference follows, from The data on.

## When to use it

- Four or more points for the user to decide, or any point likely to need more than one round. One or two quick questions stay in the chat.
- Offer it first, in one line ("6 points to decide; put them on a board?"). A yes holds for the rest of the session.
- One board per discussion, named after its subject. A later question on the same work goes on the same board as a new point.
- It needs the `Artifact`, `ArtifactData` and `ArtifactComments` tools. Without them, as in Codex, ask in the chat. In cloud sessions, neither the tools nor the Submit notification have been tried: check that the tools exist, and use the chat when they don't.

## Two levels of record

The project keeps both what a board decided and how it got there:

- **The process.** After each round, write the whole board into the project as one Markdown file with `board.py export`. Keep it the way the project keeps plan or task files, beside the plan or task the board serves, and archive it with that plan or task.
- **The outcome.** Write each round's decisions, for readers, into the project's own documents for them: its record of decisions, a devlog, a spec. Each entry names the board and the round and points to the board's file. It doesn't copy the discussion.

The plan or task file the board serves names the board: its link, the path of its copy, the documents that take its outcome, and the last round fully recorded. Follow the project's conventions for all of these; when it has none, ask. The board is never the only copy.

## Starting a board

1. Copy `board.html` to the scratchpad as `<slug>.html` and replace `{{BOARD_TITLE}}` with the board's name, two to four words naming the subject. The `<title>` is the artifact's name in the gallery.
2. Publish it with the Artifact tool: `capabilities: {"db": {}, "comments": {}}`, `icon: "checklist"` and a one-sentence `description`. The publish starts this session's watch on the board.
3. Write the board's header and points as one JSON file (see The helper's files). If the board has advisers, they answer the cards now, and the cards are seeded as they stand after their answers (see Advisers). Run `python board.py seed <file> --out <dir>`, and send each batch it prints with `ArtifactData` `batch`.
4. Check with `ArtifactComments` `watch` (no url) that the board is connected with auto-replies armed.
5. Name the board in the plan or task file it serves (see Two levels of record), then give the user the link.

The page renders before its data arrives and fills in live, so seeding after the publish is fine. A second board in the same session needs its own scratchpad file: publishing the same path again updates the first board.

## Writing a point

- A title that names the decision.
- A context the user can follow without having read what Claude read. It says what the thing is before what to do about it: the problem in plain words, then the proposal, then its cost. A term from a review, a draft or Claude's own notes gives way to the project's own word, or is defined where it first appears. An item named by its label, such as a review's "M7" or a plan's "Phase 5b", is also described in plain words: "the referee objects that removing the card also removes the dice roll (M7)", not "per M7". The label lets the user look the item up; it does not tell them what the item says. When the point is about a concrete thing, such as an entry of a file or an item of a test, the context shows it. It also says whose idea the point is: the user's, a review's or Claude's.
- The context is a careful summary of what the user needs to decide, or a short excerpt of the relevant text, never a dump of what Claude read: for a point about an assert, quote the assert, not the scenario's file. `detail`, behind a toggle, holds evidence and fine print the decision does not need.
- One recommendation. On a call, the option Claude leans to is marked `recommended`, and each option's note says what that choice leads to.
- When some points depend on how another is decided, the governing one goes first, and the dependent ones come once it's settled.
- When the point is about exact text or code, show it as a short snippet, never a large amount. For an insertion or an edit, show the changed part with enough context around it, as a before-and-after `diff` block where it can.
- Before asking a point, check the project's record, so a decided point isn't asked again. A point that reopens a settled decision names it, by title and id, and says what it would replace.
- Nothing private goes on the page, which the user can share: no credentials, tokens or personal data.
- Before a round opens, each new or rewritten card is read as the user would read it, with no source open, and rewritten wherever it leans on something it does not explain. Write the cards by the `plain-english` skill, cards built from agents' texts included.

## Advisers

Advisers are other agents who answer every card as the user would, each on their own, before the round opens. What they answered goes on the card, in one box between the context and the options, so the user sees it before answering.

**When.** The step runs only when the user asks for it, or when the project's instructions call for it on this kind of board. Otherwise, when Claude opens a board, it offers the step in one line ("Have an adviser answer the cards first?"), and skips it unless the user says yes. A yes holds for the rest of the session.

**Who.** One, two or three advisers: those the user names; if the user names none, those the project's instructions name; if they name none either, one Claude Fable at high effort, started as a fresh agent with the Agent tool (`model: fable`, `effort: high`). Never a fork, which would carry this session's recommendations. Other agents, such as a Codex CLI agent or a `claude -p` process, are run the way the user's or the project's instructions say.

**Keeping them independent.**

- Every adviser gets the same brief and the same copy of the cards. In a round split into shares (see Long rounds), this holds within each share.
- The copy leaves out Claude's recommendation. `board.py cards` writes the open points without the recommendation, the "recommended" marks, the advisers' box, Claude's replies or the section names, since the section of agreed cards would tell the advisers that Claude agrees; what the user has said on each point stays. On a call, Claude's leaning therefore goes only in `recommendation` and in an option's `recommended` mark, never in the context, detail or option notes. On a proposal, the context states what is proposed, which is what the advisers accept or not; Claude's case for it goes in `recommendation`. `cards` warns when a title, context, detail or option mentions a recommendation.
- With more than one adviser, the brief tells each that others answer too, and none sees another's answers.
- Claude waits until every adviser has finished before it reads any answer or changes a card, so that they all answer the same cards.

**The brief.** Copy `advisers-brief.md` beside the cards' copy and fill in its bracketed parts, or use a template of the project's that asks for the same things. It asks each adviser to:

- answer as the user would: a recommendation, not only a wording review;
- check each card's claims against their sources;
- weigh the strongest case against what the card proposes, and against its own answer;
- report what the project counts as a finding (the template lists what counts when the project says nothing);
- keep to the user's own standards, quoted from the project's records, and leave alone what is already decided;
- not read the files that hold Claude's recommendation or the other advisers' reports;
- give, for each card, an answer, why, what was checked, the strongest arguments against the card and against its answer, a confidence and corrections to the card, then the points the board misses;
- write only its report, saved section by section and within a size cap, and work read-only, running nothing heavy.

The launch message names the adviser's copy of the cards and its report file, so the brief stays the same for every adviser.

**Long rounds.** Each adviser answers at most about 20 cards. A longer round is split into shares of about the same size, with cards that depend on each other in the same share; each share has its own copy of the cards (`cards --only`) and its own advisers, one to three of them, all run in parallel.

**After the answers.**

- Fix each card where an adviser found an error, a missing option or unclear wording, and reread each fixed card as the user would, with no source open. A fix that only adopts what an adviser proposed (a correction, a missing detail, an option it suggested) does not go back to the advisers: `advisersNote` names the adviser whose point the card now adopts and says their answers are to the earlier wording. A card goes back to the advisers only when the fix adds something none of them saw: a new card, a new option, or a change of proposal beyond their corrections. Send just those cards, with the round's brief unchanged, in one batch per adviser, at most once per round. A fix of wording alone gets a line in `advisersNote`. `board.py` can't tell these cases apart: it asks for new answers or a note whenever a card's title, context, detail, kind or options change, so the note is Claude's statement that the change is one of wording alone or adopts an adviser's point.
- Fill each card's `advisers`, one entry per adviser: its name and effort, its answer (the option, Accept, or its own option in a few words), its confidence, and a sentence or two on why. When the card changed because of their answers, say how in `advisersNote`.
- Name the advisers, their effort and where their reports are in `board/meta`'s `advisers`, which the page shows under the intro. Once it is set, `board.py` refuses an open card whose box is empty: each needs the advisers' answers, or a line in `advisersNote` saying why it has none. It also refuses cards with answers on a board without the line.
- In the terminal, tell the user the disagreements first: the cards where the advisers disagree with each other or with Claude. Say also where Claude changed its recommendation after reading their answers.
- In a later round, a card added or rewritten goes to the advisers again on the same test as a fix, unless the round settles it on the user's own answer. They get the board's brief, brought up to date (with the points decided since, for example) and the same for every adviser of that reading; a copy of just those cards (`cards <out_dir> --round <round file> --only <id>`, which includes the user's answers of the round being processed); and a new report file. A card whose text is unchanged keeps its answers, unless something it rests on has changed, such as an earlier decision it cites; then it goes back to them too. `board.py round` refuses an update that changes a card's title, context, detail, kind or options, on a card the round doesn't settle on the user's answer, unless it gives new answers in `advisers`, or a line in `advisersNote` saying the answers are to the earlier wording.
- If the user skips the advisers for a round, each card the round adds or rewrites says so in `advisersNote`. If the user stops them for the rest of the board, keep the board's line and add to it, with `board_advisers`, that they stopped from round N, and give each card added or rewritten after that a line in `advisersNote` saying so. The line stays because the cards they answered keep their answers, and `board.py` refuses answers on a board without it.

**What their answers mean.** By default the answers are advice, and the user answers every card. The user may instead hand some cards over, as in "accept their choice when they agree":

- They agree when every adviser chooses the same option or the same change as Claude's recommendation, as that recommendation stands once Claude has read their answers. Answers that differ only in wording count as agreement, and the card's own wording stands; answers that would lead to different results don't agree.
- Under a hand-over, a card on which they agree is settled without the user's answer (`settle_agreed`), or, when the user asked for that, goes ahead for now until the user confirms it (`provisional`). The round file quotes the user's words handing the cards over in `hand_over`, and the page shows them on every card settled or going ahead this way, so the user can see which cards they never answered. A card the user answered in the round being processed is neither settled nor sent ahead this way. A card on which they disagree goes to the user as usual.
- A provisional mark stays until the user confirms the card, or until Claude withdraws it (`withdraw_provisional`, with a reply saying why), as when the user objects.
- A hand-over covers only what the user said: the cards, the round or the board they named. One given while a round is open takes effect when that round is processed.

**The section of agreed cards.** When several proposals have every adviser and Claude in agreement, put them in one `section`, after the other cards, headed so that the user knows what they are: "Cards every adviser and Claude agree on". They stay ordinary cards, each with its own advisers' box and its own answer. The page offers "Accept all in this section" at the head of any section with two or more unanswered proposals, so the user can accept them in one go, and answers Discuss on any card they want to question. Calls stay out of this section, since they are the user's to choose, and so do provisional cards and any card the project's instructions say the user must see on its own.

**Records.** The board's copy shows every card's advisers' box. Keep the brief, the cards' copies and the reports beside the board's copy, or where the project keeps such files.

## The round loop

Submit wakes this session with a comment on the page's bar. An automatic reply may already be in that thread; don't post another. Each round runs in this order, so that an open round always means the one before it is fully recorded:

1. **Save the board's data.** `ArtifactData` `list` on `board`, `items`, `responses` and `rounds`, all with the same fresh `out_dir` and `query: {"limit": 1000}`; a collection longer than that continues from the listing's `next_cursor`. The listings show each document's version.
2. **Decide each answer**, into a round file (see The helper's files):
   - An Accept or a chosen option settles the point, with a `decision` written so it can go into the project's record as it stands.
   - An Accept or option with a comment that only refines the point settles it, with the refined decision.
   - A Discuss, or a comment that raises a new choice, gets a reply, with the card reworded if needed and a `changed` line saying how. The point stays open.
   - Unanswered points carry over as they are. A response with neither a verdict nor text is an answer the user cleared; `board.py` skips it.
   - A general comment gets a `general_reply`. A new idea in it becomes a new point.
   - On a board with advisers, the cards the round file adds or rewrites go to them before step 3, and their answers go into the round file (see Advisers).
3. **Build the writes**: `python board.py round <out_dir> <round file> --out <dir>`, with `<dir>` outside `<out_dir>`. It copies each answer into its point's thread and applies the round file. It refuses a round file that settles a point without the user's Accept or option, unless the point is settled on the advisers' agreement under a hand-over. It also refuses a round file that leaves an answer with neither a settle nor a reply, or a general comment without a `general_reply`. It refuses a snapshot holding fewer answers than the round's submission counted, an answer for a point it doesn't hold, or none of `rounds/r<N>`; for a round the user answered without submitting it, pass `--unsubmitted`. On its first run it lists the documents whose versions it needs; write them to a versions file and run it again with `--versions`.
4. **Update the points**: send each `points-*` batch it printed with `ArtifactData` `batch`.
5. **Write the project's records**: the board's copy with `board.py export` on `<dir>/after`, the data as it stands after the round; the round's decisions into the project's documents for readers; and the last round recorded, in the plan or task file.
6. **Open the next round**: send `open-next.json`, which sets `board/meta` to round N + 1 with the round note.
7. **Resolve the Submit thread** with `ArtifactComments` `resolve`, and tell the user in the terminal what was settled and what is open.

When an update changes a point's recommendation, options or kind after the user has answered it, `board.py` adds a before-and-after excerpt of those fields to the point's reply, so such an update needs a reply saying why. A change of scope in the context gets its excerpt in the reply by hand; ordinary rewording needs none.

Points can be added while a round is open; the page shows them live. A round can be submitted with points unanswered, and they carry over.

## Picking a board up in a new session

Look first in the project: the plan or task file names the board, its copy and the last round recorded. When the project names no board, the user can just name it: find it by title with the Artifact tool's `list` action, asking when more than one fits. Then run `ArtifactComments` `watch` with its url, so Submit reaches this session. The page source is needed only to change the page.

A round submitted after the last one recorded is finished from step 1 of the round loop. When its points went in but the next round never opened, as when a session ended between steps 4 and 6, save the board's data again and run `board.py round` again with the same round file, into a fresh `--out` directory. The answers and replies are already in the threads, so the helper writes nothing twice, and what's left is the copy, the records and the next round. Without the round file, use one holding `round`, `round_note` and, if the round set the advisers' line, `board_advisers`: that line goes to the board only with `open-next.json`.

## Closing a board

A board closes when the work it serves is finished: when the plan or task file it fed is archived, or when the discussion has clearly moved on to a separate one and this one is fully closed, which may be after implementation. Until then it stays, and new questions on the same work go on it. It is ready to delete when every submitted round is recorded and its copy and outcome documents are current; then offer to delete it, and the user confirms each delete.

## The data

`board/meta`: `title`, `eyebrow` (a short line above the title), `intro`, `round` (the open round, from 1), `roundNote` and `roundNoteRound`, and `advisers` on a board with advisers. The note shows only while `roundNoteRound` equals `round`. `advisers` names the advisers, their effort and where their reports are; it shows under the intro.

`items/<id>`, one document per point, sorted by `order`. The id is a short kebab-case name, shown on the card; `general` is taken by the general comments box:

```json
{
  "order": 10, "section": "The page", "group": "", "kind": "proposal",
  "title": "…", "status": "open",
  "context": "…", "detail": "…", "recommendation": "…",
  "options": [{ "key": "a", "label": "…", "note": "…", "recommended": true }],
  "advisers": [{ "name": "Claude Fable (high)", "answer": "Option a", "confidence": "high", "note": "…" }],
  "advisersNote": "…",
  "changedRound": 2, "changed": "…",
  "thread": [{ "who": "you", "round": 1, "verdict": "Accepted", "text": "…" }],
  "decision": "…", "settledRound": 1
}
```

- `kind` is `proposal` or `call`. A proposal is a point where Claude has a reasoned default: one recommendation, and the user accepts it or comments. A call depends on the user's preference or on something Claude can't know: Claude says which way it leans, and the user chooses. Calls come first, highlighted, under "Your call"; a point without `kind` is a proposal.
- `section` heads a group of cards; `group` is a short label shown beside the id.
- `options` are for real alternatives only. A point without options gets an Accept button; every point also has Discuss and a comment box.
- `changed` shows as "Updated in round N" while `changedRound` equals the open round, which also opens the card's discussion.
- `thread` is the point's discussion and its lasting history; `who` is `you` or `claude`. Past four messages, the page folds the earlier ones behind "Earlier discussion".
- `status: "settled"` moves the card to the Settled tab, where it shows its title, `decision` and discussion.
- `advisers` holds what each adviser answered, as text: `name` (with the effort), `answer` (the option, Accept, or the adviser's own option in a few words), and optionally `confidence` and `note` (a sentence or two on why). `advisersNote` says how the card changed because of their answers, that their answers are to an earlier wording, or why the card has no answers. The page shows both in a box between the context and the options, never behind a toggle. A field that doesn't apply is left out: `board.py` refuses `null` in these fields and in `board/meta`'s `advisers`.
- `board.py` alone writes the marks of how a point was settled or went ahead: `settledBy: "advisers"` with `handOver`, the user's words handing it over, for a point settled on the advisers' agreement; and `provisional`, `provisionalRound` and `handOver` for a point the work goes ahead with for now, which the user's own Accept or a withdrawal clears.

`responses/<id>`: the user's answer, written by the page and overwritten each round: `round`, `verdict` (`accept`, `option` or `discuss`), `option` (the chosen key), `text`, `state` (`draft` or `submitted`) and `updatedAt`. `responses/general` is the general comments box at the foot of the page, in the same shape.

`board/general`: the box's `thread` and `changedRound`, as on a point.

`rounds/r<N>`: written on Submit: `round`, `submittedAt`, `answered`, `open`, `general`, and `notified` once a session received it or `notifyUnknown` when the send may or may not have gone through. Until a send is confirmed, the page offers a Notify Claude button, which sends it again from the user's tap, and a "What to tell Claude" line to copy into a terminal. The view that sent it counts a send as confirmed even when writing `notified` failed, so a round without `notified` may still have reached a session. Before Submit, the page says when no session is listening.

`locks/submit`: a short lease the page takes while it submits, so one tab or device submits a round at a time.

Text fields take a small Markdown subset: paragraphs, `- ` bullets with one nested level, fenced code blocks (a `diff` block colors its `+` and `-` lines), `` `code` `` and `**bold**`. Option labels and notes are plain text.

## The helper's files

A board to seed, for `board.py seed`:

```json
{
  "meta": { "title": "…", "eyebrow": "…", "intro": "…" },
  "items": [
    { "id": "keep-names", "kind": "call", "section": "…", "title": "…", "context": "…",
      "options": [{ "key": "a", "label": "…", "note": "…", "recommended": true }], "recommendation": "…" }
  ]
}
```

On a board with advisers, `meta` also carries `advisers`, and each point carries `advisers`, or `advisersNote` saying why it has none. Under a hand-over the user gave before the board opened, the file adds `"hand_over": "<the user's words>"`, and a point on which the advisers and Claude agree adds `"agreed": "<decision>"`, which seeds it settled, or `"provisional": "<the choice the work goes ahead with>"`.

A round, for `board.py round`; every key but `round` is optional:

```json
{
  "round": 6,
  "settle": { "<id>": "<decision>" },
  "reply": { "<id>": "<Claude's reply>" },
  "update": { "<id>": { "context": "…", "changed": "<how the card changed>" } },
  "add": [{ "id": "<id>", "kind": "proposal", "title": "…", "context": "…", "recommendation": "…" }],
  "general_reply": "…",
  "round_note": "- …",
  "hand_over": "<the user's words handing points over>",
  "settle_agreed": { "<id>": "<decision>" },
  "provisional": { "<id>": "<the choice the work goes ahead with>" },
  "withdraw_provisional": ["<id>"],
  "board_advisers": "<board/meta's advisers line; empty to remove it>"
}
```

- `settle` takes a point on the user's Accept or chosen option in the round being processed. Running the round again settles each point with the same decision as the first run.
- `settle_agreed` and `provisional` need `hand_over` and the advisers' answers on the point. They can name a point the same file adds, but not one the user answered in the round being processed.
- `withdraw_provisional` removes a provisional mark; the point needs a reply or a settlement in the same file.

Versions, as the listings show them, for the documents `board.py round` names: `{"items/<id>": 3, "board/meta": 5, "board/general": 2}`.

Both commands write each document as a JSON file under `<dir>/docs/` and print the batches as `writes` lists, which keeps quotes and code blocks intact. A batch holds at most 50 writes and stays under the 1 MiB a batch takes; a document over the database's 256 KiB is refused. A new point's `order` follows the last one unless it sets its own, and a new point starts open: it can't set `status`, `decision`, `settledRound`, `thread`, `changed`, `changedRound` or the marks above, which only the settle keys write. Running `board.py round` again on fresh data, after some of its writes went in, writes nothing twice: it recognizes the answers, replies and new points already on the board.

## Writing the cards for the advisers

```bash
python board.py cards <board file | out_dir> [--round <round file>] [--only <id>]... --out <cards.md>
```

From the board file before seeding, or from saved data with the round file applied, it writes the open points, in the board's order: each one's id, kind, context, detail, options with their notes, and what the user has said on it, including the answers of the round being processed. With `--round`, it checks the round file as `round` does, and leaves out the points it settles. It leaves out the recommendation, the "recommended" marks, the advisers' box, the section names, the marks of how points were settled and Claude's replies. It warns when the copy holds more than 20 points, or when a title, context, detail or option mentions a recommendation.

## Exporting a board

```bash
python board.py export <out_dir> --out <file.md> [--url <board url>] [--omit <id>] [--redact <file.json>] [--assistant <name>]
```

The file has every point in the board's order, with its context, advisers' answers, detail, options, recommendation, decision, how it was settled and discussion, then the general comments and the rounds. `--assistant` names the assistant on its replies (Claude by default). `--omit` leaves a point out, and `--redact` takes a JSON list of `[text, replacement]` pairs, for a copy that goes somewhere parts of the board shouldn't. The pairs apply to the board's text before it is laid out, then to the copy; each must match somewhere, and none may remain. Keep that list where the original text may be, not beside the copy. The script refuses a directory without `board/meta.json` and `items/`, so a mistyped path can't overwrite a good copy with an empty one.

## Changing the page

Edit `board.html` here, then republish a board from a fresh copy: in the session that published it, from the same scratchpad path; from another session, `read` the artifact first and publish with its `url`. Publishing keeps the database. The viewer shows no `alert`, `confirm` or `prompt` dialogs, so a confirmation step has to be part of the page; this one needs none, since every answer can be changed until Submit.
