AI was used as a tool in the creation of this modpack.

# pond-pack

The Pond's modpack as code, managed with [packwiz](https://packwiz.infra.link/).
Season 4 target: **Minecraft 1.21.1, Fabric**. The pack starts EMPTY and
grows one deliberate commit per mod — the season-3 feasibility report in
`pond-core/reports/` is the curation menu, not a migration list.

## Branch model

| Branch | Meaning |
|---|---|
| `master` | Skeleton + conventions; never deployed |
| `season4-test` | What the test server and staff clients track |
| `season4` | Frozen prod pack, promoted from season4-test |

Promotion is a fast-forward merge: `season4-test` proves a change on the
test server, then `season4` advances to it.

## Adding a mod

    packwiz mr add <slug-or-search>     # Modrinth (preferred)
    packwiz cf add <slug>               # CurseForge fallback
    git add . && git commit

Then check the generated `mods/<name>.pw.toml`: the `[option]`/`side` field
must be correct (`client`, `server`, or `both`). Client-only cosmetics
tagged `both` bloat the server; server-only tools tagged `both` crash thin
clients. packwiz usually infers it from Modrinth metadata — verify anyway.

### `side` is also the pack builder's contract

The Pond's pack builder (`/pack-builder` on the site) reads this repo and
treats the three values as three different promises, so an inferred value is
not good enough:

| `side` | What the site does with it |
|---|---|
| `server` | Never reaches a player. |
| `both` | **Mandatory.** Ships to everyone; not offered as a choice. |
| `client` | **Offered.** Appears as a row a member ticks, and must have a matching entry in pond-core's `config/client-mods.toml`. |

`client` and the catalogue are reconciled in BOTH directions by
`pond-core/tests/client-mods.test.ts`, so a `client` mod added here with no
catalogue entry is a red test rather than an invisible row — and a catalogue
entry with no mod here is too.

Modrinth's own metadata answers a different question than we are asking. It
says whether a mod *can* run on a side, so anything with a server companion —
Jade, AppleSkin, EMI, ModernFix — infers as `both`, which in this repo means
"everybody gets it, nobody chose it". All four are set to `client` by hand.
Adding their server halves is a real server change and a separate decision,
not a side-effect of offering the client mod.

A plain library nobody would ever tick (Fabric API, Cloth Config, YACL) is
`both`, never `client`. That is what keeps it out of the chooser while
guaranteeing it is present: the site models requirements only between mods it
actually offers.

## Client setup (Prism)

1. New Prism instance: Minecraft 1.21.1 + Fabric 0.19.3.
2. Drop `packwiz-installer-bootstrap.jar` into the instance's minecraft dir
   (get it from https://github.com/packwiz/packwiz-installer-bootstrap/releases).
3. Instance Settings -> Custom commands -> Pre-launch command:

       "$INST_JAVA" -jar packwiz-installer-bootstrap.jar <PACK_TOML_URL>

Every launch then syncs the instance to the branch behind that URL —
server-side mods are skipped automatically.

`<PACK_TOML_URL>` must be reachable by players without auth. Until the
hosting decision is made (public repo vs. HTTP off the dedi box), local
testing works with:

    packwiz serve    # serves this working tree at http://localhost:8080/pack.toml

## Server setup

`packwiz-installer` runs the same sync server-side (skipping client-only
mods) before server start. Wiring this into the Pterodactyl egg on the
season-4 test server is pending the feasibility spike (see pond-core spec).

## House rules

- Every mod addition/removal/pin is its own commit with a reason in the
  message. Pack history IS the changelog.
- `packwiz refresh` after any manual edit to a `.pw.toml`.
- Never commit jars; this repo is manifests only.
