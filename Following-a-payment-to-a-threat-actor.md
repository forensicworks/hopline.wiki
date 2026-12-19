# Following a payment to a threat actor

A short guide to the order of work, and to the point where an AI assistant is worth asking. The example is a ransomware payment, but the same order works for any case that starts from a known payment: extortion, a scam, a theft or a hack. Hopline follows the coins and keeps the books; you decide where to look and what to conclude. Keep two kinds of claim apart:

* **The money trail** can be checked on the chain: each coin is followed to the transaction that spent it.
* **Who owns a wallet** is always somebody's claim, a list's or your own. Confirm it outside Hopline.

## The order of work

1. **Start from the payment.** Open the ransom transaction or address (or the theft transaction, or the scammer's receiving address) in the [Trace layout](Trace-layout). Tag the receiving wallet THREAT and the victim's wallet VICTIM if you know it. The first starting point is the **reference** that routes, hand-offs and open ends are measured from.
2. **Follow the money forward** with ▶, or with Auto-expand inside the limits you set. The [Findings](Analysis-and-findings) grow as you go: the badges *PEEL*, *CONSOL*, *BATCH* and *COINJOIN?*, the *Clusters* chip and the *Change guesses* chip. They are patterns and guesses with their reasons, not proof: follow both outputs of a change guess, and expect a CoinJoin-like transaction to end a branch.
3. **Read *Open ends*.** It lists where the trail is still open: outputs never looked up and spenders not loaded, with the amounts. *Continue from these* picks them up. Do this before calling a trail dead.
4. **Check the *Known wallets*.** Each one says whether money ran between it and the reference (*upstream* or *downstream*, with the number of transactions). "No route" only means none in what is loaded: use *search upstream* or *search downstream* before concluding. A route "via a service wallet" is not evidence of a link.
5. **Use the *Service hand-offs*.** Where the trail meets an exchange, the table has the transaction, the time, the amount and the wallet just before a deposit: what a request to the service needs. Copy it or download it as CSV. A wallet that a sanctions or ransomware list names is a row too, marked *named*.
6. **Confirm the names outside.** Right-click a wallet and choose *Check in Arkham* (or use your own key through the proxy, see [Data sources and limits](Data-sources-and-limits)). Do this for the hand-off wallets and the endpoints, not every address. Record what you find as a label and a note that says where it came from and when, so the claim and its source go into the report.
7. **Watch the *Not on screen* chip.** The findings cover everything loaded; the canvas and the report cover what is on screen. The report says at the top how much it leaves out.
8. **Make the [report](Reports-and-exports) last**, once the labels and notes are in.

## Other starting points

Starting from a suspect's wallet and asking where its money came from, follow it backward with ◀: the same findings apply (*Open ends* then lists inputs whose funding transaction is not loaded, and a hand-off is a withdrawal from a service). With only a theft transaction, start from it and follow forward the same way.

## Where an AI assistant fits

The findings come from the analysis, never from a model. The *Assistant* section of the Controls panel gives a model the evidence, including the hand-offs and open ends, and it only reads, ranks or words it. Every transaction id and address in an answer is checked against the workspace (*Check ids*), which is how an invented one is caught. The evidence also carries **timing and habits**, worked out by code: when a service first saw a transaction (only where you asked it, and the relay peer is left out), which transactions of different wallets are close in time, and for each group of wallets that signs, the version, locktime, sequence and fee rate it uses, the hours of the day it moves money (UTC) and where a habit changes. That is the material for questions such as *do these two wallets move together?*, with the answer weighed by how rare the match is and never read as an owner.

| When | Ask for | What you get |
|---|---|---|
| After the first pass, when the Findings are filled in | *Triage* | The leads in the order to look: first, next, probably ordinary. A second pair of eyes against tunnel vision. |
| A transaction you cannot read at a glance | *An explanation of the selected vertex* (select it first) | Its inputs and outputs and what they suggest, in plain words. |
| Before you write a conclusion | *A challenge* | What weakens the findings: low-confidence change guesses, CoinJoin-like links, transactions not loaded. The most useful one against overclaiming. |
| After the outside names are in as labels and notes | *A draft of the findings text* | Cautious wording with an id after each fact, and a list of what the evidence does not show. Run *Check ids*, then edit it. |
| When you want the answer as steps | *Next steps* (tick *Let the model propose actions* first) | A short checklist (select, ring, load, follow, compare two groups, suggest a note) with the model's reason beside each line. Nothing runs until you press *Apply*. |

**Actions.** With *Let the model propose actions* ticked (it is off by default), the model may end an answer with a list of next steps, shown as a checklist under the answer. Each line is written by Hopline from the action, so a label or a note cannot put words into it; the model's reason is shown apart, marked as the model's. An id that is not in the evidence or the workspace (a made-up or garbled one) is left out and said so. Nothing runs until you press *Apply*, or *Apply all*, which first says how many requests the loads would take. A load or a follow is a load like any other: the data source you chose, the request limit, *Undo load*, and a line in the activity log. No action asks a third party anything.

**A note the model suggests.** The model may propose a short note (up to 300 characters) for a wallet or a transaction on the canvas. Hopline words the row ("Suggest a note for wallet bc1q…"); the note itself is shown under it as the model's. *Apply* puts the note on the vertex as a **suggestion**, apart from your own note (an empty dashed note on the canvas, a box in the details). It is not in the report, in a link, in what the assistant is shown, or in the checks, until you press **Keep as my note**. Kept, its words go at the end of your note and the note carries an **LLM** mark with the model's name: a lilac note on the canvas, a badge beside the note box, the columns `note_by`, `assistant_suggestion` and `assistant_suggestion_by` in the nodes CSV and the GraphML, and "includes words written by LLM …, kept by the analyst" beside the note in the report. The mark stays when you edit the text (the words are still partly the model's); it goes when you press **Mark as mine** or empty the note. A note that names an id the evidence and the workspace do not hold is left out like any garbled id. A model's note is a draft by a model, not a source.

Not at the start: there is nothing to read yet, and which branch to follow is your call. And not for who owns a wallet, or when to stop. A model's text is a draft, not evidence.

**Before you send anything.** The evidence includes everything loaded, hidden or not, and your labels and notes. *Copy for assistant* pasted into a web assistant leaves your computer, so take the victim's name out of labels and notes first. *Ask the local model* (Ollama, LM Studio, llama.cpp) keeps it on the machine; *Test connection* asks the server which models it has (no evidence is sent) and offers them in a drop-down under the Model box. Hopline sends the evidence nowhere else: there is no option for a hosted model.
