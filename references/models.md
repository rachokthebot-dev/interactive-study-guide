# Writing a model

A model is two pure functions and a render pass. Keep this shape — the stepper
and the verifier both depend on it.

```js
(function () {
  function compute(p) {            // pure: params in, derived values out
    var x = p.a * p.b;             // the REAL arithmetic
    return { x: x, ok: x > 10 };
  }
  function draw(p, m) {            // SVG string from computed values only
    var b = [];
    b.push(line(40, 100, 300, 100, AX));
    return svg('0 0 360 220', b.join(''));
  }
  function params() { return { a: +el('id-a').value, b: +el('id-b').value }; }

  var st;
  function render() {
    var p = params(), m = compute(p);
    el('id-a-v').textContent = p.a;             // echo control values
    el('id-fig').innerHTML = draw(p, m);
    el('id-ro-x').textContent = m.x.toFixed(1); // readouts
    el('id-note').innerHTML = /* a sentence that CHANGES with the state */;
    if (st) st.refresh();
  }
  ['a','b'].forEach(function (k) { el('id-' + k).addEventListener('input', render); });
  st = Stepper(el('ap-id'), [ /* steps */ ], function () { return compute(params()); });
  render();
})();
```

## Rules

- **`compute()` never touches the DOM** and never draws. You should be able to
  call it in node and check the numbers.
- **`draw()` reads only `p` and `m`.** No recomputation inside the renderer, or
  the figure and the readouts can disagree.
- **Never hard-code a result.** If a figure shows "peak at 6", find the 6 by
  scanning or solving, so it stays correct when a slider moves.
- **Guard your scales.** `scale(0, Math.max(v, 1), ...)` — a zero domain gives
  `Infinity` and a blank figure.
- **Slider sentinels must be inside `min`/`max`.** A `value="-1"` on a
  `min="0"` range is silently clamped by the browser. (This bug shipped once.)

## The note is the model talking

`el('id-note')` is not a caption. It reads the computed state and says something
different in each regime — "you overshot", "this is the optimum", "the policy
now backfires". It is where most of the teaching happens, so branch it properly.

## The stepper

`Stepper(hostEl, steps, recompute)` adds a numbered walkthrough that lights the
readouts each step is about and fills in live values:

```js
{ t: 'Prose, <strong>HTML allowed</strong>.',
  lit: ['id-ro-x'],                       // readout ids to highlight
  v: function (m) { return m.x.toFixed(1) + ' units'; } }   // live value
```

Four or five steps. Each should answer "what do I look at now, and why".

## Fix-it scenarios

A slider with no goal is a toy: the learner wiggles it, nods, and scrolls on.
A **fix-it scenario** gives the model a job. A chip drops the model into a named
broken state ("market-order habit", "oversized position"), the brief states a
target, and a verdict readout turns from clay to olive when the *model* says the
target is met. Fixing it is retrieval: the learner has to know which lever
matters and which way to push it.

```js
Scenarios(el('ap-foo'), [{
  label: 'Market orders',                       // chip text, 1–3 words
  brief: 'The situation and the target.',       // shown while broken
  set:   { 'foo-fill': 100, 'foo-n': 2 },       // the broken state
  goal:  function (m) { return m.rtPct <= 0.02; },
  say:   function (m) { return pct(m.rtPct, 1) + ' round trip'; },
  fix:   { 'foo-fill': 0 },                     // one known solution
  why:   'Shown once fixed: what the fix teaches.' // string or function (m)
}], function () { return compute(params()); });
```

Call it after the `Stepper`. It adds the chip row above the grid and a verdict
cell to the `.ro-grid`; no markup changes.

- **`goal` reads `m`, never the sliders.** Any honest route to the target
  counts, including ones you did not think of. If an "honest" route is actually
  a cheat (raising risk % to make a trade fit), write the goal so the cheat
  fails it — that is part of the lesson.
- **The scenario must start broken and `fix` must solve it.** `verify.mjs`
  checks both, so pick `fix` values by running `compute`, not by eye.
- **"Show me" unlocks only after the learner moves a control.** The reveal is a
  worked example for someone who tried, not a skip button.
- **Only where the fix is a real decision.** "Find the breakeven price" is
  fine; a scenario whose lever the learner could never choose in life (the
  weather, the market's reaction) teaches the wrong thing. One or two per
  chapter, on the models where the broken state is a mistake people make.
- **Don't change the default state.** Scenarios apply only when a chip is
  clicked, so the readouts `spec.json` pins at load stay as they were.

## Show the consequence, not just the number

When a model's output has a face in the learner's world, draw that face beside
the number: the blurred eye chart for −2.0 D, the payslip for a tax rate, the
spinner for a latency budget. One small panel in the figure, driven by the same
`m`. The number says how much; the consequence says why it matters.

## Helpers available

From `helpers.js` — do not redefine these:

| Helper | Does |
|---|---|
| `$(sel, root)` `el(id)` | query helpers |
| `money(n)` `pct(n,d)` `clamp(v,lo,hi)` | formatting — `money` is USD/en-US; write your own for other units |
| `scale(d0,d1,p0,p1)` | domain → pixel mapping |
| `txt(x,y,s,{a,s,f,ls})` | SVG text; `a` anchor, `s` size, `f` fill |
| `line(x1,y1,x2,y2,c,w,dash)` | SVG line |
| `rect(x,y,w,h,fill,r)` | SVG rect |
| `svg(viewBox, body)` | wraps a body into a responsive `<svg>` |
| `Stepper(host, steps, read)` | the numbered walkthrough (above) |
| `Scenarios(host, defs, read)` | fix-it chips + verdict readout (above) |
| `AX INK FAINT CLAY CLAYD OAT OLIVE G100` | the palette constants |

Figures are **inline SVG**, not canvas: crisp at any zoom, themeable, and
inspectable when something looks wrong. Keep viewBox width 360 and let height
vary.

## Markup the model expects

```html
<div class="applet" id="ap-foo">
  <span class="tag">model · live</span>
  <div class="ap-title">What the learner is doing</div>
  <div class="ap-sub">the equations, in small caps</div>
  <div class="ap-grid">
    <div class="ap-fig" id="foo-fig"></div>
    <div>
      <div class="ctrl">
        <div class="cl"><span>Label</span><span class="cv" id="foo-a-v">10</span></div>
        <input type="range" id="foo-a" min="0" max="20" step="1" value="10">
        <div class="ch">One line on what this control means.</div>
      </div>
      <div class="ro-grid">
        <div class="ro"><div class="rl">Label</div><div class="rv" id="foo-ro-x">—</div></div>
        <div class="ro hero"><div class="rl">The headline</div><div class="rv" id="foo-ro-y">—</div></div>
        <div class="ro good"><div class="rl">A good outcome</div><div class="rv" id="foo-ro-z">—</div></div>
      </div>
    </div>
  </div>
  <p class="ap-note" id="foo-note"></p>
</div>
```

`.ro.hero` is the number the applet exists to show — one per model. `.ro.good`
tints olive for a favourable reading. A `<div class="ctrl toggle">` with a
checkbox is the right control for a trap you want the learner to switch on and
watch.
