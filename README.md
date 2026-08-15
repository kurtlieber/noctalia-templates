# noctalia-templates

Community-shaped [Noctalia](https://github.com/noctalia-dev/noctalia) v5 app
templates. Each top-level directory is one catalog id and can be copied into a
PR against [noctalia-dev/community-templates](https://github.com/noctalia-dev/community-templates).

This repo is a **staging** copy. It is **not** submitted upstream yet.

Live host copies used by this machine stay in the dotfiles stow package
(`system-configs/noctalia/.config/noctalia/templates/`). Those user-template
entries keep host-only hook paths. This repo is the portable export.

## Templates

| Id | App | Category | What it themes |
|---|---|---|---|
| [`brave/`](brave/) | Brave | browser | Chrome theme pack (tabs, toolbar, NTP, omnibox) |
| [`herdr/`](herdr/) | Herdr | terminal | `[theme]` / `[theme.custom]` in `config.toml` |

## Layout

Matches the community repo: one directory per app, named after the id.

```
brave/
  template.toml     # [catalog.brave] + [templates.brave]
  manifest.json     # input, Noctalia template syntax
  apply.sh          # optional post-render hook
  README.md         # first-time click-through + limits
```

`{{ config_dir }}` in a **community** `post_hook` is the cached template folder,
so hooks are `bash '{{ config_dir }}/apply.sh' {{ mode }}`. That is **not**
the same as a user template, where `{{ config_dir }}` is `~/.config/noctalia`.

## Test as a user template

You do not need a fork of the shell. Point Noctalia at a working copy:

```toml
[theme.templates.user.brave]
input_path  = "~/source/noctalia-templates/brave/manifest.json"
output_path = "$XDG_CACHE_HOME/noctalia/brave-theme/manifest.json"
post_hook   = "bash '~/source/noctalia-templates/brave/apply.sh' {{ mode }}"
```

Then:

```sh
noctalia theme --list-templates
noctalia msg templates-apply
python3 .github/workflows/validate-templates.py
```

Test dark and light. Apply twice to prove the hook is idempotent.

## Validate

CI runs the same script as upstream:

```sh
python3 .github/workflows/validate-templates.py
```

## Submit later (do not do this automatically)

When a template is ready:

1. Fork `noctalia-dev/community-templates`.
2. Copy **one** app directory (`brave/` *or* `herdr/`) onto `main`.
3. Open **one PR per app**.
4. Fill [their PR template](https://github.com/noctalia-dev/community-templates/blob/main/.github/PULL_REQUEST_TEMPLATE.md): screenshot, app version, dark/light/idempotent checks.

Do not open that PR unless the user asks.

## Docs

- [community-templates README](https://github.com/noctalia-dev/community-templates)
- [App theming](https://docs.noctalia.dev/noctalia/theming/app-theming/)
- [Template reference](https://docs.noctalia.dev/noctalia/theming/templates/)
