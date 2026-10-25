# Development

Running the tests and looking after the data files. To contribute, read [CONTRIBUTING.md](https://github.com/forensicworks/hopline/blob/master/CONTRIBUTING.md) first.

* `public/data/known-addresses.js` is the built-in wallet list (exchanges and services): edit it directly. Label lists you import in the workspace add to it without changing the file; a name is a claim, not proof.
* `python tools/fetch_fixtures.py` refreshes the public-chain fixtures in `test/fixtures` used by the tests.
* `node tools/hopline-cli.js` reads a saved workspace and prints its analysis as JSON (evidence summary, detections, peel chains, the facts about one vertex), makes the text to give an AI assistant, and checks the ids in an assistant's answer against the evidence. It never opens a connection. See [docs/interface.md](https://github.com/forensicworks/hopline/blob/master/docs/interface.md).
* Unit tests: `node --test "test/*.test.js"` (Node 20+). Browser tests: `pip install pytest playwright && playwright install firefox`, then `python -m pytest test/e2e` (the API is mocked from the fixtures, so no network is needed). Lookup proxy tests: `python -m pytest test/proxy`. A check of the backup server against the real mempool.space and Blockstream.info (it uses the network, about 30 requests, and is off unless asked): `HOPLINE_LIVE=1 node --test "test/live/*.test.js"`. Tool tests (the report verifier, the OFAC label pack): `python -m pytest test/tools`.
