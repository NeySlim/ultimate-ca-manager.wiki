# Theme Customization Guide

**Version:** 2.254.1

UCM features 3 color schemes with light and dark mode support (6 variants total).

---

## Available Themes

### Gray (Default)
- **Light**: Clean professional palette with neutral tones
- **Dark**: Deep charcoal with subtle blue-gray accents
- **Best For**: Professional environments, corporate use

### Purple Night
- **Light**: Soft lavender and purple tones
- **Dark**: Deep purple with vibrant accents
- **Best For**: Tech companies, modern startups

### Orange Sunset
- **Light**: Warm orange and amber tones
- **Dark**: Rich dark background with golden highlights
- **Best For**: Creative teams, energetic environments

---

## Screenshots

| Theme | Light | Dark |
|-------|-------|------|
| Gray | ![Gray Light](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/dashboard.png) | ![Gray Dark](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/dashboard-dark.png) |
| Purple Night | ![Purple](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/theme-purple-night.png) | |
| Orange Sunset | ![Sunset](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/dev/docs/screenshots/theme-orange-sunset.png) | |

---

## Changing Themes

### From the user menu (logged in)

1. Open the user menu at the bottom of the sidebar (on a phone, the **palette icon** of the header)
2. Pick one of the 3 color themes
3. Pick the mode: **Follow System**, **Dark** or **Light**

The choice applies at once, without a page reload, and is saved as a preference of your account on the server: it follows you to another browser.

### From Settings

1. Go to **Settings → Appearance & Language**
2. **Color Theme**: click a theme card
3. **Appearance Mode**: Follow System, Dark or Light

### From the login page

The login page has a theme selector with the same three modes. A choice made there applies to the login page only: after signing in, the preference saved on your account applies.

---

## Light vs Dark Mode

**Follow System** uses the OS or browser preference (`prefers-color-scheme`); **Dark** and **Light** override it.

What changes between modes: backgrounds, text, borders and scrollbars. The accent color stays the theme's.

---

## Theme Implementation

Themes are defined in `frontend/src/contexts/ThemeContext.jsx`, which sets CSS variables on the document for each theme and mode combination (no separate CSS file per theme). The main variables:

```css
--bg-primary, --bg-secondary, --bg-tertiary     /* backgrounds */
--text-primary, --text-secondary, --text-tertiary
--accent-primary, --accent-success, --accent-warning, --accent-danger
--border
```

The set of themes is fixed: there is no custom theme.

---

## Theme Comparison

| Theme | Accent color | Use Case |
|-------|--------------|----------|
| **Gray** | Blue (#4F8EF7) | Corporate, Professional |
| **Purple Night** | Purple (#A855F7) | Tech, Innovation |
| **Orange Sunset** | Orange (#F97316) | Creative, Energetic |

---

## Troubleshooting

### Theme Not Changing
1. ✅ Hard reload: `Ctrl+Shift+R`
2. ✅ Check the browser keys `ucm-theme-family` and `ucm-theme-mode` in localStorage (DevTools → Application)
3. ✅ Try a different browser

### Theme Resets on Login
The preference saved on your account is applied at login. Choose the theme again once signed in: it is then saved to your account.

### Colors Look Wrong
1. ✅ Check the CSS variable values on the document root (DevTools → Elements → Computed)
2. ✅ Test in a different browser
3. ✅ Clear the browser cache

---

## Mobile Theming

The same themes apply on a phone; the header's palette icon opens the theme menu, and the theme gallery of Settings shows two cards per row on small screens (three on larger ones).

---

## Accessibility

### WCAG AA Compliance

All themes meet WCAG AA standards:
- ✅ **Text Contrast**: 4.5:1 minimum (normal text)
- ✅ **Large Text Contrast**: 3:1 minimum (18pt+)
- ✅ **UI Component Contrast**: 3:1 minimum (buttons, borders)
- ✅ **Focus Indicators**: Visible keyboard focus
- ✅ **Color Independence**: Not relying on color alone

### Testing Contrast

Use browser DevTools or online tools:
```bash
# Lighthouse in Chrome DevTools
Ctrl+Shift+I → Lighthouse → Accessibility

# Online tool
https://webaim.org/resources/contrastchecker/
```

### High Contrast Mode

For users with visual impairments:
1. Use the **Gray** theme in dark mode for maximum contrast
2. Enable OS high contrast mode (Windows/macOS)
3. Browser zoom: `Ctrl + +` to increase text size

---

## Related Pages

- [User Settings](User-Settings)
- [Dashboard Overview](Dashboard)
- [Troubleshooting](Troubleshooting)

---

**Last Updated**: 2026-11-08
