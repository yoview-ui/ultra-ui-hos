# UPFlex — HarmonyOS (ArkTS/ArkUI) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:executing-plans / subagent-driven-development. Steps use `- [ ]`.

**Goal:** Ship `UPFlex`, a general flexbox container, for the HarmonyOS (ArkTS/ArkUI) port, matching the shared contract via the native ArkUI `Flex` container.

**Architecture:** New `UPFlex.ets` mirroring the `UPRow`/`UPImage` idiom — `UPFlexGlass` interface, `UPFlexOptions` interface, `UPFlexProps` class (inline literal defaults + `??`-merge constructor), and `@Component struct UPFlex { @Prop props; @BuilderParam contentBuilder }` rendering an ArkUI `Flex`. ArkUI enums map the whole contract natively (including `stretch` and `baseline`, and all four `direction` values). Exported from the package `Index.ets`. Does NOT touch `UPRow`/`UPCol`. `glass` is accepted as a no-op (a real `.backgroundBlurStyle()` upgrade is deferred).

**Tech Stack:** ArkTS / ArkUI (HarmonyOS Next). No local compiler (DevEco Studio required).

**Spec:** `docs/superpowers/specs/2026-09-26-upflex-cross-platform-design.md`

## Global Constraints

- Prerequisite: `contracts/up-flex.contract.json` exists (RN plan Task 1). Mirror its values.
- Working dir: `D:\Repos\xyito\ultra-ui\ultra-ui-hos` (submodule — its own git repo). Package module: `ultra-ui`.
- **Verification reality:** ArkTS/`.ets` cannot compile here (needs DevEco Studio). Deliverable = code written + reviewed against `UPRow`/`UPImage` parity; defaults reviewed against the contract. NOT compiled locally — stated honestly.
- Contract defaults (verbatim, inline literals in `UPFlexProps`): `direction='row'`, `justify='flex-start'`, `align='stretch'`, `wrap=false`, `gap=0`, `glass=undefined`.
- ArkUI enum mapping: `direction`→`FlexDirection` (Row/RowReverse/Column/ColumnReverse — full reverse support); `justify`→`FlexAlign`; `align`→`ItemAlign` (Start/End/Center/Stretch/Baseline — full); `wrap`→`FlexWrap`. Enum strings resolved with `upLayoutEnum(value, allowed, fallback)`.
- **The one API to verify in DevEco:** `gap` uses `Flex({ …, space: { main, cross } })` with `LengthMetrics.vp(...)`, importing `LengthMetrics` from `@kit.ArkUI`. This codebase currently has ZERO `@kit`/`@ohos` imports, so confirm the import path + `FlexSpaceOptions` type compile in the target SDK; if not, the localized fix is to adjust that import/space form (gap is the only thing affected).
- `glass` is a no-op on HOS (accept the field, don't render); leave a comment noting `.backgroundBlurStyle()` as the future real-glass path.
- `customStyle` → apply `padding`/`margin`/`opacity` (mirror `UPRow`'s helper approach). Callbacks live INSIDE the Props class (HOS convention).

## File Structure

- Prereq (exists): `contracts/up-flex.contract.json`
- Create: `ultra-ui/src/main/ets/components/UPFlex.ets`
- Modify: `ultra-ui/Index.ets` (add the `UPFlex` export next to the `UPRow` export)

---

### Task 1: HarmonyOS `UPFlex`

**Interfaces:** produces `UPFlex` struct + `UPFlexProps`/`UPFlexOptions`/`UPFlexGlass`, exported from `Index.ets`. Consumes `UPRawValue`/`UPStyleInput`/`UPBuilder` (`../core/UPTypes`), `UPStyle` (`../core/UPStyle`), `UPUnit` (`../core/UPUnit`), `upLayoutEnum` (`../internal/UPLayoutContexts`), `LengthMetrics` (`@kit.ArkUI`).

- [ ] **Step 1: Create `ultra-ui/src/main/ets/components/UPFlex.ets` — part A (types)**

```ts
import { UPRawValue, UPStyleInput, UPBuilder } from '../core/UPTypes';
import { UPStyle } from '../core/UPStyle';
import { UPUnit } from '../core/UPUnit';
import { upLayoutEnum } from '../internal/UPLayoutContexts';
import { LengthMetrics } from '@kit.ArkUI';

/** Cross-platform glass options. Accepted for parity; not rendered on HarmonyOS
 *  yet — a real frosted effect via .backgroundBlurStyle() is a future upgrade. */
export interface UPFlexGlass {
  enabled?: boolean;
  variant?: string;
  tint?: string;
  interactive?: boolean;
  cornerRadius?: UPRawValue;
}

export interface UPFlexOptions {
  direction?: UPRawValue;
  justify?: UPRawValue;
  align?: UPRawValue;
  wrap?: UPRawValue;
  gap?: UPRawValue;
  glass?: UPFlexGlass;
  customStyle?: UPStyleInput;
  contentBuilder?: UPBuilder;
  onClick?: () => void;
}

export class UPFlexProps {
  direction: UPRawValue = 'row';
  justify: UPRawValue = 'flex-start';
  align: UPRawValue = 'stretch';
  wrap: UPRawValue = false;
  gap: UPRawValue = 0;
  glass?: UPFlexGlass;
  customStyle: UPStyleInput = undefined;
  contentBuilder?: UPBuilder;
  onClick?: () => void;

  constructor(options?: UPFlexOptions) {
    if (options === undefined) { return; }
    this.direction = options.direction ?? this.direction;
    this.justify = options.justify ?? this.justify;
    this.align = options.align ?? this.align;
    this.wrap = options.wrap ?? this.wrap;
    this.gap = options.gap ?? this.gap;
    this.glass = options.glass;
    this.customStyle = options.customStyle;
    this.contentBuilder = options.contentBuilder;
    this.onClick = options.onClick;
  }
}
```

- [ ] **Step 2: part B (the struct + build)** — append to `UPFlex.ets`

```ts
@Component
export struct UPFlex {
  @Prop props: UPFlexProps = new UPFlexProps();

  @Builder
  private emptyContent() {}

  @BuilderParam contentBuilder: () => void = this.emptyContent;

  private flexDirection(): FlexDirection {
    const v: string = upLayoutEnum(this.props.direction, ['row', 'row-reverse', 'column', 'column-reverse'], 'row');
    switch (v) {
      case 'row-reverse': return FlexDirection.RowReverse;
      case 'column': return FlexDirection.Column;
      case 'column-reverse': return FlexDirection.ColumnReverse;
      default: return FlexDirection.Row;
    }
  }

  private justifyContent(): FlexAlign {
    const v: string = upLayoutEnum(this.props.justify,
      ['flex-start', 'start', 'flex-end', 'end', 'center', 'space-between', 'space-around', 'space-evenly'], 'flex-start');
    switch (v) {
      case 'flex-end':
      case 'end': return FlexAlign.End;
      case 'center': return FlexAlign.Center;
      case 'space-between': return FlexAlign.SpaceBetween;
      case 'space-around': return FlexAlign.SpaceAround;
      case 'space-evenly': return FlexAlign.SpaceEvenly;
      default: return FlexAlign.Start;
    }
  }

  private alignItems(): ItemAlign {
    const v: string = upLayoutEnum(this.props.align, ['flex-start', 'flex-end', 'center', 'stretch', 'baseline'], 'stretch');
    switch (v) {
      case 'flex-start': return ItemAlign.Start;
      case 'flex-end': return ItemAlign.End;
      case 'center': return ItemAlign.Center;
      case 'baseline': return ItemAlign.Baseline;
      default: return ItemAlign.Stretch;
    }
  }

  private flexWrap(): FlexWrap {
    const on: boolean = this.props.wrap === true || `${this.props.wrap}` === 'true';
    return on ? FlexWrap.Wrap : FlexWrap.NoWrap;
  }

  private gapMetrics(): LengthMetrics {
    return LengthMetrics.vp(UPUnit.parse(this.props.gap, 375, 0));
  }

  private flexPadding(): Padding {
    const style = UPStyle.parse(this.props.customStyle);
    if (style.padding !== undefined) {
      return { top: style.padding.top, right: style.padding.right, bottom: style.padding.bottom, left: style.padding.left };
    }
    return { top: 0, right: 0, bottom: 0, left: 0 };
  }

  private flexMargin(): Margin {
    const style = UPStyle.parse(this.props.customStyle);
    if (style.margin !== undefined) {
      return { top: style.margin.top, right: style.margin.right, bottom: style.margin.bottom, left: style.margin.left };
    }
    return { top: 0, right: 0, bottom: 0, left: 0 };
  }

  private flexOpacity(): number {
    const style = UPStyle.parse(this.props.customStyle);
    return style.opacity ?? 1;
  }

  build() {
    Flex({
      direction: this.flexDirection(),
      wrap: this.flexWrap(),
      justifyContent: this.justifyContent(),
      alignItems: this.alignItems(),
      space: { main: this.gapMetrics(), cross: this.gapMetrics() }
    }) {
      this.contentBuilder()
    }
    .width('100%')
    .padding(this.flexPadding())
    .margin(this.flexMargin())
    .opacity(this.flexOpacity())
    .onClick(() => {
      if (this.props.onClick !== undefined) {
        this.props.onClick();
      }
    })
  }
}
```

- [ ] **Step 3: Export from `ultra-ui/Index.ets`** — add next to the `UPRow` export:

```ts
export { UPFlex, UPFlexProps, UPFlexOptions, UPFlexGlass } from './src/main/ets/components/UPFlex';
```

- [ ] **Step 4: Verify (review-only)** — no DevEco here. Check: `UPFlexProps` inline defaults == contract; enum switches cover the contract vocab; struct matches `UPRow` idiom (`@Prop props`, `@BuilderParam contentBuilder`, `.width('100%').padding().margin().opacity().onClick()`); `Index.ets` exports the new symbols. Flag the `@kit.ArkUI` `LengthMetrics`/`space` line as the one item to confirm in DevEco.

- [ ] **Step 5: Commit** (inside the `ultra-ui-hos` submodule, scoped)

```bash
git add ultra-ui/src/main/ets/components/UPFlex.ets ultra-ui/Index.ets
git commit -m "feat(flex): add UPFlex flexbox container (HarmonyOS)"
```
No push, no `git add -A`, do not touch `UPRow`/`UPCol`.

---

## Notes

- HOS has the CLEANEST contract fit: ArkUI `Flex` natively supports all four `direction` values (incl. reverse), `ItemAlign.Stretch` AND `ItemAlign.Baseline` — so, unlike Android, no `stretch`/`reverse` degradation is needed here.
- The only unverified spot is the `gap` `space` API + `@kit.ArkUI` import (this codebase avoids kit imports); everything else is a straight mirror of `UPRow`.
- Last platform: `…-ios.md` (SwiftUI) — the real Liquid Glass (`glassEffect`, iOS 26) with `.ultraThinMaterial` fallback; review-only (needs macOS/Xcode).
