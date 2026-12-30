<h1 align="center">
  <img src="docs/images/corbel.svg" alt="" width="80"><br>
  Corbel components
</h1>

<p align="center">
  <strong>Small interface pieces for any web page. Take one, or take them all.</strong>
</p>

<p align="center">
  <a href="https://corbelhq.github.io/components/compose/"><strong>Try them live</strong></a> •
  <a href="#use-it"><strong>Use it</strong></a> •
  <a href="#make-it-yours"><strong>Make it yours</strong></a> •
  <a href="#how-light"><strong>How light</strong></a> •
  <a href="#documentation"><strong>Documentation</strong></a> •
  <a href="https://github.com/corbelhq/components/issues"><strong>Ask or report</strong></a>
</p>

<p align="center">
  <a href="https://github.com/corbelhq/components/releases/latest"><img src="https://img.shields.io/github/v/release/corbelhq/components?label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/dependencies-none-2e6b44" alt="Dependencies: none">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue" alt="Licence: MIT"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/cover-dark.png">
    <img src="docs/images/cover-light.png" alt="The page of an invented pottery workshop made with the components: a bar of links, tabs, a list of classes with their state, a booking form with its calendar open, and a message with an Undo button">
  </picture>
</p>

## About

> Want a toast, and not a framework to show it?
> A calendar that does not weigh more than the page around it?
> **Take that piece, and leave the rest here.**

A component is one stylesheet and, when it does something, one small script. They are plain CSS and plain JavaScript: you can
read them, copy them and change them.

- **Lightweight.** Taken alone, a component weighs from 0.5 to 3.2 kB, minified and compressed. What the browser already does is not
  written again: a dialog is its `<dialog>`, a menu its `popover`, a date its own date field, so the keyboard and the focus come with them.
- **Agnostic.** Nothing here knows a framework. The same two files serve a page written by hand, React, Vue or Svelte.
- **Independent.** Every component works alone. There is no runtime to load first and nothing to build.
- **Yours to restyle.** Colours, corners, lines and spacing are CSS variables. One theme reaches every component.
- **Silent.** A component holds no words of its own, so it fits any language.

## What is in it

**[Try them live](https://corbelhq.github.io/components/compose/)**: press them, change the look, and take the ones you like.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/compose-dark.png">
    <img src="docs/images/compose-light.png" alt="The compose page: the components as cards to press, each with its Add button, four looks to choose from, and at the bottom the pieces chosen, their weight and a button to get the files">
  </picture>
</p>

| | Components |
|---|---|
| **To click** | `button`, `link`, `navlink` for the links between pages with the current one marked, `tabs` that the arrow keys move through |
| **Forms** | `field` for text, selects and text areas, `check` for tick boxes and radios, `choice` for a radio drawn as a card, `date` for one day or a period |
| **Over the page** | `menu` under a button, or at the bottom of a phone (`sheet`), `dialog`, `toast` with Undo and, if you load them, a close button, a bar and nine places |
| **On the page** | `card`, `chip` for a state or a filter, `avatar` for a person's initial, `eyebrow` for a small heading, `skeleton` while waiting, `empty` when there is nothing |
| **Layout** | `layout`: a column, a line, a line that wraps, a grid, and a readable width for text |

Each file begins with a comment that says how to write the component and what it accepts.

## Before you rely on it

The library is young, and so far only its authors use it.

| | Where it stands |
|---|---|
| Browsers | Tried in Brave, which has Chrome's engine, and in Firefox, in their current versions. Not tried in Safari or on a phone. The menu and the calendar need CSS anchor positioning, which older browsers lack |
| Accessibility | Built on native elements and the ARIA patterns. Not yet tried with a screen reader |
| Frameworks | Toast, date and menu tried in React, Vue and Svelte. Not tried: the others, and rendering on a server |
| Set | Seventeen components. No table, no select with search, no tooltip |

## Use it

| You want | Do this |
|---|---|
| One component, in a page written by hand | Take its archive from the [latest release](https://github.com/corbelhq/components/releases/latest), for example `toast.zip`, and unpack it beside your page |
| Several, in your colours, with nothing to build | Choose them on the [compose page](https://corbelhq.github.io/components/compose/): you get one stylesheet and one script |
| Any of them, in a project with a bundler | `npm install github:corbelhq/components#0.3.0`, and import the files you use: the rest never reaches your page |

**By hand:**

```html
<link rel="stylesheet" href="components/tokens.css">
<link rel="stylesheet" href="components/toast.css">

<script type="module">
  import { toast } from './components/toast.js';

  toast('Saved', { action: { label: 'Undo', onclick: () => console.log('undone') } });
</script>
```

**With a bundler:**

```js
import 'components/tokens.css';
import 'components/toast.css';
import { toast } from 'components/toast.js';
```

> **With Vite, add one setting.** Its production build rewrites `light-dark()`, the CSS function our colours use, and the
> components can lose them. [The line to add](docs/use.md#with-vite) keeps it as it is.

**Many components have no script at all.** Write the class and you are done:

```html
<button class="st-button" data-kind="primary">Save</button>
<span class="st-chip" data-dot="positive">Open</span>
```

**The others are one short call**, whose options have a name. Editors suggest them, and TypeScript checks them:

```js
dialog('It has four people in it.', {
  title: 'Delete the class?',
  actions: [button('Cancel'), button('Delete', remove, { kind: 'danger' })],
});

menu(document.querySelector('#more'), [{ label: 'Rename', onclick: rename }, { label: 'Help', href: '/help' }]);
```

[Use one component, in any framework](docs/use.md) has every call, and how it goes in React, Vue and Svelte.

## Make it yours

The same form four times. The markup never changes, only the variables do ([the page](gallery/themes.html)):

<p align="center">
  <img src="docs/images/themes.png" alt="One form in four themes: light, dark, a black and white one with square corners and a serif font, and a pink one with very round corners">
</p>

```css
/* the third one */
:root {
  --st-ground: #ffffff;  --st-surface: #ffffff;  --st-raised: #f1f1f1;
  --st-ink: #111111;     --st-muted: #555555;    --st-rule: #111111;
  --st-accent: #111111;  --st-on-accent: #ffffff;
  --st-radius: 0px;      --st-line: 2px;
  --st-case: none;       --st-tracking: 0;       --st-dot: 0;       --st-pill: 0;
}
```

- **The whole page, or one part of it.** Set the variables on any element and what is inside follows.
- **Light and dark.** Every colour is a pair. `color-scheme: light dark` on the page follows the person's system, and
  `color-scheme: dark` on a box turns that box dark.
- **Your font.** The components use the font and the text size of the place they are in.
- **Your own CSS wins.** The library's rules sit in cascade layers, so a plain `.st-button { … }` of yours is enough: no
  `!important`, no longer selector.

Not everything has a variable yet. The space inside a button or a field follows its text, not the theme: for that, write a rule of
your own. The [list of variables](src/tokens.css) is one short file.

## How light

A button, a text field, a dialog, tabs and a menu, taken one by one from each library, minified and compressed:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/weight-five-dark.svg">
    <img src="docs/images/weight-five-light.svg" alt="Corbel 3.0 kB, daisyUI (CSS only) 6.0, Basecoat 8.6, Bootstrap 23.9, Material Web 41.0, Shoelace 50.1, Web Awesome 76.3">
  </picture>
</p>

Light is not the same as fastest. Every component we timed shows in under 2 ms, and a screen draws every 16, but others are often
quicker, and the larger libraries also do things these components do not. [Benchmarks](docs/benchmarks.md) has every figure, each component
beside libraries that do only that job, and how to repeat it.

## Getting involved

🐛 **Found a bug, or have an idea?** [Open an issue](https://github.com/corbelhq/components/issues). The browser, its version and a
few lines of HTML help most.

🧑‍💻 **Want to change something?** Read [the contract](docs/contract.md) first: it says what a component may and may not do, and how much it
may weigh. Open an issue before writing a new component.

## Develop it

You need Node and, for the checks in a browser, Firefox.

```bash
npm install            # one tool, esbuild: it only measures the weight
npm test               # the tests of the checks
npm run check          # what a component's files may hold, and their weight against budgets.json
npm run check:browser  # opens the gallery in Firefox, without a window, and does what a person does
npm run pieces         # the files and the weight of each component
```

## Licence

[MIT](LICENSE). Use it where you like, and keep the licence with the files.

The components were born in [Corbel](https://github.com/corbelhq), a dashboard for any application, and do not need it.

## Documentation

| Page | What it covers |
|---|---|
| [Use one component, in any framework](docs/use.md) | What to take, with and without a bundler, and how it goes in React, Vue and Svelte |
| [Benchmarks](docs/benchmarks.md) | Weight and speed beside other libraries, how they were measured and what they leave out |
| [The contract](docs/contract.md) | For contributors: the rules, the names, the variables, the budgets and how a component is checked |
