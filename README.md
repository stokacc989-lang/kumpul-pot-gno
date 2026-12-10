# 🍲 KumpulPot

**Community group-funding escrow on Gno.land — all-or-nothing, no admin, no fees.**

"Kumpul" is Indonesian for *gather together*. KumpulPot lets a community gather small pledges toward one shared goal: a neighbourhood repair fund, a team gift, a class project, a relief drive. The escrow rules are enforced by the realm itself:

1. Anyone creates a pot — title, beneficiary, funding goal, deadline.
2. Anyone pledges GNOT into the pot before the deadline. Pledges are **capped at the remaining goal**; any excess bounces back in the same transaction, so a pot can never overfill.
3. After the deadline exactly one outcome is possible:
   - **Goal met** → the beneficiary claims everything raised.
   - **Goal missed** → every pledger withdraws their own pledge back (pull-based refunds, so nobody's money depends on anyone else).

There is no admin key, no fee and no pause switch. Once a pot holds pledges, only `Claim` or `Refund` can settle it.

Built for the **Gnome Tavern Hackathon** (Gno.land × DoraHacks, Nov–Dec 2026) by Treza Junianto (solo).

## Deployment (Gno.land testnet, Onyx)

- **Realm:** `gno.land/r/g1m8s6pexseztjm9ncfdr56vrxjmfp824rl343mr/kumpulpot`
- **gnoweb:** https://onyx.testnets.gno.land/r/g1m8s6pexseztjm9ncfdr56vrxjmfp824rl343mr/kumpulpot
- **Network:** chain ID `onyx-1`, RPC `https://rpc.onyx.testnets.gno.land:443`
- **Deploy tx (addpkg, height 1758751):** `YAXrf6FVcAlIF03yAjWyYRjly2qR0Ra8kxp9yvTjsRM=`
- **Live exercise txs (Onyx, 10 Dec 2026):** CreatePot #1 `elle/Y1IM2ZNlyxe9sXp5pY2JXGMmEtUNc/aBe94v9Q=` · Pledge 2 GNOT `wiSYHEIiaYTmtfLIfBRSlqyVc2iq2ITm9mnT3NwxaE0=` · Pledge 1.5→1 GNOT capped (0.5 returned same tx) `unu5KIR8Bhdo3hmawIm20gsnARsryTrZrxdFRiLObKE=` · CreatePot #2 `0T2Ri2MGQBjUH2+ZKXePF8+lcYDSVMRPpXx3ZL2eIxE=` · Pledge pot 2 `MvFdUpB3fc3l//m0one2O/PjjTPUINzMrWAj/mTFtfE=` · Claim pot 1 (3 GNOT to beneficiary) `mSukQ5mdPX0+JA1Bsk189MCXZHwOPMEPAeNPbuPD/1w=` · Refund pot 2 `tmHO0VQFLeQ7AfoBBZjTLFa8ZoEQnRp4gq42xjIrFXo=`
- **Live result:** pot 1 “Community garden tools” `status=claimed`, pot 2 “Village library corner” `status=refunded` (verified via `PotInfo` qeval + gnoweb pages, GPAS verdict: passed)

The realm is its own frontend: the gnoweb **Content** tab renders the pot list, per-pot pages with live progress bars and pledger tables, a top-pledgers leaderboard and a help page. The **Actions** tab exposes every function below with a ready-to-run `gnokey` command.

**Demo video:** _link added at submission (≤3 min walkthrough of the full local-devnet flow: create → pledge → cap → claim → refund → gnoweb pages)_

## Functions

| Function | Who | What |
|---|---|---|
| `CreatePot(title, description, beneficiary, goalUgnot, deadlineUnix)` | anyone | Open a pot; returns its ID (from 1) |
| `Pledge(potID)` + ugnot attached | anyone | Pledge into an open pot (capped at remaining goal, excess returned instantly) |
| `Claim(potID)` | beneficiary | After the deadline, if the goal was met |
| `Refund(potID)` | each pledger | After the deadline, if the goal was missed |
| `CancelPot(potID)` | creator | Only before the first pledge |
| `PotCount()` · `Status(id)` · `PledgeOf(id, addr)` · `PotInfo(id)` | anyone | Read-only views |

Amounts are in **ugnot** (1 GNOT = 1,000,000 ugnot). Deadlines are unix seconds (UTC). Pot statuses: `open`, `goal-met`, `claimable`, `claimed`, `refundable`, `refunded`, `cancelled`.

## Try it with gnokey

Gas note: the chain prices gas at 1 ugnot / 1000 gas, and a `CreatePot` call uses ≈3.0M gas — so use `-gas-fee 20000ugnot -gas-wanted 10000000` for calls (fee must cover the gas *wanted*). Deploying (`addpkg`) is heavier: it used ≈42.6M gas on Onyx and the realm's 23,906 bytes need a storage deposit of 2,390,600 ugnot — hence `-gas-fee 60000ugnot -gas-wanted 50000000 -max-deposit 3000000ugnot` (verified live; a 2,000,000 ugnot max-deposit is refused by the package-approval service).

```bash
# 1. Create a pot: 5 GNOT goal for a community garden
gnokey maketx call \
  -pkgpath "gno.land/r/g1m8s6pexseztjm9ncfdr56vrxjmfp824rl343mr/kumpulpot" \
  -func CreatePot \
  -args "Community garden tools" -args "Shared tools for the RT garden" \
  -args <beneficiary g1 address> -args 5000000 -args <deadline unix> \
  -gas-fee 20000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# 2. Pledge 1 GNOT into pot 1
gnokey maketx call -pkgpath ".../kumpulpot" -func Pledge -args 1 \
  -send 1000000ugnot -gas-fee 20000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# 3. After the deadline: beneficiary claims (goal met) or pledgers refund
gnokey maketx call -pkgpath ".../kumpulpot" -func Claim  -args 1 ... <beneficiary-key>
gnokey maketx call -pkgpath ".../kumpulpot" -func Refund -args 1 ... <pledger-key>
```

## Run the tests

Requires the Gno toolchain (developed against **gno v1.8.1**):

```bash
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
cd kumpulpot
gno test -v .
```

9 tests cover: pot creation + validation, pledge → goal-met → claim (exact payout asserted), pledge capping with same-tx excess return, missed-goal pull refunds (including merged repeat pledges and double-refund rejection), edge cases (zero pledge, foreign denoms, unknown pot, pledge after deadline), creator cancel rules, all Render pages + leaderboard ordering, and GNOT formatting. **Result: 9/9 PASS.**

## Run it locally (full flow in ~3 minutes)

```bash
cd kumpulpot
gnodev local -no-watch -empty-blocks=true -empty-blocks-interval 1 \
  -add-account <your g1 address> -add-account <second g1 address> .
```

`-empty-blocks` matters: realm time is block time, so empty blocks let deadlines actually pass while you test. Then drive it with `gnokey maketx call … -chainid dev -remote http://127.0.0.1:26657` using the commands above, and open http://127.0.0.1:8888 for the gnoweb pages.

Verified local run (gnodev, chain `dev`): pot 1 “Community garden tools” (3 GNOT goal) reached `goal-met` after pledges of 2 + 1.5 GNOT — the second pledge was capped to 1 GNOT with 0.5 GNOT returned in the same tx — then `Claim` settled it (`status=claimed`). Pot 2 “Village library corner” (10 GNOT goal, 1 GNOT pledged) missed its goal and settled via `Refund` (`status=refunded`). Transaction hashes: CreatePot `nA0VgsLSyDjIL7ChDJ96n0lsHVdkdSn6VAkV76z7LcU=`, Pledge `YZHcPb9lCxarP/Jp6mJ1pn1Lasd2cTG53PNtvZScY6w=` / `eSSe9deBY4ZCYu0pt0wbVg+PL52rmugbImvDj7a4HVY=`, Claim `6xgw8bqd0PQ7xydTZhRoHJEVeKVKFcwEG+Zfoq7C+WM=`, Refund `gqRHTThP+yDja0jJVdkBP/4kTC+hitiMcldQzzs3C20=`.

## Deploy it yourself (Onyx testnet)

```bash
# 1. Fund your deployer key from the faucet: https://faucet.gno.land (network: Onyx)
# 2. Deploy (single addpkg tx; -max-deposit caps the storage deposit):
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your g1 address>/kumpulpot" \
  -pkgdir ./kumpulpot \
  -gas-fee 60000ugnot -gas-wanted 50000000 -max-deposit 3000000ugnot \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
# 3. Wait a few seconds for the package to be enabled, then run the
#    CreatePot / Pledge / Claim / Refund commands above against it.
```

If `addpkg` fails with `has not signed the required CLA`, sign once at `r/sys/cla` and retry.

## Architecture

```
kumpulpot/
├── gnomod.toml        module path (realm)
├── kumpulpot.gno      escrow logic: CreatePot / Pledge / Claim / Refund / CancelPot + views
├── render.gno         gnoweb pages: pot list, pot detail, leaderboard, help
└── kumpulpot_test.gno unit tests
```

- **State:** pots live in an append-only slice (pot ID = index + 1); each pot carries its own pledge ledger. Iteration is deterministic and the package is dependency-free; at larger scale the same layout maps directly onto `avl.Tree` indexes keyed by pot ID and pledger address.
- **Coin safety:** `Pledge` only accepts direct user calls (`maketx call`) and reads the attached envelope via `unsafe.OriginSend()` — the pairing the Gno security guide prescribes, since the envelope only describes coins that actually landed at the realm for a pure EOA caller. Foreign denoms are rejected so they can never be trapped. Payouts go through `banker.NewBanker(BankerTypeRealmSend)`.
- **Settlement safety:** `Claim`/`Refund` flip state before paying out (checks-effects-interactions), refunds are pull-based, and every transition emits a chain event (`PotCreated`, `Pledged`, `Claimed`, `Refunded`, `PotCancelled`).
- **Rendering:** pure markdown from `Render(path)` — `""` (pot list), `pot/<id>`, `leaderboard`, `help` — with user text escaped so titles can't break tables. The leaderboard counts only live escrowed pledges (claimed pots and refunded pledges drop off).

## How this maps to the judging criteria

| Criterion | Where KumpulPot delivers |
|---|---|
| **Technical (40%)** | Complete escrow lifecycle in one dependency-free realm; cap-with-instant-excess-return, pull-based refunds, checks-effects-interactions payouts, foreign-denom rejection, chain events on every transition; 9/9 unit tests asserting exact payouts and rejection paths; full create→pledge→claim→refund flow exercised end-to-end on a local devnet and reproducible from this README. |
| **User appeal (20%)** | Solves a real, everyday problem — collecting shared money without trusting a treasurer. Zero-install UX: the realm renders its own gnoweb frontend with progress bars, pledger tables and one-click Actions; anyone with a g1 address can create or join a pot in under a minute. |
| **Creativity (20%)** | “Arisan-style” community gathering reimagined as trustless escrow: the cap-and-bounce pledge (a pot can never overfill, excess returns in the same tx) and the two-outcome settlement are enforced by the realm, not by social trust. The leaderboard turns generosity into a friendly public board. |
| **Docs & demo (20%)** | This README (architecture, safety model, test/deploy/run-locally instructions with verified gas values and tx hashes), in-realm `help` page with copy-paste `gnokey` examples, and a ≤3-minute demo video walking the full lifecycle. |

## Screenshots

The demo video shows the live gnoweb pages: the pot list with progress bars, a funded pot page (`goal-met`, 100%), the leaderboard, and the settled `claimed` / `refunded` states. The same pages render directly at the deployment link above.

## Roadmap

- GRC20-denominated pots (pledge any registered token)
- Recurring pots (monthly community dues with automatic rollover)
- Milestone pots (staged release against community-approved milestones)
- `avl.Tree` storage + pagination for thousands of pots
- Mainnet deployment after testnet soak

## License

MIT
