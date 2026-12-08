# Themes

**Version:** 3.7

UCM offers seven theme families, **Atelier**, **Aurore**, **Sunset**, **Métal**, **Verre**, **Encre** and **Phosphore**, each in a dark, light or system mode. The theme and the mode are chosen apart. An administrator sets the **instance theme**, used by every account that has not chosen its own and by the sign-in page (Atelier, System until changed).

---

## Available Themes

### Atelier (default)
- The console's plain theme: opaque panels, a blue accent
- **Dark**: deep blue-grey surfaces; **Light**: pale grey-blue surfaces
- Body text keeps a 7:1 contrast and secondary text 4.5:1 on every surface

### Aurore
- The same console with a slow glow behind glass panels, gradient edges on the bars and the key figures, and module icons tinted by their group
- **Dark** and **Light**, with text kept at 7:1 and secondary text at 4.5:1 over the brightest point of the glow

### Sunset, Métal, Verre, Encre and Phosphore
- Five more families, added in 3.7, each in **Dark** and **Light**
- Verre turns opaque where the browser cannot blur or the system asks for less transparency

The 2.x themes are gone: Gray is now called Atelier, Purple Night is removed, and an Orange Sunset choice kept from 2.x opens in Sunset (since 3.7). An account or a browser set to a theme UCM does not offer opens in Atelier with its dark, light or system mode kept; the stored preference is left as it was until the user picks a theme (see [UPGRADE.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/UPGRADE.md)).

---

## Screenshots

| Theme | Light | Dark |
|-------|-------|------|
| Atelier | ![Atelier light](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/theme-atelier-light.png) | ![Atelier dark](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/theme-atelier-dark.png) |
| Aurore | ![Aurore light](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/theme-aurore-light.png) | ![Aurore dark](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/theme-aurore-dark.png) |

---

## Changing Themes

### From the theme menu (top bar)

1. Select the theme button of the top bar (a moon or a sun, the mode applied)
2. Under **Theme**, pick **Instance theme** (the default an administrator set) or one of the seven families
3. Under **Mode**, pick **System**, **Dark** or **Light**

The current choices are checked. The choice applies at once and is saved as a preference of your account on the server: it follows you to another browser. The theme button stays in the top bar on a phone.

Keyboard: Down Arrow on the button opens the menu, Up Arrow and Down Arrow loop over the options, Escape or Tab closes it and returns to the button.

### From Settings

Administrators also find the same choice in **Settings → Appearance & Language**:

1. **Color Theme**: Instance theme or one of the seven families
2. **Appearance Mode**: Follow System, Light or Dark
3. **Preview** shows the settings in force

![Settings, Appearance & Language](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/settings-appearance.png)

The same section holds **Force Desktop Layout** (kept in this browser) and the interface language. Administrators set the **Instance theme** (theme and mode) there too: it applies to every account that has not chosen its own and to the sign-in page.

### From the sign-in page

The sign-in page has the same theme menu. A choice made there applies before you sign in; once signed in, the preference saved on your account applies.

---

## Light vs Dark Mode

**System** (Follow System) uses the device or browser preference (`prefers-color-scheme`) in either theme; **Dark** and **Light** override it.

---

## Theme Implementation

The colours are CSS tokens in `frontend/src/styles/tokens.css`, one block per theme and mode, selected by the `data-theme` (`atelier`, `aurore`, `sunset`, `metal`, `verre`, `encre`, `phosphore`) and `data-mode` (`dark`, `light`) attributes on the document root. `frontend/src/contexts/ThemeContext.jsx` sets these attributes and stores the choice. The main tokens:

```css
--bg, --panel, --raised, --hover       /* surfaces */
--text, --muted, --line, --control
--accent, --on-accent, --selected
--good, --warn, --bad                  /* states */
```

The set of themes is fixed: there is no custom theme.

---

## Troubleshooting

### Theme Not Changing
1. Hard reload: `Ctrl+Shift+R`
2. Check the browser keys `ucm-theme-family` and `ucm-theme-mode` in localStorage (DevTools → Application)
3. Try a different browser

### Theme Resets on Login
The preference saved on your account is applied at sign-in. Choose the theme again once signed in: it is then saved to your account.

### An Upgraded Account Opens in Atelier
The account was set to a 2.x theme that UCM no longer offers (Purple Night). Pick a theme to save a new preference.

### Colors Look Wrong
1. Check the `data-theme` and `data-mode` attributes on the `<html>` element and the token values (DevTools → Elements → Computed)
2. Test in a different browser
3. Clear the browser cache

---

## Accessibility

- Atelier keeps body text at 7:1 contrast and secondary text at 4.5:1 on every surface; Aurore keeps the same ratios over its glow
- States show as labelled pills, not as a colour alone
- For the plainest rendering, use **Atelier**; the browser zoom (`Ctrl` + `+`) enlarges the whole console

To check contrast yourself: Chrome DevTools → Lighthouse → Accessibility, or [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).

---

## Related Pages

- [User Settings](User-Settings)
- [Overview](Dashboard)
- [Troubleshooting](Troubleshooting)
