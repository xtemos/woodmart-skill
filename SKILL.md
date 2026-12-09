---
name: woodmart-mcp
description: "Use for any work on a WoodMart site through the woodmart MCP abilities (woodmart/*): pages and their Gutenberg blocks or Elementor elements, theme settings and presets, headers and logos, footers, page titles, menus and mega menus, products, attributes and swatches, categories, media, popups, floating blocks, labels, size guides, display conditions, layouts, sliders, sidebars and widgets, checkout fields."
---

# Working with WoodMart via MCP abilities

Everything runs through the MCP adapter: `mcp-adapter-discover-abilities` lists the abilities,
`mcp-adapter-get-ability-info` returns one ability's input schema, `mcp-adapter-execute-ability` runs it.
Read `get-ability-info` before the first call of each ability. The live description, schema, `warnings`,
`hint` and `user_instruction` are authoritative; do not rely on remembered parameter names.

## Where to start

| Task | Start with |
|------|------------|
| Find or list content of any type | `search-content` (`query`, `post_types`); each result has `builder` |
| Title, slug, status, parent, excerpt, featured image, date, author | `update-content` |
| Undo a content change, see older versions | `list-revisions` → `get-revision` (diff with now) → `restore-revision`; undo the restore with its `undo_revision_id` |
| See a draft on the front end (browser tool, no login) | `create-preview-link` |
| Page/post/product/term options (page title, sidebar, product layout…), popup and rule style fields | `get-metaboxes` → `update-metaboxes` |
| Theme setting for the whole site | `list-theme-settings` → `get-theme-setting` → `update-theme-setting(s)` |
| Theme setting only on some pages | preset: `list-theme-settings-presets` → `save-theme-settings-preset` → `update-theme-settings` with `preset_id` |
| Back up Theme Settings before many changes; undo them | `create-theme-settings-backup`; later `list-theme-settings-backups` → `compare-theme-settings-backup` (what differs now) → `update-theme-settings` with the `backup_value` of the settings to restore |
| Site title, tagline, language, home page and posts page; Settings → Media image sizes (then `regenerate-media`) | `get-site-settings` → `update-site-settings` |
| Appearance → Customize (WooCommerce image sizes, store notice, catalog, additional CSS…) | `get-customizer-settings` → `update-customizer-settings` |
| Header, footer, page title: blocks, settings, where it shows | `search-content` → `gutenberg-get-content` / `gutenberg-edit-blocks`; `get-metaboxes` / `update-metaboxes`; `get-display-conditions` / `set-display-conditions`; new: `gutenberg-create-content`; see "Site parts" |
| Custom sidebar | `create-sidebar` → `edit-sidebar-widgets` → `set-display-conditions` |
| Menu items, mega menu | `list-menus` → `get-menu` → `describe-menu-item-settings` → `edit-menu`; `create-menu` (the menu a header shows is an attribute of its menu block) |
| Media | `list-media` first: search the file name; the same `filesize` (and `width`/`height`) is the same file, reuse its id (an upload always makes a new attachment). Else `upload-media` (a URL) or `request-media-upload` (local files); `update-media`, `edit-image`, `regenerate-media` |
| Categories, tags, attributes, swatches | `list-taxonomies` → `list-terms` → `create-term` / `update-term` / `set-object-terms`; `create-product-attribute` / `update-product-attribute` (name, slug, swatch style) |
| Products | `create-simple-product` / `create-variable-product` / `create-external-product` / `create-grouped-product`; `get-product` → `update-product` (WooCommerce fields); `get-product-woodmart-fields` → `update-product-woodmart-fields` (size guide, 360, videos, bundles, variation images); `update-product-variations` |
| Where and when (triggers) a popup, floating block, label, size guide, product tab or Woo rule shows | `get-display-conditions` → `set-display-conditions` |
| Woo rules (discounts, free gifts, delivery, bundles, linked variations) | `create-woo-rule`, then conditions and `update-metaboxes` |
| Layouts (shop, product, cart, blog…) | `list-layout-types` → `create-layout` → `set-layout-conditions` |
| Page content (blocks / elements) | the builder section below |

## Rules for every task

1. **Resolve, never invent.** Every id (post, term, attachment, menu, header, widget) comes from a
   live list/search/get call. If something the user named does not exist (a category, a menu, a size guide),
   say so and offer to create it; do not silently substitute a lookalike.
2. **Reuse before building.** Look for what the site already has (a similar section, content block, menu, image
   in `list-media`) and for a WoodMart demo template (`*-search-templates`) before authoring from scratch.
   A close template with other texts is still the better start: insert it and change only the texts (its demo
   images are copied to the media library). Prefer WoodMart elements (`wd/*` blocks, `wd_*` widgets) over core
   ones when both fit.
3. **Read, then write only the difference.** Read the current state right before a write and send only what
   changes, with the hash that read returned. Where a description says a list is complete or replaces the old
   one (display and layout conditions, `set-object-terms` replace, product `category_ids`), send every entry
   that must remain.
   **Never store a default:** skip values equal to the control's `default` or to what the theme, kit, Theme Settings
   or the element's predefined style already give; remove with `null` (Elementor) or `removeAttributes` (Gutenberg),
   never `""` or `0`. After writing, compare `getComputedStyle` with and without each key at desktop, tablet and
   mobile: no change → remove the key; a change → keep it, even when it looks like a default (`align: start`).
4. **Check before saving.** When an ability has `validate_only`, run it first, then the same call without it.
   Fix every reported error; never resend an unchanged payload. Abilities without `validate_only` (e.g.
   `create-term`, `upload-media`) apply at once and cannot be undone through MCP: finish every lookup and get
   the user's answers before the first of them.
5. **Ask before outward-facing changes** unless the user asked for exactly that: publishing; changing the
   slug, parent or date of published content (moves its URL); publishing a header, footer or page title or
   changing where one shows; assigning a menu location; a base theme setting that changes the whole site. Create new things as drafts, finish content, settings
   and conditions, then publish: popups, floating blocks and labels without conditions show everywhere.
   (A mega menu accepts only a published content block.)
6. **No deletion.** The woodmart abilities cannot delete content, categories and tags, menus, headers, sliders or
   media. Only menu items and widgets (`edit-menu` / `edit-sidebar-widgets`), shipping zones, methods and classes
   (`update-shipping`) and tax rates and classes (`update-taxes`) can be removed: confirm those first. Tell the user
   what to remove in wp-admin; never imitate deletion by blanking content.
7. **Report what really happened.** Relay `warnings` (a moved URL, a preset override, a setting with no
   effect, an empty menu location). List what you could not do as "where → field → value" for the user.
   Check visible changes on the front end at desktop, tablet and mobile widths when you can open the site;
   otherwise ask the user to check them.

If the woodmart MCP is unavailable or every call fails, stop and tell the user the server name and error.
Do not continue through wp-cli, PHP, SQL or hand-built REST calls.

## Design: match the site

1. **Take values from the site, not from taste.** Before authoring a section, read a similar section of the
   site and reuse its spacing, heading sizes, colors and radius; when the site has none, use the closest
   WoodMart template's values.
2. **Inherit globals.** Fonts, colors and rounding come from Theme Settings. On Gutenberg use the block's
   color-variable attribute (`--wd-primary-color`, `--wd-alternative-color`) instead of hex copies. On Elementor
   use the element's color preset where it has one (`wd_button` `color: "primary"`), otherwise a hex value, as
   WoodMart's own Elementor demos do (with V4 on, theme globals: "Elementor V4 containers" rule 7). Set a value
   only where it differs from the global one. Page background: the site's main color in every Theme Settings
   page background (single product included, no preset just to recolor one page); a section gets its own
   background only where it differs, never to repeat the page color.
3. **One spacing system.** Space sections with the bottom margin of the upper one; padding only on blocks
   with a background or border; space items with the container gap.
4. **Theme gap.** The theme leaves 40px between the content and both the header and the footer. For a page
   that must touch the header, set `margin-top: -40` on its first block or container (not under an overlapping
   header: it has no top gap); to touch the footer, `margin-bottom: -40` on the last one. Otherwise leave the gap alone.
5. **No wrapper without a reason** (a background, a column, sticky, its own responsive behavior).
6. **Responsive.** Reduce large headings and spacing on tablet and mobile; 4+ columns become 2 on tablet and
   1 on mobile (or a carousel when there are many items). A fixed px width shrinks by itself where it is capped
   at 100% (Gutenberg custom width, Elementor top-level containers and widgets): set a tablet width there only
   when the layout should change. A nested Elementor container with a px `width` inside a column is not capped:
   give it `width_tablet` 100%, or lay out a wide block with `content_width: "boxed"` and `boxed_width`. No `calc()`,
   `min()` or `clamp()` in width fields, no `<br>` to break lines.
7. **Say what you invented.** Texts, prices, policies or images the user did not give are placeholders:
   list them in the report. Ask for missing images instead of uploading random ones.
8. **Wishlist and Compare.** If the site needs them and the pages do not exist, create them with
   `gutenberg-create-content` or `elementor-create-content` (by the site's builder); then pick them in Theme
   Settings (`wishlist_page`, `compare_page`).

## Page content: choose the builder

- **Existing content:** the `builder` from `search-content` decides. Gutenberg abilities read an Elementor
  page as empty and vice versa, so never edit blind.
- **New content:** Theme Settings decide (`get-theme-setting` `current_builder`: `native` = Gutenberg,
  `external` = the active builder plugin). A wrong-builder write fails with `wd_ai_wrong_builder` and a hint;
  pass an explicit `builder` only when the user asked for that builder.
- **Popups, floating blocks, product tabs, custom labels and size guides** are created only with Gutenberg on every
  site (use the Gutenberg section); a popup, floating block or product tab already built with Elementor is still edited
  with the Elementor abilities. Headers, footers and page titles are always Gutenberg. A size guide's table is the
  `woodmart_sguide` field in `update-metaboxes`.
- There are no WPBakery abilities: never edit a WPBakery page with the Gutenberg or Elementor ones; tell the user.

## Section names

Name every top-level section you add, before queuing it (Gutenberg has no dry run: `wd_ai_unnamed_sections` comes
after the change is queued). Do not rename existing ones unless the user asks; if they ask not to name, ignore the
warning. A name is English, sentence case: purpose + element type ("Hero row", "Full width products section",
"Newsletter flexbox"); the same kind of section gets the same name on every page. Keep the names the theme sets
(`wd/cover` "Banner content", `wd/infobox` "Infobox content", `wd/toggle` "Toggle header", `wd_toggle` "Toggle content",
`wd_nested_carousel` "Slide #N", `wd_tabs_nested` "Tab #N"). Field: Gutenberg `attributes.metadata.name` (`metadata` is
replaced as a whole: send its existing keys too), Elementor v3 `settings._title`, v4 `editor_settings.title`.

## Gutenberg

| Intent | Start with |
|--------|------------|
| Create a page, post, portfolio project, content block, popup, floating block, product tab, label, size guide, header, footer or page title | `gutenberg-create-content` |
| Read a target's block tree | `gutenberg-get-content` |
| Change blocks in a non-empty target | `gutenberg-edit-blocks` |
| Fill an empty target or deliberately rebuild all of it | `gutenberg-replace-content` |
| Discover blocks and their attributes | `gutenberg-list-blocks`, then `gutenberg-describe-block` |
| Reuse a demo section or page | `gutenberg-search-templates`, then `gutenberg-get-template` |

### Block-write rules

Author text in the attribute named by `gutenberg-describe-block`'s `contentAttribute`, not in hand-written
`innerHTML` (existing `innerHTML` is round-trip data). Never put a `blockId` inside `attributes`.

If a deliberate full replacement might touch classic/freeform content outside registered blocks, first read
with `include_raw_content: true`; `block_spec` otherwise cannot represent that content. Do not use full
replacement as a workaround for this limitation.

### Authoring from scratch

For layouts, pass the type's `block_categories` from `list-layout-types` as `category` of `gutenberg-list-blocks`.
`wd/testimonial`, `wd/team-member` and `wd/timeline-item` keep their content in locked inner blocks that
`gutenberg-describe-block` does not show: copy the structure from a library template (`gutenberg-search-templates`,
then `gutenberg-get-template`) or a page that has the block, and change only the texts. Prefer a library template
when it matches the requested section or page; demo images are localized during finalization.

### Site parts: headers, footers, page titles, custom sidebars

Headers (`wd_header`), footers (`wd_footer`) and page titles (`wd_page_title`) are Gutenberg posts; a page shows the one
whose display conditions match it (`get-display-conditions` explains how it is picked). With the legacy Header Builder
header writes fail: follow the error and ask the user before switching.

1. Start from a template when one fits: `list-predefined-templates` shows what each one contains.
2. Headers: run `gutenberg-describe-block` for `wd/header-row` and every `wd/hb-*` block you use and follow their
   `constraints` (rows, desktop/mobile visibility, menu IDs, logo). Name rows by role: "Top bar row", "Main row",
   "Bottom row".
3. Page titles: `wd/page-heading` shows the title of the current page and `wd/breadcrumbs` its path; a `wd/title` text
   is the same on every page.
4. To hide the footer (or header, page title) on one page, add an exclude row for that page to its conditions.
5. Create a header, footer or page title as a draft and check it with `create-preview-link` before conditions and
   publishing (rule 5). A custom sidebar is published at once and has no preview.

### Finalization

Block-content writes are queued: queue every change of a task with the same `batch_id`, call
`gutenberg-finalize-batch` once, and follow `user_instruction` (the AI Block Queue page open in the user's browser
commits it). On `failed`: an item `conflicted` → re-read the target and repeat the edit; otherwise
fix it by `last_error` / `validation_errors`; then queue it again. One pending change per target: cancel an obsolete
non-finalized batch with `gutenberg-delete-pending-batch` before queuing a replacement.

Edit an existing layout's blocks against its `target_id`; do not recreate the layout to change its content.
A portfolio project is content of post type `portfolio` (needs the Portfolio theme option); edit it like a page.

## Elementor

| Intent | Start with |
|--------|------------|
| Create a page, post, portfolio project or content block | `elementor-create-content` |
| Read an element tree | `elementor-get-content` (skeleton with `max_depth: 1` first; `element_id` for one element in full) |
| Discover elements and their controls | `elementor-list-elements` → `elementor-describe-element` |
| Change part of a page | `elementor-edit-elements` (operations + `expected_content_hash`) |
| Fill an empty target or deliberately rebuild all of it | `elementor-replace-content` |
| Document settings (popup size and style, slide `wd_*`, page settings) | `elementor-get-document-settings` → `elementor-update-document-settings` |
| Reuse a demo section or page | `elementor-search-templates` → as is: pass `template_id` to the write; to change it first (texts, number of items): `elementor-get-template`, edit the tree, send it as `elements` |
| Clear Elementor's CSS files and cache (Tools > Clear Files & Data), e.g. when a page renders stale styles | `elementor-clear-cache` |
| Elementor → Settings and Features; the kit id for Site Settings | `elementor-get-settings` → `elementor-update-settings` |

Writes are synchronous: each one validates the whole tree and saves immediately; an invalid tree saves
nothing.

1. **Describe before authoring.** `elementor-describe-element` lists an element's controls (drill down with
   `tab`, `section`, `names`, `prefix`). Never invent element names or control keys. Responsive values use
   the `_tablet` / `_mobile` suffixes it reports (ask for the base name; the suffixed keys are not listed).
2. **Build with `wd_*` widgets.** When `elementor-list-elements` has `e-flexbox`, lay out with V4 containers
   (see "Elementor V4 containers"). With a V3 `container`: an empty `flex_direction` renders as a column; set
   `flex_direction: "row"` for side-by-side items. Child containers in a row share its width equally by themselves
   on desktop and tablet, and on mobile Elementor makes them 100% wide and wraps them. For other proportions
   (40/60) or another tablet layout give the child containers a `%` `width`, as WoodMart demos do (they do not use
   `container_type: "grid"`); add `width_mobile` only for a value other than 100%. On the WoodMart standard the kit
   gives containers no padding; on a site that is not set up yet, run the last section first. Set `padding` only on containers with a background or border.
   `wd_infobox` takes an image or text as its icon, not an icon font.
3. **Set every visible text.** Unset text controls render placeholder defaults (e.g. "Infobox subtitle text",
   "Read more"); give each one a value or `""`.
4. **Use the control's own values.** A switcher takes its `on_value` from `describe-element` (often `"1"`), not
   a generic `"yes"`. A key that is not a control comes back as `wd_ai_unknown_setting`: on classic elements Elementor
   stores it but ignores it, so fix it from the "Did you mean" hint.
   Copy the shape of a value from the control's `default` in `describe-element` (e.g. `padding`:
   `{"unit":"px","top":"0","right":"0","bottom":"35","left":"0","isLinked":false}`).
5. Name every top-level section you add (see "Section names").
6. **Post lists with the blog widget.** Latest posts in a mega menu, footer or sidebar: `wd_blog` with `blog_design: "small"`,
   not a WordPress widget in `wd_sidebar` (it lives in a widget area, not in the page content, and the editor does not show it).

### Elementor V4 containers

Lay out with V4 `e-flexbox` containers (`e-grid` only when the user asks for it); everything inside stays V3 (`wd_*` and classic widgets),
except the V4 off-canvas element. Style V4 containers with local `styles` (shape in `elementor-describe-element`).

1. **Stacked widgets:** `e-flexbox` with `flex-direction` `column` (a default `e-flexbox` is a row and squeezes V3 widgets).
2. **Spacing:** V4 containers have no gap: set `gap` 20px on the `e-flexbox`. `gap` does nothing on `e-div-block`.
3. **Columns:** a row `e-flexbox` with a column `e-flexbox` (`flex-direction` `column`) for each column, even with
   one widget, unless the user asks for `e-grid`. No `calc()` in widths.
   - **Equal columns:** give the columns no `width` (V4 columns split the row evenly by default). Do not mix columns
     with and without a width in one row.
   - **Unequal columns:** plain `%` `width` on each column (60/40, 35/65).
   - **One column on tablet or mobile:** `flex-direction` `column` on the row at that breakpoint; columns with a `%`
     width also get `width` 100% there. Do not stack with `flex-wrap` + 100% widths.
   - **4 → 2 → 1:** either pairs (row → 2 pair `e-flexbox` 50% → 2 columns 50% each; the pairs stack on tablet, the
     columns on mobile) or `%` + grow.
   - **Fewer per row on a breakpoint** (4 → 2 + 2, 3 → 2, 6 → 3 → 2), `%` + grow: `flex-wrap` `wrap` on the row at
     that breakpoint, columns 40% (2 per row) or 30% (3 per row) with `flex` grow 1. Columns in a line share it
     evenly, like `calc(50% - gap/2)` but independent of the gap. An odd last column: 50% or 100% without grow.
   - **Fixed column + the rest:** px `width` with `flex` shrink 0, the other column without a width.
4. **Full-width background, content at site width:** outer `e-flexbox` with `wd_stretch` `stretch`, inner
   `e-flexbox` with `wd_stretch` `boxed`. Nothing else: no max-width, padding or justify-content.
5. **Use a V3 `container` instead** when the wrapper needs a WoodMart animation, sticky, parallax or collapsible
   content; V4 containers have none of them. Widgets keep their own animations.
6. **Off-canvas sidebar:** `wd-atomic-off-canvas` with `wd-atomic-sidebar` and `wd-atomic-off-canvas-content`;
   open it on mobile with `wd_builder_off_canvas_column_btn`. Put the sidebar widgets in the sidebar's e-flexbox.
7. **No global classes; do not create or change variables** (Theme Settings writes the theme ones on save).
   Theme variables: `theme-primary-color`, `theme-alternative-color`, `theme-border-radius`. V4 styles:
   `{"$$type":"global-color-variable","value":"<e-gv id>"}` for colors, `{"$$type":"woodmart-size-variable","value":"<e-gv id>"}`
   for the radius; ids from `elementor-list-variables`. V3 widgets: `"__globals__":{"<color control>":"globals/colors?id=<v3_global_id>"}`.
   `elementor-get-settings` `editor` tells whether V4 is on.

**Converting a V3 page to V4** (only when asked): work on a draft copy, keep the original. Containers become
`e-flexbox` by the rules above (a grid container too; `e-grid` only when the user asks); keep a V3 `container` for
rule 5, shape dividers or a YouTube background video. V3 stacked children on mobile by itself: set the row's
`flex-direction` `column` on mobile (`%` children get 100%). Elementor widgets may move to their V4 twins (`e-heading`,
`e-paragraph`, `e-button`, `e-image`, `e-divider`, `e-tabs`/`e-accordion`) with their look carried into styles
(`e--selected` for the active tab); `wd_*` widgets stay V3. V4 widgets over a V3 background overlay need `position:
relative` and `z-index: 1`. Compare with the original at desktop, tablet and mobile widths and list what did not carry over.

### Elementor site without the WoodMart demo import

The demo import sets Elementor and WooCommerce up the WoodMart way. A site without it shows a non-empty
`missing_theme_values` in `elementor-get-settings`; set it up before authoring content. Every step changes the
whole site: tell the user what will change and get a yes first.

1. `elementor-update-settings` with `missing_theme_values` as is.
2. Kit (`kit_id`): `container_padding` `{"unit":"px","top":"0","right":"0","bottom":"0","left":"0","isLinked":true}`,
   `viewport_mobile` `768.98`, and `system_typography` with the same entries (`_id`, `title`,
   `typography_typography`, `typography_font_weight`) but without `typography_font_family`, so texts use the theme
   fonts. Then `elementor-clear-cache`, or the old mobile breakpoint stays in the CSS.
3. `update-customizer-settings`: `woocommerce_single_image_width` `1200`, `woocommerce_thumbnail_image_width` `600`.
4. Pages: the blog page with `update-site-settings` (`show_on_front` `page`, `page_for_posts`); the shop page with
   `update-store-settings` (group `products`, `woocommerce_shop_page_id`); registration on My account with
   `update-store-settings` (group `account`, `woocommerce_enable_myaccount_registration`); cart, checkout and my
   account without sidebar with `update-metaboxes` (`_woodmart_main_layout` `full-width`). If the site has no blog
   page (or no home page for `show_on_front` `page`), ask the user whether to create it; do not pick another page.
5. Ask the user to open wp-admin once: the theme then gives Elementor's new div and section blocks no padding.
   The import can also remove the Uncategorized product category; MCP cannot delete it, so tell the user.
