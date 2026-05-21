# Figma to ServiceNow CSS

Convert a Figma design node into scoped CSS for a ServiceNow Service Portal widget, ready to paste into a global stylesheet.

ServiceNow Service Portal runs **Bootstrap 3.3.7**. All grid, panel, typography, and breakpoint defaults derive from that version.

## Required inputs from the user
- **Figma URL** — e.g. `https://www.figma.com/design/:fileKey/...?node-id=1843-15423`
- **CSS file path** — the `.css.scss` file to eventually write to (confirm with user before writing)

## Bootstrap 3.3.7 reference (ServiceNow)

### Breakpoints

| Tier | Range | Bootstrap prefix | Media query |
|---|---|---|---|
| Extra-small (xs) | < 768px | `.col-xs-*` | _(no query — default styles)_ |
| Small (sm) | ≥ 768px | `.col-sm-*` | `@media (min-width: 768px)` |
| Medium (md) | ≥ 992px | `.col-md-*` | `@media (min-width: 992px)` |
| Large (lg) | ≥ 1200px | `.col-lg-*` | `@media (min-width: 1200px)` |

### Container max-widths

| Tier | `.container` max-width | Gutter (each side) |
|---|---|---|
| sm (≥ 768px) | 750px | 15px |
| md (≥ 992px) | 970px | 15px |
| lg (≥ 1200px) | 1170px | 15px |

`.container-fluid` is always 100% width with 15px left/right padding.  
Grid columns carry `padding: 0 15px` — always account for the 15px gutter when computing inner widths.

### Common Bootstrap 3 panel classes (ServiceNow widgets use these)

```
.panel                  outer wrapper (border, border-radius, box-shadow)
.panel-default          default variant (grey border)
.panel-heading          top bar — contains .panel-title
.panel-title            h3/h4 inside .panel-heading
.panel-body             main content area (padding: 15px)
.panel-footer           bottom bar
```

### Typography defaults

| Element | Size | Weight | Line-height |
|---|---|---|---|
| body | 14px | 400 | 1.428 |
| h1 | 36px | 500 | 1.1 |
| h2 | 30px | 500 | 1.1 |
| h3 | 24px | 500 | 1.1 |
| h4 | 18px | 500 | 1.1 |
| .lead | 16px | 300 | 1.4 |

---

## Step 0 — Detect breakpoint from Figma frame BEFORE doing anything else

Read the Figma frame name and width from `get_design_context` output and announce the target breakpoint upfront. Do not ask the user — infer it using Bootstrap 3.3.7 tiers:

| Signal | Breakpoint |
|---|---|
| Frame name contains "iPhone", "Mobile", "Android" OR width < 768px | xs — base styles, no media query (or `@media (max-width: 767px)` to cap) |
| Frame name contains "iPad", "Tablet" OR width 768–991px | `@media (min-width: 768px)` (sm) |
| Frame name contains "Tablet-L" OR width 992–1199px | `@media (min-width: 992px)` (md) |
| Frame name contains "Desktop" OR width ≥ 1200px | `@media (min-width: 1200px)` (lg) or base styles |

State this at the start: _"This is a mobile frame (393px) — styles are xs (base, no media query)."_

## Step 1 — Gather Figma design + scan portal page in parallel

- Call `get_design_context` with the Figma fileKey and nodeId
- Take a screenshot of the current browser page

**From the Figma output, do two things:**

**A) Extract visual specs:**
- Card/container dimensions (width, height — note auto vs fixed)
- Background colors per element
- Typography (font-family, font-size, font-weight, line-height, color)
- Layout (flex/grid, gap, padding, columns)
- **Container constraints**: `max-width` and `padding` on the outer frame and each annotated widget node

**B) Extract widget sys_ids from layer names AND read that layer's own layout:**

Designers annotate Figma layers with the ServiceNow widget sys_id:
```
ServiceNow widget: <sys_id>
```
A layer named `"ServiceNow widget: dae53627530030101865ddeeff7b12be"` maps to CSS class `.vdae53627530030101865ddeeff7b12be`.

Scan every `data-name` in the Figma output for this pattern.

**Critically: read the layout properties on the annotated node itself** — not just its children:
- `justify-content` / `align-items`
- `padding` / `px-[Xpx]` — horizontal padding defining content width
- `gap` — spacing between cards

These belong on the widget's outer panel or card container. Missing them is the most common reason for misaligned layouts.

## Step 2 — Discover widgets on the page

Run `evaluate_script` to find all widget classes:

```javascript
const all = Array.from(document.querySelectorAll('*'));
const widgetClasses = new Set();
all.forEach(el => {
  if (typeof el.className !== 'string') return;
  el.className.split(' ').forEach(cls => {
    if (/^v[0-9a-f]{32}$/.test(cls)) widgetClasses.add(cls);
  });
});
return Array.from(widgetClasses).map(cls => {
  const el = document.querySelector('.' + cls);
  const titleEl = el?.querySelector('.panel-title, h1, h2, h3');
  return {
    sysId: cls.slice(1),
    class: cls,
    title: titleEl?.textContent?.trim() || '(no heading)',
    y: Math.round(el?.getBoundingClientRect().top + window.scrollY),
    height: Math.round(el?.getBoundingClientRect().height),
    outerWrapper: el?.parentElement?.parentElement?.className?.substring(0, 60)
  };
}).sort((a, b) => a.y - b.y);
```

Cross-reference against sys_ids from Step 1B. If multiple instances of the same widget class exist on the page (same widget used twice), find their **outer wrapper classes** to scope them independently:

```javascript
const widgets = document.querySelectorAll('.vWIDGET_CLASS');
return Array.from(widgets).map((w, i) => {
  let el = w.parentElement;
  while (el) {
    const cls = el.className || '';
    if (/^v[0-9a-f]{32}/.test(cls.split(' ')[0])) {
      return { index: i, title: w.querySelector('.panel-title')?.textContent?.trim(), outerClass: cls.split(' ')[0], outerId: el.id };
    }
    el = el.parentElement;
  }
  return { index: i, outerClass: null };
});
```

Use the outer wrapper class (e.g. `.vOUTER_CLASS .vWIDGET_CLASS`) to scope CSS rules to a specific instance when the same widget appears more than once.

## Step 3 — Inspect matched widgets

For each matched widget run `evaluate_script` to:
1. Identify key CSS classes on its elements
2. Check `getComputedStyle` on critical elements for hidden constraints (`max-width`, `height`, `padding`)
3. Measure actual rendered dimensions with `getBoundingClientRect()`
4. Identify panel/heading structure: is `.panel-heading.b-b` shown or hidden? Does the outer `.link-container` have padding?
5. Note Bootstrap grid classes in use (`.col-sm-*`, `.col-md-*`, etc.) — their 15px gutters affect inner content width

## Step 4 — Derive CSS, inject and verify (DO NOT SKIP)

**Never propose CSS without browser-verified preview first.**

1. Derive the CSS from Figma specs + computed styles
2. Inject via `evaluate_script`:
```javascript
const style = document.createElement('style');
style.id = 'figma-css-preview';
style.textContent = `/* your CSS here */`;
document.head.appendChild(style);
return 'injected';
```
3. If the portal uses a fixed-height container that hides overflow, unlock it first:
```javascript
const rootContainer = document.querySelector('.sp-na-root-container');
const pageRoot = document.querySelector('.sp-page-root');
if (rootContainer) { rootContainer.style.height = 'auto'; rootContainer.style.overflow = 'visible'; }
if (pageRoot) { pageRoot.style.containerType = 'normal'; pageRoot.style.height = 'auto'; }
```
4. Take a `fullPage: true` screenshot
5. Compare visually against the Figma screenshot
6. Fix any discrepancies, re-inject (replace the `<style>` tag by id), re-screenshot
7. Iterate until the layout matches Figma

Only after visual verification, present the final CSS to the user for confirmation.

## Step 5 — Confirm then write to file

**Never write to the CSS file until the user explicitly confirms.** Show the proposed CSS block first. Once confirmed, append it to the target `.css.scss` file.

## CSS rules to always follow

```css
/* Always scope to widget class — use outer wrapper if same widget appears twice */
.vOUTER_WRAPPER .vWIDGET_SYS_ID .some-class { ... }

/* Always use !important — ServiceNow has high specificity */
.vWIDGET_SYS_ID .panel { border: none !important; }

/* Outer panel: apply Figma container constraints */
.vWIDGET_SYS_ID .panel {
  max-width: 1440px !important;
  margin: 0 auto !important;
  padding: 0 205px !important;
}

/* Side padding on the link-container is what creates visible margins */
/* Do NOT put horizontal padding only on .all-card-container-left and expect margins */
.vWIDGET_SYS_ID .link-container {
  padding: 32px 16px !important;
}

/* Fixed-size cards */
.vWIDGET_SYS_ID .card {
  flex: 0 0 322px !important;
  max-width: 322px !important;
  width: 322px !important;
}

/* Fluid grid cards — always override hidden max-width defaults */
.vWIDGET_SYS_ID .grid-card {
  max-width: none !important;
  width: 100% !important;
}

/* Center card row */
.vWIDGET_SYS_ID .all-card-container-left {
  justify-content: center !important;
}

/* Per-card color variations */
.vWIDGET_SYS_ID .card:nth-child(1) { background-color: #102668 !important; }
.vWIDGET_SYS_ID .card:nth-child(2) { background-color: #dce5ff !important; }
.vWIDGET_SYS_ID .card:nth-child(3) { background-color: #305cde !important; }
```

## Common ServiceNow / Bootstrap 3 gotchas

| Problem | Symptom | Fix |
|---|---|---|
| Rule not applying | Style visible in DevTools but overridden | Add `!important` |
| Card too narrow | Card narrower than grid column | Check `max-width` via `getComputedStyle` and override with `none` |
| Card stretching | Card wider than intended | Use `flex: 0 0 Xpx` not just `width: Xpx` |
| Layout too wide | Cards span full viewport | Add `max-width` + `padding` from Figma frame to panel |
| Grid ignoring columns | `grid-template-columns` not applying | Check for `float` or `display` overrides from Bootstrap 3 `.col-*` |
| Large gaps inside grid tracks | Gap looks huge despite correct `gap` value | Override `max-width: none !important` on card item |
| Cards left-aligned when design shows centered | `justify-content` missing | Read layout props on the annotated node itself |
| Side padding not showing | Title and cards flush with screen edge | Padding belongs on `.link-container`, not `.all-card-container-left` |
| Same widget used twice, different layout needed | One set of rules affects both instances | Find outer wrapper class per instance and scope rules with `.vOUTER .vWIDGET` |
| Full page not visible for screenshot | ServiceNow portal clips content in fixed container | Override `.sp-na-root-container` and `.sp-page-root` height/overflow before screenshotting |
| Content narrower than expected inside grid column | Bootstrap 3 `.col-*` adds `padding: 0 15px` (30px total gutter) | Subtract 30px from target width, or override `padding: 0` on the column |
| Bootstrap breakpoint mismatch | CSS targets 1024px but Bootstrap 3 md tier is 992px | Use Bootstrap 3 breakpoints exactly: 768 / 992 / 1200px |
| `.panel-body` has unexpected inner padding | Bootstrap 3 default is `padding: 15px` | Override `padding` explicitly when Figma shows 0 or a different value |
| `.row` adds negative margin | Bootstrap 3 `.row` has `margin: 0 -15px` which causes overflow | Add `overflow: hidden` to parent, or use `.container`/`.container-fluid` as intended |

## Output format

```css
/* Widget Name — Figma node XXXX:XXXX — sm ≥768px */
@media (min-width: 768px) {
  .vWIDGET_SYS_ID .selector { property: value !important; }
}
```

Group rules: panel wrapper → heading → container → cards → typography → hide unwanted elements.
