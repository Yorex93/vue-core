# The Compiler Pipeline: Parse → Transform → Generate

## Where this appears in the codebase

- `packages/compiler-core/src/compile.ts` — `baseCompile()` (`:67-122`): the three-stage orchestration; `getBaseTransformPreset()` (`:32-63`) lists the node/directive transforms.
- `packages/compiler-core/src/tokenizer.ts` — the character-level state-machine tokenizer (`State` enum, `:87-156`).
- `packages/compiler-core/src/parser.ts` — `baseParse()` builds the AST from tokens.
- `packages/compiler-core/src/ast.ts` — `NodeTypes` (`:29-61`) and every AST node interface (`RootNode`, `ElementNode`, `DirectiveNode`, `SimpleExpressionNode`, `InterpolationNode`, …).
- `packages/compiler-core/src/transform.ts` — `transform()` (`:334-356`), `TransformContext` (`:84-126`), `traverseNode()` (`:425-486`), `createStructuralDirectiveTransform()` (`:488-520`); the `NodeTransform`/`DirectiveTransform` interfaces (`:48-63`).
- `packages/compiler-core/src/codegen.ts` — `generate()` (`:283+`), `CodegenContext` (`:122-139`).
- `packages/compiler-core/src/transforms/` — `vIf.ts`, `vFor.ts`, `vOn.ts`, `vBind.ts`, `vSlot.ts`, `transformElement.ts`, `transformText.ts`, `cacheStatic.ts`.
- DOM/SSR layers wrap the core: `compiler-dom/src/index.ts` `compile()`, `compiler-ssr/src/index.ts` `compile()`.

## Concept explained from first principles

A template (`<div>{{ msg }}</div>`) is a *string*. The runtime needs a *function* that produces vnodes. Bridging the two is a classic compiler, and like most compilers it has three phases:

1. **Parse** — turn the source string into a structured tree (an Abstract Syntax Tree). First a **tokenizer** scans characters into tokens (tag-open, attribute, text, interpolation), then a **parser** assembles tokens into nested AST nodes, tracking element nesting with a stack.

2. **Transform** — walk the AST and rewrite it. This is where Vue's semantics live: `v-if` becomes a conditional expression, `v-for` becomes a `renderList` call, static subtrees get marked for hoisting, dynamic nodes get patch flags, and each element gets a `codegenNode` describing how to generate its `createVNode` call. Transforms are **plugins** applied in a visitor traversal with enter/exit hooks.

3. **Generate** — walk the transformed AST and emit a JavaScript source string: `function render(_ctx,_cache){ return createElementVNode("div", null, toDisplayString(_ctx.msg), 1 /*TEXT*/) }`. The codegen tracks indentation, source-map positions, and which runtime helpers to import.

Why a separate transform phase rather than generating code straight from the parse tree? Because *optimisation and desugaring* (patch flags, block trees, directive lowering) are tree rewrites best expressed as composable passes — exactly what `09-concept` depends on.

## Mental model

It's a **translation assembly line**. Stage 1 (parse) reads the foreign-language manuscript and structures it into labelled paragraphs and sentences (AST). Stage 2 (transform) is a room of specialist editors, each handling one concern — one rewrites idioms (`v-if`), one flags which sentences will change between editions (patch flags), one bundles the unchanging boilerplate to print once (hoisting). Stage 3 (generate) is the typesetter who lays the edited manuscript into final printed JavaScript, keeping a margin note of where each line came from (source map).

## How this codebase implements it

- **`baseCompile`** (`compile.ts:67-122`) wires it: `baseParse(source)` → `transform(ast, {...nodeTransforms, ...directiveTransforms})` → `generate(ast)`. The DOM and SSR entry points (`compiler-dom`, `compiler-ssr`) supply their own extra transforms and reuse this core.
- **Tokenizer** (`tokenizer.ts`) is a hand-rolled state machine over character codes (`CharCodes` enum) — chosen over a regex/parser-generator for speed, since parsing is hot in dev/SSR. It emits callbacks the parser turns into nodes.
- **AST** (`ast.ts`) uses a discriminated union keyed on `NodeTypes` (`:29-61`). Expressions carry `ConstantTypes` metadata used later by hoisting.
- **Transform driver** (`transform.ts`): `createTransformContext` holds traversal state + helper/import bookkeeping; `traverseNode` (`:425-486`) applies each `NodeTransform` on **enter**, collects their returned **exit** callbacks, recurses into children, then runs exit callbacks in reverse (post-order). Post-order matters because a parent's codegen (e.g. `transformElement`) needs its children already transformed.
- **Structural vs attribute directives.** `createStructuralDirectiveTransform` (`:488-520`) handles `v-if`/`v-for` (they restructure the tree and are removed from the prop list before recursion to avoid reprocessing). `DirectiveTransform`s (`v-bind`, `v-on`, `v-model`) return `props` to inject into the element's `createVNode` call.
- **Codegen** (`codegen.ts`): emits a module-mode (`import` helpers) or function-mode (`with(_ctx)` block — the CSP-unfriendly in-browser case) render function, dispatching on `NodeTypes` via `genNode`, accumulating into `context.code` while tracking source-map mappings.
- **Layering.** `compiler-dom` adds `v-html`/`v-text`/`v-model`/`v-show`/`transformStyle` and HTML-nesting validation; `compiler-ssr` swaps in `ssrTransform*` passes that emit string-concatenation (`_push(...)`) instead of vnode calls; `compiler-sfc` orchestrates all of it for `.vue` files plus `<script setup>` macro handling.

**Tradeoffs:** three passes + a plugin architecture is more machinery than a one-shot string templater, but it's what makes the optimisations of `09-concept` expressible and the DOM/SSR/SFC variants share one core.

## What goes wrong in a rewrite

- **Generating code directly from the parse tree** (no transform IR) → optimisation passes (patch flags, hoisting, block trees) have nowhere to live, and `v-if`/`v-for` desugaring tangles with codegen.
- **Pre-order-only traversal** → a parent transform runs before its children are ready, so it can't know child patch flags or whether children are static.
- **Not removing structural directives before recursion** → `v-if`/`v-for` reprocess infinitely or double-apply.
- **Regex-based "parsing"** → breaks on nested quotes, `<` in text, comments, CDATA; HTML is not regular. The state machine exists for correctness, not just speed.
- **Losing source-map positions** → unusable stack traces and broken devtools mapping back to template lines.
- **Coupling DOM specifics into core** → you can't reuse the pipeline for SSR or non-DOM targets; Vue keeps platform transforms in `compiler-dom`/`-ssr` layers.

## Canonical reading list

- **"Crafting Interpreters", Robert Nystrom** (craftinginterpreters.com, free online). Read **"Scanning"** (tokenizer), **"Representing Code"** (AST), and the tree-walking chapters. The single best foundation for this whole document.
- **"The Super Tiny Compiler", Jamie Kyle** (github.com/jamiebuilds/the-super-tiny-compiler). ~200 commented lines implementing parse→transform→codegen. Read it end-to-end; it is *exactly* this pipeline in miniature.
- **Vue.js guide — "Render Functions & JSX"** and the **Template Explorer** (play.vuejs.org). Paste templates and read the emitted render functions — see transform output directly.
- **"Compilers: Principles, Techniques, and Tools" (the Dragon Book), Aho/Lam/Sethi/Ullman** — Ch. 2 (a simple one-pass compiler) and Ch. 5 (syntax-directed translation / the visitor idea). Reference depth; read Ch. 2 if you want rigour.
- **Babel plugin handbook** (github.com/jamiebuilds/babel-handbook) — the "visitor", "enter/exit", and "path" sections. Vue's `NodeTransform` enter/exit model is the same pattern; this is the clearest explanation of it.

## Toy example

```js
// A tiny 3-stage template compiler: {{ x }} interpolation + plain text. Isolated.

// 1) PARSE — string -> AST
function parse(input) {
  const children = []
  const re = /\{\{\s*([^}]+?)\s*\}\}/g
  let last = 0, m
  while ((m = re.exec(input))) {
    if (m.index > last) children.push({ type: 'Text', value: input.slice(last, m.index) })
    children.push({ type: 'Interpolation', expr: m[1] })   // dynamic
    last = m.index + m[0].length
  }
  if (last < input.length) children.push({ type: 'Text', value: input.slice(last) })
  return { type: 'Root', children }
}

// 2) TRANSFORM — annotate dynamic nodes with a patch flag (post-order exit hook style)
function transform(ast) {
  for (const node of ast.children) {
    if (node.type === 'Interpolation') node.patchFlag = 1 /* TEXT */
    else node.patchFlag = 0
  }
  ast.dynamic = ast.children.filter(n => n.patchFlag > 0)   // collect a "block"
  return ast
}

// 3) GENERATE — AST -> render function source string
function generate(ast) {
  const parts = ast.children.map(n =>
    n.type === 'Text'
      ? JSON.stringify(n.value)
      : `_toDisplayString(_ctx.${n.expr.trim()})`
  )
  return `function render(_ctx){ return [${parts.join(', ')}] }`
}

// pipeline
function compile(src) { return generate(transform(parse(src))) }

console.log(compile('Hello {{ name }}, you have {{ count }} msgs'))
// function render(_ctx){ return ["Hello ", _toDisplayString(_ctx.name), ", you have ",
//                                 _toDisplayString(_ctx.count), " msgs"] }
```

The real compiler adds a character-level tokenizer, a full discriminated-union AST, directive/structural transforms, source maps, runtime-helper management, and the DOM/SSR/SFC layers.
