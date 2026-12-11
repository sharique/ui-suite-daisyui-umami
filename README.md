# UI Suite Umami recipes

**Goal:** attempt to rebuild the Umami demo site using UI Suite DaisyUI, without custom theming.

It is the `demo_umami` profile rebuilt as Drupal recipes. It is rendered only with the `ui_suite_daisyui`
theme, Display Builder and UI Patterns: no Umami theme, and Layout Builder is not used (the module is
enabled only because core `navigation` depends on it).

## Apply

```bash
drush recipe:apply recipes/ui-suite-daisyui-umami/ui_suite_umami_starter
drush cr
```

Apply to a **minimal** install. English and Spanish, with the demo content, are included.

| Recipe | What it does |
|---|---|
| `ui_suite_umami_starter` | Top level: themes (`ui_suite_daisyui` default, `gin` admin), site settings, the Umami palette as daisyUI CSS variables, admin blocks and core admin views |
| `ui_suite_umami_content_model` | Content types, fields, vocabularies, media, image styles, roles, text formats, plain views |
| `ui_suite_umami_displays` | Display Builder page layouts and entity displays (cards, full pages) using daisyUI components |
| `ui_suite_umami_content` | The demo content (articles, recipes, terms, media, blocks, users without passwords), English and Spanish |
| `ui_suite_umami_multilingual` | English and Spanish: language negotiation and content translation |

Each sub-recipe also applies alone (displays alone leaves the banner and promo blocks broken until the content
recipe has been applied).

## Requirements

- Drupal core 11.4+, and these projects (development branches at the time of writing): `ui_suite_daisyui`
  5.0.x, `display_builder` 1.0.x, `ui_patterns` 2.0.x, `ui_icons`, `ui_skins`, `ui_styles`, `gin` 5.
- The language switcher in the header needs the `language_switcher` UI Patterns source, which
  [ui_patterns MR !612](https://git.drupalcode.org/project/ui_patterns/-/merge_requests/612) adds. Until that is
  merged into the `ui_patterns` release you use, apply the MR to `ui_patterns`. Without it the header navbar's menu
  has no language links.
- The Heroicons library at `/libraries/heroicons` (the theme's `hero_solid_16` icon pack): the `npm-asset/heroicons`
  package via asset-packagist, or copy `heroicons@2.2.0` there. Without it the icons on the cards render empty.
- The `local/*` package names in the `composer.json` files only resolve through Composer `path` repositories.

## Things to know

- The recipes list is `/our-recipes`, not `/recipes`: a top-level `recipes/` folder in the web root makes the web
  server answer 403 for `/recipes/`. Recipe pages keep their `/recipes/<name>` aliases.
- Recipes install modules and themes without their config entities, so core config the site needs (view modes,
  menus, locked languages, gin blocks, admin views and actions) is imported explicitly.
- `strict:` lists in the recipes cover only their own config; a host site that has different versions of those
  files makes the recipe stop with `RecipePreExistingConfigException`. The displays recipe is `strict: false`, so
  a re-apply never overwrites displays edited in Display Builder.
- Spanish interface strings are not imported (only the content is translated).
- The demo content and images are from the Umami profile (CC BY-SA 4.0, see `ui_suite_umami_content/LICENCE.txt`).

## Color palette

The Umami theme hard-codes its colors in CSS (it has no CSS variables), so the recipe maps them to
daisyUI / UI Skins CSS variables.

How it works:

- `ui_suite_umami_starter/recipe.yml` sets the values in the `ui_suite_daisyui.settings` theme setting
  (`third_party_settings.ui_skins.css_variables.<name>.:root`).
- UI Skins prints every saved value as `--<name>: <value>` in an inline `<style>` on `:root`, so a variable
  works as soon as it is saved, even if the theme has no definition for it. A definition (a `category`, a
  `label`) only adds the field to the theme settings form.
- `ui_suite_umami_starter/ui_suite_daisyui.ui_skins.css_variables.yml` holds the same values as a
  **reference** definition file. To get the fields in the form, copy it into a subtheme. The recipe does not
  need it.

daisyUI colors (set from Umami's palette):

| Variable | Value | Umami use |
|---|---|---|
| `color-primary` / `-content` | `#008068` / `#ffffff` | Brand green |
| `color-secondary` / `-content` | `#fcece7` / `#464646` | Pale pink |
| `color-accent` / `-content` | `#da3c13` / `#ffffff` | Orange red |
| `color-neutral` / `-content` | `#464646` / `#fbf5ee` | Dark grey, cream |
| `color-base-100` / `-200` / `-300` | `#ffffff` / `#fbf5ee` / `#e6eee0` | Page, cream, light green |
| `color-base-content` | `#464646` | Body text |
| `color-info`, `color-success`, `color-error` | `#0094f0`, `#008068`, `#cc2a00` | Messages and links |
| `color-warning` / `-content` | `#e09600` / `#000000` | Password strength "fair". The content color is a choice (Umami defines none); black gives about 8.5:1 contrast |

Colors Umami uses that daisyUI has no variable for (added as custom variables):

| Variable | Value | Umami source |
|---|---|---|
| `color-recipe-collections-bg` | `#767775` | Recipe collections block background, the band above the footer. Umami also uses it for form item borders and disabled buttons (`blocks/recipe-collections`, `forms/form-items.css`, `forms/buttons.css`). Renamed from `color-base-800` |
| `color-muted` | `#5f635d` | Footer background and card labels (`regions/footer`, `card`) |
| `color-button-primary` | `#d93760` | Primary button (`forms/buttons.css`) |
| `color-border-soft` | `#eec2cb` | Recipe ingredient and instruction list borders (`fields/ingredients.css`, `recipe-instruction.css`) |
| `color-message-status-border` | `#cbdebc` | Status message border (its background is `color-base-300`) |
| `color-message-warning-bg` / `-border` | `#fcf1d4` / `#fae2a4` | Warning message (`messages/messages.css`) |
| `color-message-error-bg` / `-border` | `#f9e6eb` / `#f8c8d5` | Error message |

These custom variables are only **defined**: nothing in the theme uses them yet, and Tailwind has no
`bg-muted` style class for them. Use `var(--color-muted)` in CSS, or map them in the theme, to apply them.

More Umami colors, one variable each (the list of every color the recipe sets is `recipe.yml`):

| Variable | Value | Umami source |
|---|---|---|
| `color-blockquote-bg` | `#f4f2e9` | Blockquote background (`base.css`) |
| `color-help-bg` | `#eef5f9` | Help block (`blocks/help`) |
| `color-node-unpublished-bg` | `#fff4f4` | Unpublished content (Classy `node.css`) |
| `color-border-light` | `#cccccc` | Details and dialog borders (Classy `details.css`, `dialog.css`) |
| `color-border-divider` | `#e8e8e8` | Dropbutton dividers (Classy `dropbutton.css`) |
| `color-dialog-bg` | `#f3f4ee` | Dialog background |
| `color-progress-track` / `color-progress-bar` | `#f2f1eb` / `#007ecc` | Progress bar (Classy `progress.css`) |
| `color-strength-track` | `#ebeae4` | Password strength meter background (`user/user.css`) |
| `color-strength-weak` / `-good` / `-strong` | `#e62600` / `#0074bd` / `#77b259` | Password strength. "Fair" uses `color-warning` |
| `color-password-suggestions-border` | `#b4b4b4` | Password suggestions box |
| `color-password-match-ok` / `-error` | `#325e1c` / `#a51b00` | Password confirmation text |

Still not imported: the colors inside the badge and burger SVG icons, translucent black overlays
(`rgb(0 0 0 / x)`), and one-off values used once or twice with no clear role (`#444`, `#ebebeb`, `#e7e7df`,
`#fdfcf9`, `#f0f0f0`, `#fffff0`). Add them the same way if you need them.

To add or change a color: edit the value in `recipe.yml` and in the reference file, then apply the recipe,
or set it on an existing site with
`drush config:set ui_suite_daisyui.settings third_party_settings.ui_skins.css_variables.<name> '{":root": "#xxxxxx"}' --input-format=yaml`
and run `drush cr`.
