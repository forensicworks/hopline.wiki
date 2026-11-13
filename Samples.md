# Samples

Under the search box the front page has a block **No address at hand? Start from an example**, with a link *Open a saved workspace* beside its heading. Each card says what to look for and what the example does **not** show. A prepared example opens a canvas that is inside the link itself: nothing is looked up, so it opens at once and works without a data source. The canvas is an ordinary one: select, expand, label and export as in any other. The card for a real wallet says so when it looks the wallet up live.

The first two cards are always in view. When two or more follow them, the page folds those under a line **More examples (N)**, grouped under small headings; it opens with a click or the keyboard, and a link ending in `#examples` opens it. The start page remembers nothing, so it begins folded every time.

## A plain transaction

**What it is.** A real payment from 5 April 2022 (block 730576): transaction `35a8e48ecf210d2b5d86ff88c02a5d6f41038b0ed9ef639d97bde16c4261d2fd`, one input, two outputs and a fee. It was chosen because it shows no pattern and Hopline's change guess is clear, not because of who made it: nothing is known or claimed about the people behind it.

**Walk through it.**
1. Open it from the front page. The canvas shows four vertices in the Flow layout: *Spent from here*, the transaction *A plain payment*, and two outputs, *Likely the payment* and *Likely the change*. The four labels and the note on the transaction were added to the example; the amounts and the rest come from the chain.
2. **Inputs, outputs and the fee.** The wallet spends one coin of 0.02522100 BTC. The outputs are 0.00900000 BTC and 0.01578900 BTC. What is left, 0.00043200 BTC, is the fee: no output receives it, and inputs = outputs + fee.
3. **The change.** The amber line goes to the output Hopline takes to be the change, 0.01578900 BTC. Select the transaction and read *Likely change* in its details: it gives the two reasons (the only output of the same address type as the input, and the other output is a round amount while this one is not) and a confidence (*high*).
4. **What it does not show.** Who owns any of the wallets. The change is a guess from the shape of the transaction: a wallet that pays a round amount to a wallet of its own type, or one that does not use fresh change addresses, can fool it. That is why it says *likely*, and why it is one of the *Change guesses* in the Findings and not a finding.
5. **Go on.** Add the transaction's id in the *Add* box to load it from your data source and see what Hopline then knows (the earlier transaction that funded the sender, and whether each output has been spent), then press *Show backward* or *Show forward*.

**How it was made.** The canvas link was built from the transaction as a public explorer returns it. The earlier transaction that funded the sender was left out of the picture so that it shows one input and two outputs, and four labels and a short note were added.

**Why not the 2010 pizza purchase or the first transactions?** They are famous, but they are not plain. The pizza payment spends 131 coins of one address in a single output of exactly 10,000 BTC, with no change: a consolidation (it shows *CONSOL 131→1*). The first payment between two people (block 170, January 2009) pays to bare public keys, which Hopline draws as non-standard outputs, and its change of 40 BTC is a round amount. Both teach something else and may become examples of their own.

## A real case: the Colonial Pipeline ransom wallet

**What it is.** A wallet with a short history that received the DarkSide affiliate's share of the Colonial Pipeline ransom in 2021. Unlike the plain transaction, this card opens the wallet overview and **looks the wallet up live** from your data source.

**Look for** how the coins arrived and where they went, transaction by transaction, in the wallet's ledger, and use *Open in workspace* to follow them.

**It does not show** who is behind the wallet: that comes from public reporting, not from the chain.

More examples are planned: a CoinJoin, a peel chain, a swap or bridge, a consolidation and a batch payment, and one that looks like a peel chain but is not.
