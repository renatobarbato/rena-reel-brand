# Brand rena-reel

Asset di identità visiva condivisi tra app e login Auth0.

| File | Uso |
|---|---|
| `rena-reel-logo.svg` / `.png` | Lockup orizzontale (mark + wordmark chiaro) per sfondi scuri — login Auth0 |
| `rena-reel-mark.svg` / `.png` | Solo mark su riquadro scuro — icona/avatar |

Palette dell'app (`src/videolog/app/renderer/styles.css`):

| Ruolo | Valore |
|---|---|
| Sfondo | `#101012` |
| Pannello | `#17171a` |
| Testo | `#ececf0` |
| Testo secondario | `#9b9ba5` |
| Accento / bottone | `#e3a15a` |
| Testo su accento | `#1d1307` |
| Bordo | `#2a2a30` |
| Font | system (SF Pro / Helvetica Neue) |

## Auth0 — tema scuro (New Universal Login)

Auth0 Dashboard → **Branding → Universal Login → Customize**:

- Logo: carica `rena-reel-logo.png` (o `.svg`); sfondo trasparente, wordmark chiaro
  pensato per pagina scura.
- Page background: `#101012`
- Primary button: `#e3a15a`
- Button text: `#1d1307` (se il campo è esposto; altrimenti Auth0 sceglie il contrasto)
- Font: system / sans-serif del sistema
- Page template: centered

Se il tenant usa la **Classic Universal Login**, il tema scuro completo (card
`#17171a`, bordi `#2a2a30`, testo `#ececf0`) va nel template HTML/CSS
personalizzato.
