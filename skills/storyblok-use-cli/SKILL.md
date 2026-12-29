---
name: storyblok-use-cli
description:
  Use when driving Storyblok through the Storyblok CLI — code-driven schema,
  content migrations, finding, creating, editing or deleting stories, managing
  languages, preview URLs or webhooks, bulk pull/push of stories, components,
  assets or datasources, or scaffolding a project.
---

# Work with Storyblok through the CLI

## Running it

Resolve the binary once: `node_modules/.bin/storyblok`, else the package
manager's exec (`pnpm exec`, `npx`), else a global `storyblok`. A one-off in a
project that does not depend on it can run through `pnpm dlx storyblok` or
`npx -y storyblok` — no install needed.

Most commands work against one space. Set it once in `storyblok.config.ts`
(`space`) and every command picks it up; otherwise pass `--space <id>` on each.
Offline commands — `schema validate` among them — take no space at all.

Space-to-space is the exception: `push` and `migrations run` read their local
files from `--from <id>` when it is given, and from `--space` otherwise.

Prefer flags over prompts: every unset option a command needs becomes an
interactive question you cannot answer. Add `--verbose` when a command fails.

`unknown command`, or `Invalid command` above the general help, means the
installed CLI predates the command: the record commands below need 4.35 or later
(`storyblok --vers`). Run that one command through `npx -y storyblok@latest`; it
uses the same session. Leave the project's own version alone unless the user
asks for the upgrade.

## Region

Never ask for it. What decides it is how the user logged in:

- **OAuth login** — each request goes to the region the space id encodes, so one
  login covers eu, us, ca and ap; cn needs a token. A space the login does not
  cover is refused before any request, with an error that names the login
  command to run. Hand that command to the user.
- **Personal access token** — every command runs against the region of the
  session: `STORYBLOK_REGION`, or `~/.storyblok/credentials.json`, falling back
  to `eu`. Neither `--region` nor the config file can retarget it. A token wins
  over an OAuth login when both exist.

With a token, check the region when a command answers
`HTTP 404 ["This record could not be found"]`: a wrong region says that, and so
do a wrong space id and a deleted space, naming no region either way.
`storyblok user` ends with `… on <region> region`; compare it with the region
the space id encodes. Under an OAuth login the two may differ and nothing is
wrong. `ls -l ~/.storyblok` tells which login it is without reading a secret:
`oauth.json` is there, and `credentials.json` is missing or only a few bytes
long.

| Space id                  | Region                                                           |
| ------------------------- | ---------------------------------------------------------------- |
| ≥ 2⁴⁸ (`281474976710656`) | bits 48–52: `0`/`1` → eu, `2` → us, `3` → ca, `4` → ap, `6` → cn |
| < 1000000                 | eu (legacy `cn` shares this range)                               |
| < 2000000                 | us                                                               |
| < 3000000                 | ca                                                               |
| < 4000000                 | ap                                                               |

On a mismatch, stop and hand it to the user: `storyblok logout` then
`storyblok login` into that region, or `STORYBLOK_REGION=<region>` with a token
from it. Never attempt the login and never ask for a token.

`--region` only carries where there is no session to override it:
`storyblok create --token <token> --region <region>` writes the region into the
generated project.

## Auth

`storyblok user` reports the session. When it reports one, every command is
already authenticated and there is nothing for you to do.

With no session, ask the user to run `storyblok login --oauth` themselves: it
opens their browser for consent, and there is no token to create or paste. For a
space in cn, or a CLI older than 4.32, it is `storyblok login`, a chain of
interactive prompts ending in a password, an OTP or a pasted token. You can
complete neither. Re-check afterwards.

## Schema as code

The only way to manage a space's schema from the repo. Definitions come from
`@storyblok/schema`; `storyblok-model-content` owns how to write them.

| Command                                           | Does                                                                                                                              |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `schema init --space <id> --out-dir src/schema`   | One-time bootstrap of TypeScript definitions from a space. Refuses a non-empty directory.                                         |
| `schema validate <entry-file>`                    | Static check — offline, no login, no space. Run it before every push.                                                             |
| `schema push <entry-file> --space <id> --dry-run` | The diff. Always this before the real push.                                                                                       |
| `schema push <entry-file> --space <id>`           | Apply. Scaffolds migrations for breaking changes (`--no-migrations` to skip) and writes component JSON (`--no-write-components`). |
| `schema rollback [changeset-file] --space <id>`   | Undo a push from its changeset.                                                                                                   |

## Records: read and change them in place

These commands work on the space directly, with no local files to pull first.

| Command                                      | For                                                                                                         |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `stories find [text]`                        | Select stories: by path, block, field, tag, date, publish status, reference. Its `--help` lists the filters |
| `stories get/create/update/delete`           | One story by id, uuid or full slug, or many from a file                                                     |
| `languages list/get/create/update/delete`    | The space's languages, by code. The default language is not in the list                                     |
| `preview-urls list/get/create/update/delete` | The Visual Editor's preview URLs, by name. The default one is not in the list                               |
| `webhooks list/get/create/update/delete`     | Webhooks, by id or name. Secrets never appear in the output                                                 |

They share their flags:

- `--set <field>=<value>` changes one field, and for a story also one value in
  its content: `--set content.body.0.title="Hello"`. `--unset` clears one,
  `--data <json>` merges an object.
- `-` in place of the target reads records from stdin, one JSON object per line,
  which is what `find`, `get` and `list` print when piped.
- `--if-not-exists` on `create` and `--if-exists` on `delete` let a rerun pass.
- `stories create --parents` creates the missing folders of the full slug.
- `--publish` on `stories create/update` publishes what that run writes. A story
  it had nothing to change on is not published.
- `stories update --release <id>` changes the content a release holds and leaves
  the story outside it alone.

Unlike a push, these report through the exit code: `0` everything written or
skipped, `1` at least one record failed, `2` the command could not run as
called. Errors arrive on stderr as one JSON object per line.

### Many stories at once

Save the selection to a file, preview, then write. Never pipe `stories find`
straight into a write: the write starts before the search ends, so the search
can miss stories the write has already changed.

```bash
storyblok stories find --starts-with blog/ --entry-type story --space <id> > selection.jsonl
storyblok stories update --set content.featured=true --dry-run --space <id> - < selection.jsonl
storyblok stories update --set content.featured=true --space <id> - < selection.jsonl
```

- `find` returns folders too. Pass `--entry-type story` unless they are meant.
- A record whose story someone changed since it was read fails. Run `find` again
  and repeat; do not reach for `--force`, which discards their change.
- `stories create` keeps references as they are, so stories copied from another
  space still link to that space. When they reference each other or assets, use
  `stories pull` and `stories push --from`, which map the ids.
- `languages` and `preview-urls` live in one list on the space. Run writes to
  the same space one after another; parallel ones can overwrite each other while
  both report success.

## Everything else

| Command                                 | For                                                                                                                           |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `stories pull/push`, `stories validate` | Story content as local files: to review or commit it, or to copy it to another space with its references                      |
| `components pull/push`                  | Component schemas as local JSON, including space-to-space                                                                     |
| `datasources pull/push/delete`          | Datasources and their entries                                                                                                 |
| `assets pull/push`, `assets transfer`   | Bulk assets; `transfer` moves them between spaces                                                                             |
| `migrations generate/run/rollback`      | Transform content in existing stories after a schema change                                                                   |
| `types generate`                        | TypeScript definitions from a space's components. Not in schema-as-code mode — types come from `Schema<typeof schema>` there. |
| `create [project-path]`                 | Scaffold a new project from an official template                                                                              |

`migrations run` refuses to start while the space has a pending release, because
deploying that release would overwrite the migrated stories. A dry run only
warns. `--releases all`, or `--releases <id>,<id>`, migrates the content of
those releases in the same run and never publishes it. Tell the user which
releases the command named and let them choose: include them, deploy them first,
or run without them (`--allow-pending-releases`). Never pass that last one on
your own.

There is no delete for assets, and none for components outside
`schema push --delete`. Where the CLI has no command for the job, take the next
best available approach.

## How a push maps ids

`stories push` treats the ids in local files as placeholders and maps them onto
the space, so hand-written files push as well as pulled ones. What has to be
right is how they refer to each other.

For a handful of new stories, `stories create <full-slug>` needs none of this:
the slug places the story, and a missing folder is an error instead of a story
at the root.

- Every file needs an `id` and a `uuid`. For a new story, invent both — any
  value unique within the push (`1001`, `author-maya`) does.
- A reference in the content of a story — a multilink's `id`, a richtext story
  link's or an `internal_stories` option's `uuid` — takes the **local** value
  when its target is in the same push and the remote one when it is not.
- **`parent_id` is the exception: it only ever resolves against the push
  itself.** A parent_id that names no file in this push — the folder's real id
  in the space included — is dropped, and the story is created at the root and
  reported as succeeded.
- So to add stories to a folder that already exists, `stories pull` it first:
  the folder's own file joins the push, is matched to the existing folder rather
  than duplicated, and its local `id` is what the children point at.
- Spell `full_slug` out as the full path (`authors/maya`) — it is what orders
  creation, so a parent is created before the stories that name it.
- Pull the components first: with no `.storyblok/components/<space>/`, the push
  aborts.
- `published: true` in a file publishes that story; `--publish` publishes
  everything in the push.
- A failed story does not fail the push. Read the totals rather than the exit
  code, and read the placement back from the space.

### Adding stories to a folder that already exists

1. `components pull`, then `stories pull`.
2. Leave in `.storyblok/stories/<space>/` only the folder's own file and the new
   files you write; move the rest aside. Every file in that directory is pushed,
   and a push rewrites each story from its local copy — so a file you did not
   mean to touch is a remote edit you did not mean to revert.
3. Name each new file `<slug>_<uuid>.json`, matching the uuid inside it. That is
   what a pull writes and what `--cleanup` unlinks; any other name makes the
   push report a failure for a story it created perfectly well.
4. Say what this will change (see **Before a write**), dry-run, then push with
   `--cleanup`. It deletes the local files the push contained — local files
   only, nothing in the space — so no invented id is left to collide with what a
   later pull writes under the real one.
5. Read back where the new stories landed — a story created at the root is
   reported as succeeded. `stories find --starts-with <folder>/ --skip-content`
   answers that without pulling the space again.

Leave `.storyblok/stories/<space>/manifest.jsonl` alone. It records which story
each local id created, and that is what makes a second push of the same files an
update instead of a second copy. Keep it and invented ids stay safe to re-push;
delete it, or renumber the local ids, and the next push duplicates everything.

## Files

`.storyblok/` holds what the CLI pulls and pushes — `components/`, `stories/`,
`datasources/`, `migrations/`. `storyblok.config.ts` sets defaults through
`defineConfig` from `storyblok/config`. Code-driven schema definitions are
project source and live in the source root (`src/schema/`), not here.

## Before a write

State what will change before the first write of the task, and run `--dry-run`
wherever it exists — with the same flags as the real run, or the preview is of a
different command.

A dry run prints what a real run prints — the same per-story lines, the same
`succeeded` totals — behind a warning at the top saying nothing was written. For
`stories push` nothing reaches the API at all: the ids it echoes back are your
local ones, no parent is resolved against the space.

Destructive — each needs its own explicit confirmation naming what is lost, and
never runs unattended:

- `schema push --delete` — deletes remote components and datasources absent from
  the local schema.
- `stories delete` — a deleted story moves to the trash, where the user can
  restore it in the Storyblok UI; say so. Other stories may still link to it:
  `--if-unreferenced` skips those. `--recursive` takes everything in a folder.
- `languages delete`, `preview-urls delete`, `webhooks delete` — nothing moves
  to the trash. A deleted language leaves its translated values in the stories.
- `stories update` from a file, and `--publish` on any command — many stories
  change, or go live, at once.
- `migrations run` — rewrites content in existing stories, and in releases with
  `--releases`. Dry-run and read the diff first.
- `stories push`, `components push` — overwrite remote entities with local
  files, so a stale local copy silently reverts remote edits.
- `datasources delete`.

The delete commands refuse to run without `--yes` when no terminal can answer
their prompt, which is always the case for you. `--yes` passes on a confirmation
the user gave; it never replaces one.

Report what changed from the command's own output.

## Beyond this page

`storyblok <command> --help` outranks this file whenever they disagree.

Each command has its own reference page, at the command's own path:
`stories push` is <https://www.storyblok.com/docs/tooling/cli/stories/push.md>.
Fetch that page for a command's complete flag list. When no single command's
page answers the question, the index,
<https://www.storyblok.com/docs/tooling/cli.md>, lists every page, including
`setup` (`storyblok.config.ts`) and `global-options`.
