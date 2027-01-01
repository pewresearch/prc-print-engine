# @prc/print-engine

## 1.3.4

### Patch Changes

- 7d551f2: A block bit that is disabled in Settings no longer renders. Before, its saved text stayed on the page (an icon bit could show as `%icon%`), and also showed in excerpts, Markdown, email, Apple News and print tables of contents. Saved post content does not change.

## 1.3.3

### Patch Changes

- 419745f: Dark-mode styles now follow the site's dark-mode toggle, not only the visitor's OS setting. Before, a visitor with a dark OS who chose light mode still saw dark quiz answers, dark-mode icons, carets, logos, menus, the help center panel, and print view buttons. The toggle now marks the page with `data-color-scheme`, applies the stored choice before first paint, and the editor's Dark Mode Preview does the same in the canvas. World maps and the network diagram also follow the toggle. The print view's dark backdrop no longer turns white once pagination finishes.

## 1.3.0

### Minor Changes

- 2d738f9: Print and PDF exports now handle the older collapsible boxes. A "Terminology" or other key terms collapsible moves to the key terms front matter page. A "How we did this" collapsible moves to the About this research page. A co-branded collapsible moves to the Pew-Knight page. Every other collapsible prints open, as a sidebar in the body, instead of as a closed title bar.

## 1.0.3

### Patch Changes

- 1d96db5: These plugins now require the renamed PRC Shared plugin, `prc-shared`, instead of `prc-scripts`.
