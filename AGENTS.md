# AGENTS.md — plugin-medusa

> **Start at the roadmap and board on [lemonfiber.app](https://lemonfiber.app),
> rendered from the report of where every unreleased version stands. Then the
> rules** every repository shares:
> [working in the repositories](https://github.com/lemonfiber/spec/blob/main/50-governance/working-in-the-repositories.md)
> and [the rules for agents](https://github.com/lemonfiber/spec/blob/main/50-governance/ai-contributors.md).
> This file holds only what is true of this repository.

## What this repo is

Medusa as a first-party lemonfiber plugin: `plugin.toml` and the adapter that
speaks the `indexer.pull@1` and `library.curate@1` contracts in front of Medusa,
the second curator of series, which stands in for Sonarr where `F14-R14` proves
`library.curate` by a substitute. The adapter is the Rust crate at the root,
built on `lemonfiber-adapter-kit` from the core at the commit `Cargo.toml` pins,
into the image the `Dockerfile` builds. `release.yml` publishes that image from
every commit on `main` and from the train's tag. `plugin.toml` runs Medusa beside
the adapter, `medusa-adapter`, which `fronts` it, and the conformance recordings
under `conformance/` are the adapter's answers.

The adapter asks Medusa's API v2, the one Medusa's own interface drives, with the
key lemonfiber minted. Where that API has no answer, as for testing a download
client, it signs in to Medusa's own pages with the account lemonfiber minted and
asks the page Medusa's interface asks. Medusa holds one Usenet client and one
torrent client, named `nzb` and `torrent`; what it has in flight is read from its
history and the state its download handler reads from each client.

## The rules you cannot break

- **The plugin id is the service's id** (`ARCH-R266`). The container, the
  configuration directory, the settings and the journal keep their names.
- **Its proofs' recordings sit under `recordings/medusa/`**, and its starting
  files under `config/medusa/` (`ARCH-R271`).
- **Every service declares `reaches` and `asks_for`** (`ARCH-R270`).
- **The reader is spec's `first-party-plugin` workflow's,** and lemonfiber
  records the recordings itself. There is no Python here.
- **No `unwrap`, `expect`, `panic` or indexing** outside tests. The lints in
  `Cargo.toml` are the core's.
- **The adapter never writes its credentials.** Medusa takes neither its key nor
  its account from its environment, so lemonfiber mints all three and writes them
  into `config/medusa/config.ini` before Medusa first starts (`ARCH-R315`,
  `ARCH-R316`, `ARCH-R318`), and into the adapter's `upstream.json` as `api_key`,
  `username` and `password` (`ARCH-R317`); the adapter reads them for every call
  and never logs them.
- **Medusa never starts without its account.** A Medusa with no account on its
  own pages hands its key to anybody at `/getkey/` and answers its API to an
  empty sign-in, which the proof `medusa.keeps-its-key` holds the pinned image to.
- **Medusa pulls its indexers from Prowlarr and from NZBHydra2,** named in the
  servarr and nzbhydra2 APIs (`ARCH-R332`, `ARCH-R333`). Medusa copies Prowlarr's
  indexers once and never reads them again, so `aggregators` lists the link only
  while Medusa holds exactly what Prowlarr holds, and `add_aggregator` adds and
  switches on what is missing, removes what Prowlarr lost, and gives every
  provider Prowlarr's key. A Prowlarr Medusa cannot reach is not listed, so the
  link is asked for again with the address and key the core holds, and is refused
  if Medusa still cannot reach it. A provider removed over Medusa's API returns
  after a restart switched off and with no address, because Medusa keeps its name
  in its settings; a provider with no address counts as nothing it pulls from.
  A provider the adapter adds is switched on for daily, backlog and manual
  searches, searches every TV category Prowlarr gives Sonarr (5000, 5010, 5020,
  5030, 5040, 5045 and 5050) besides those Medusa gives it, and keeps Medusa's
  episode search mode with its fallback on, so a season Medusa finds no episode
  release of is searched again as a season pack.
- **The adapter is ready once Medusa's API says which release it runs.** On a busy
  machine Medusa shows its sign-in page while that call still outlasts the adapter's
  time limit, so the sign-in page does not decide it.
- **The request gate's key opens the request operations alone** (`ARCH-R386`): the
  kit reads `request.key` beside the adapter's configuration on every request. A
  series is named by its TheTVDB id, which is also the adapter's id for it
  (`ARCH-R385`). `catalogued` answers a series Medusa holds, and otherwise none,
  since Medusa's API looks a series up by name alone, unless
  `medusa:thetvdb-lookup` names a lookup (`src/lookup.rs`): `tvmaze` has
  `src/tvmaze.rs` ask TVmaze's public API, with no key, which show has the TheTVDB
  id and then that show with its episodes, counting each season's numbered ones;
  `on` and `on-with-pin` have `src/thetvdb.rs` ask TheTVDB's v4 API under the
  operator's own key, and their PIN where the setting says `on-with-pin`, for the
  series' name, year and the episodes of each season. TVmaze's lookup follows no
  redirect: it reads only a show its lookup names at `api.tvmaze.com`, refuses one
  naming another TheTVDB id or no name, and asks again twice, two seconds apart,
  while TVmaze answers `429`. That is the adapter's one request beyond the machine,
  declared in its `reaches` and `asks_for`; it is off by default, and the key Medusa
  ships with is never used. `held_title` never
  asks TheTVDB. `request` adds a series every episode skipped, waits for Medusa's
  show queue to finish adding it, sets what airs later to wanted or skipped as
  asked, and then wants every skipped, ignored or unaired episode of the seasons
  asked; a series it holds is unpaused and has those episodes wanted, and nothing
  else changes. An episode counts as monitored unless it is skipped or ignored, or
  unaired where the series skips what airs later.
- **A release is named by its release name** (`ARCH-R389`): its fingerprint is
  the SHA-256 of the name Medusa's history snatched it as. Medusa has no call that
  takes a download out of its client, so `unqueue` is answered `unsupported`,
  and no download or stuck item names a queue entry, since Medusa holds no queue
  `unqueue` could take. `grab` finds the snatch in the series' history, takes
  that name off Medusa's failed list, starts a manual search for its episode, or
  its season where it was snatched for several, and snatches the offer of that
  name through the page Medusa's interface asks; where nothing snatched or offers
  it, it is `gone`.
- **An import waiting past `IMPORT_STUCK_AFTER_MINUTES` is stuck.** The
  setting `medusa:import-stuck-after` writes it, `60` by default and `0` for never;
  the adapter keeps when it first read each import as waiting, in memory.
- **What Medusa cannot do is answered `unsupported`** (`ARCH-R334`).
- **The core's crates move with the train.** The `rev` in `Cargo.toml` is the
  core commit `targets.toml` names, the same for every `lemonfiber-*` crate.
- **Moving Medusa's digest** means recording every response again against the
  new image in the same change, moving its `tag` with it (`build.rs` reads
  `RELEASE` and `DIGEST` from `plugin.toml`, their one home), and committing the
  `proofs.json` the checks write.

## Checks

```
just ci
```

The gates that need nothing but this tree. The plugin verdict and the
recordings run in CI; `just recordings` takes the recordings again locally, with
Docker.
