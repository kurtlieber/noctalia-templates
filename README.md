# noctalia-templates

[Noctalia](https://github.com/noctalia-dev/noctalia) v5 templates that keep other
apps on the same palette as the shell. When the theme changes, Noctalia renders
each enabled template and writes the result into that app's config.

These follow the same layout as
[noctalia-dev/community-templates](https://github.com/noctalia-dev/community-templates).

## Templates

| Id | App | Category | What it themes |
|---|---|---|---|
| [`brave/`](brave/) | Brave | browser | Chrome theme pack: tabs, toolbar, frame, NTP, omnibox |
| [`herdr/`](herdr/) | Herdr | terminal | `[theme]` / `[theme.custom]` in `~/.config/herdr/config.toml` |

Each directory is one catalog id:

```
brave/
  template.toml     # catalog entry + where the file is rendered
  manifest.json     # input, in Noctalia template syntax
  apply.sh          # optional hook, run after the render
  README.md         # first-time setup and limits
```

## How a template works

1. Noctalia fills `{{ colors.<role>.default.<fmt> }}` tokens from the active palette.
2. The rendered file lands at `output_path` in `template.toml`.
3. If the app still needs a pointer, import, reload, or extra files, `post_hook`
   runs `apply.sh`.

`{{ config_dir }}` in a hook is **this template's own directory** (the copy
Noctalia cached), so hooks look like:

```toml
post_hook = "bash '{{ config_dir }}/apply.sh' {{ mode }}"
```

`{{ mode }}` is `dark` or `light`.

## Use as a user template

Point Noctalia at a clone of this repo in `~/.config/noctalia/config.toml`
(or another `*.toml` next to it):

```toml
[theme.templates.user.brave]
input_path  = "~/src/noctalia-templates/brave/manifest.json"
output_path = "$XDG_CACHE_HOME/noctalia/brave-theme/manifest.json"
post_hook   = "bash '~/src/noctalia-templates/brave/apply.sh' {{ mode }}"

[theme.templates.user.herdr]
input_path  = "~/src/noctalia-templates/herdr/theme.toml"
output_path = "$XDG_CACHE_HOME/noctalia/herdr/theme.toml"
post_hook   = "bash '~/src/noctalia-templates/herdr/apply.sh' {{ mode }}"
```

Then:

```sh
noctalia theme --list-templates
noctalia msg templates-apply
```

Confirm each id shows as `user`. Change the palette, or apply twice, and check
the app. First-time click-through (Brave: load unpacked) is in each template's
README.

A user template's `{{ config_dir }}` is `~/.config/noctalia`, which is why the
hook above uses a full path to `apply.sh`. Once a template is enabled from the
community catalog, Noctalia resolves `{{ config_dir }}` to the cached template
folder instead.

## Docs

- [App theming](https://docs.noctalia.dev/noctalia/theming/app-theming/)
- [Template reference](https://docs.noctalia.dev/noctalia/theming/templates/)
- [community-templates](https://github.com/noctalia-dev/community-templates)
