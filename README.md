# 🍲 KumpulPot

**Community group-funding escrow on Gno.land — all-or-nothing, no admin, no fees.**

"Kumpul" is Indonesian for *gather together*. KumpulPot lets a community gather small pledges toward one shared goal: a neighbourhood repair fund, a team gift, a class project, a relief drive. The escrow rules are enforced by the realm itself:

1. Anyone creates a pot — title, beneficiary, funding goal, deadline.
2. Anyone pledges GNOT into the pot before the deadline. Pledges are **capped at the remaining goal**; any excess bounces back in the same transaction, so a pot can never overfill.
3. After the deadline exactly one outcome is possible:
   - **Goal met** → the beneficiary claims everything raised.
   - **Goal missed** → every pledger withdraws their own pledge back (pull-based refunds, so nobody's money depends on anyone else).

There is no admin key, no fee and no pause switch. Once a pot holds pledges, only `Claim` or `Refund` can settle it.

Built for the **Gnome Tavern Hackathon** (Gno.land × DoraHacks, Nov–Dec 2026).

## Live deployment (Gno.land testnet, Onyx)

- **Realm:** `gno.land/r/g1m8s6pexseztjm9ncfdr56vrxjmfp824rl343mr/kumpulpot`
- **gnoweb:** https://onyx.testnets.gno.land/r/g1m8s6pexseztjm9ncfdr56vrxjmfp824rl343mr/kumpulpot
- **Deploy tx:** _recorded in the repo history / submission notes_

The realm is its own frontend: the gnoweb **Content** tab renders the pot list, per-pot pages with live progress bars and pledger tables, a top-pledgers leaderboard and a help page. The **Actions** tab exposes every function below with a ready-to-run `gnokey` command.

## Functions

| Function | Who | What |
|---|---|---|
| `CreatePot(title, description, beneficiary, goalUgnot, deadlineUnix)` | anyone | Open a pot; returns its ID (from 1) |
| `Pledge(potID)` + ugnot attached | anyone | Pledge into an open pot (capped at remaining goal, excess returned instantly) |
| `Claim(potID)` | beneficiary | After the deadline, if the goal was met |
| `Refund(potID)` | each pledger | After the deadline, if the goal was missed |
| `CancelPot(potID)` | creator | Only before the first pledge |
| `PotCount()` · `Status(id)` · `PledgeOf(id, addr)` · `PotInfo(id)` | anyone | Read-only views |

Amounts are in **ugnot** (1 GNOT = 1,000,000 ugnot). Deadlines are unix seconds (UTC). Pot statuses: `open`, `goal-met`, `claimable`, `claimed`, `refundable`, `cancelled`.

## Try it with gnokey

```bash
# 1. Create a pot: 5 GNOT goal for a community garden
gnokey maketx call \
  -pkgpath "gno.land/r/g1m8s6pexseztjm9ncfdr56vrxjmfp824rl343mr/kumpulpot" \
  -func CreatePot \
  -args "Community garden tools" -args "Shared tools for the RT garden" \
  -args <beneficiary g1 address> -args 5000000 -args <deadline unix> \
  -gas-fee 2000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# 2. Pledge 1 GNOT into pot 1
gnokey maketx call -pkgpath ".../kumpulpot" -func Pledge -args 1 \
  -send 1000000ugnot ... <your-key>

# 3. After the deadline: beneficiary claims (goal met) or pledgers refund
gnokey maketx call -pkgpath ".../kumpulpot" -func Claim -args 1 ... <beneficiary-key>
gnokey maketx call -pkgpath ".../kumpulpot" -func Refund -args 1 ... <pledger-key>
```

## Run the tests

Requires the Gno toolchain (developed against **gno v1.8.1**):

```bash
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
cd kumpulpot
gno test -v .
```

9 tests cover: pot creation + validation, pledge → goal-met → claim (exact payout asserted), pledge capping with same-tx excess return, missed-goal pull refunds (including merged repeat pledges and double-refund rejection), edge cases (zero pledge, foreign denoms, unknown pot, pledge after deadline), creator cancel rules, all Render pages + leaderboard ordering, and GNOT formatting.

## Run it locally

```bash
cd kumpulpot
gnodev .   # local devnet with hot reload + gnoweb UI; keys are pre-funded
```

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
- **Rendering:** pure markdown from `Render(path)` — `""` (pot list), `pot/<id>`, `leaderboard`, `help` — with user text escaped so titles can't break tables.

## Screenshots

_Live gnoweb captures are in the demo video; the pot list, a funded pot page and the leaderboard render directly at the deployment link above._

## Roadmap

- GRC20-denominated pots (pledge any registered token)
- Recurring pots (monthly community dues with automatic rollover)
- Milestone pots (staged release against community-approved milestones)
- `avl.Tree` storage + pagination for thousands of pots
- Mainnet deployment after testnet soak

## License

MIT
