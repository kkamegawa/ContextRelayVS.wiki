# ContextRelayVS Issue 118 Fluent Panel Consistency

Date: 2026-08-01

## Summary

Rework the ContextRelay Remote UI tool window so panels, cards, buttons, list items, and the query input share a compact Fluent visual system while continuing to use dynamic Visual Studio theme resources. Preserve all existing commands, bindings, scrolling behavior, and suggestion keyboard interaction.

## Work items

- Issue 160: define semantic Visual Studio theme resources and Fluent control templates.
- Issue 161: normalize panel, card, typography, and spacing rules across the tool window.
- Issue 162: add XAML assertions and the manual theme and interaction review matrix.

## Implementation contract

- Start from the current main branch on `fix/118-fluent-panel-consistency`; use the earlier draft only as a design reference.
- Keep the out-of-process Remote UI model and the single embedded XAML resource. Do not add a Fluent web or custom-control runtime dependency.
- Use a 32-pixel minimum control height, 4-pixel control radius, 8-pixel surface radius, 1-pixel normal border, 2-pixel focus indicator, and the existing Visual Studio font.
- Define semantic resources for panel and card surfaces, primary and secondary text, neutral and primary button states, focus borders, text selection, and the caret.
- Map every color to a dynamic `EnvironmentColors` resource. Use matching foreground and background families for hover, pressed, selected, disabled, and selected-text states.
- Keep normal action buttons in the tab order. Keep suggestion-row buttons out of the tab order because the query input owns arrow, Tab, Enter, and Escape behavior.
- Use one primary button for Search. All other actions use the neutral button style.
- Preserve pixel scrolling for long chat messages and wrap action groups in narrow tool windows.

## Validation

- Verify the embedded XAML loads and contains the semantic styles, state resources, focus behavior, selection pair, and primary Search button.
- Build the solution and run all automated tests in Release configuration.
- Review Visual Studio 2022 and Visual Studio 2026 or Insider with Light, Dark, Blue, and High Contrast themes.
- Review normal, hover, pressed, focused, disabled, narrow-window, mouse-selection, keyboard-selection, and runtime theme-switch behavior.

## Completion criteria

The tool window uses consistent Fluent geometry and spacing, all meaningful colors follow the active Visual Studio theme, selected text and the caret remain visible, normal buttons are keyboard accessible, existing interaction behavior has no regression, and automated validation succeeds.
