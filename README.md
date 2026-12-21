# slideshows

I’m Ian Henriques. I created these presentations and the reusable template
for my talks. They use Slidev’s default theme with my own diagrams, animations
and styles.

## Run the presentations

With Node.js 22.12+ and Corepack installed, run these commands from the repository root.

```sh
corepack pnpm install --frozen-lockfile
corepack pnpm --filter mmsleep-slides dev
```

Use `corepack pnpm --filter llm-arch-slides dev` for LLM Architecture Basics.
Run one dev server at a time or pass a different port to the second one.

`corepack pnpm build` builds each presentation into its own `decks/<name>/dist/`.
Serve that directory as the root of a static site. For a subpath, pass the base
URL to the individual deck, for example `corepack pnpm --filter llm-arch-slides build --base /talk/`.
`corepack pnpm test` runs the animation and lifecycle tests.

## Create a presentation

Choose a unique lowercase name for the new directory and package.

```sh
corepack pnpm slides:new my-talk
corepack pnpm install
corepack pnpm --filter my-talk-slides dev
```

Edit `decks/my-talk/slides.md`. Set the browser title in the front matter and the cover title
in the first heading. The example shows a reversible visual, a click reveal, two columns
and a closing slide. Delete `components/WaitTimes.vue` when you replace its example.

The generator copies `template/` into `decks/`. Both decks use `shared/SlideCanvas.vue`
for 980 × 552 SVGs and `useClickTracks` from `shared/useTweens.js` for reversible
animations. Edit `shared/closing.md` to change the closing slide across talks.

Use `shared/style.css` for common heading styles and fade timing. Each deck keeps its
own font settings in the front matter and its own overrides in `style.css`.
For a recap, set `class: conclusion` in the slide front matter and use a heading
and a list with `v-click` on each item to reveal it. See `decks/llm-arch/slides.md`.

Run `corepack pnpm --filter my-talk-slides build` for a local build in `decks/my-talk/dist/`.
