# Accuracy

How often Hopline's guesses are right, measured on transactions where the answer is known, and what that means for how far to lean on a badge. The method is [docs/benchmark.md](https://github.com/forensicworks/hopline/blob/master/docs/benchmark.md) and every number, with its 95% interval, is in [docs/benchmark-results.md](https://github.com/forensicworks/hopline/blob/master/docs/benchmark-results.md).

* **What was measured.** Six scripted scenarios on a Bitcoin Core test network (regtest): ordinary payments between wallets with different habits, peel chains, exchange-style batches and consolidations, CoinJoins, PayJoins, and an exchange sweeping its deposit addresses. 3,647 transactions in all, made by a script that knows who owns every address and which output of every payment is the change. Each guess Hopline makes is scored against that.

* **Read this first.** The data is synthetic and every wallet in it is Bitcoin Core with different settings (address types, where the change goes, round or odd amounts, address reuse). It shows that the rules do what they claim and where they break. It does not say how often they are right on real wallets, which run other software with other habits, so expect lower numbers there. Tests with real wallet software on a public test network and with documented public cases are on the [ROADMAP](https://github.com/forensicworks/hopline/blob/master/ROADMAP.md). The first run was reported on the same seed the benchmark was built with, so it is a report and not a test on fresh data.

* **The change guess: the label means something.** Of the 3,068 transactions in these cases that have a change output, Hopline named one on 74%. A *high* guess was right 902 times in 903, a *medium* guess 93.5% of the time and a *low* guess 90.8%. A rule that always answers does much worse: the largest output is right 56% of the time, the last 54%, a random one 48%. So high, medium, low is an order of trust. Do not read the percentages as probabilities for your case.

* **When the change guess is wrong.**
  * The wallet pays its change to an address of another type than the one it received on: right 73% to 82% of the time then, against 99.8% when the types are the same. The "only output of the same address type" sign then points at the payment.
  * A transaction with no change at all: Hopline still guessed on 86 of 408 (one of them *high*). A guess that rests on one sign says so; read the reasons.
  * A PayJoin gave the one wrong *high* guess.
  * Exchange-style wallets get almost no guesses (2%): their transactions do not carry the signs.
  * Which sign matters: "same address type" buys coverage and costs precision (guesses on 74% of the transactions and right 95.6% of the time, against 49% and 99.9% without it). Round amounts help both.

* **Clusters.** Where one sender spent every transaction, addresses spent together were put together correctly every time (about 12,700 pairs, none wrong). Two things break it. A PayJoin joins two owners and the rule cannot tell: in the PayJoin case 95% of the pairs were right and 150 of the 273 clusters held two owners. A CoinJoin is left out on purpose, which is worth it: without that exclusion only 49% of the pairs in the CoinJoin case would share an owner. The price is that an exchange paying several customers the same amount looks like a CoinJoin and its addresses stay apart (65% of the pairs that spending together could find were found in that case).

* **The pattern badges name shapes, and ordinary behaviour makes the same shapes.**
  * **COINJOIN?** found all 60 real CoinJoins and also flagged 75 of the other 375 transactions in that case (the exchange payouts of equal amounts), so a flag was right 44% of the time there.
  * **CONSOL** found every consolidation, but a payment out of five or more coins has the same shape: 59 of 1,200 ordinary payments (5%) were flagged, and in the case that mixes the two a flag was right 40% of the time.
  * **BATCH** found every batch and invented none: up to three inputs paying six or more outputs is a clear shape.
  * **PEEL** found chains step by step (71% of the steps of real chains were inside a detected chain) but only 2 of 14 whole chains came out whole, because one step that pays more than a third of the coin ends the run. Ordinary payments out of one coin made a chain-shaped run 4 to 15 times per 1,000 transactions.

* **What to do with this.** Use the label as an order, not as a probability. Read the reasons the page shows, and follow both outputs when a guess is medium or low. Treat a badge as a place to look, not a finding. A cluster that holds a PayJoin can hold two owners. See [Analysis and findings](Analysis-and-findings) for what each result is and is not.

* **Run it yourself.** `node test/benchmark/run.js` measures the committed cases (no network), `node --test` fails when a number falls below its floor in `test/benchmark/floors.json`, and `python tools/bench/make_regtest.py --out <folder>` makes the cases again from the seed (it needs Docker and takes about half an hour). See [Development](Development).
