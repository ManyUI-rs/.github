# ManyUI-rs

![The ManyUI-rs mark and wordmark on dark and light backgrounds, with avatar sizes](preview.png)

The four panels fold into one M. They represent one document presented through many interfaces.

| Use | File |
| --- | --- |
| GitHub organization avatar | [manyui-github.png](manyui-github.png) (1024 × 1024) |
| Smaller avatar | [manyui-github-256.png](manyui-github-256.png) (256 × 256) |
| Editable square avatar | [manyui-avatar.svg](manyui-avatar.svg) |
| Transparent mark | [SVG](manyui-symbol.svg) or [PNG](manyui-symbol.png) |
| Single-colour mark | [manyui-mono.svg](manyui-mono.svg) |
| Horizontal logo on a dark background | [manyui-on-dark.svg](manyui-on-dark.svg) |
| Horizontal logo on a light background | [manyui-on-light.svg](manyui-on-light.svg) |

Use the square avatar as supplied. Its margins fit square and circular crops. Keep the four panels in order. All lettering is drawn as paths. The SVGs use no external fonts or resources.

## Colours

| Surface | Left panel | Left fold | Right fold | Right panel | Lettering |
| --- | --- | --- | --- | --- | --- |
| Midnight `#03062A` | `#FF5100` | `#FFA347` | `#23F3DA` | `#096AFF` | `#FAFBFF` |
| White | `#E94400` | `#FF962D` | `#00B7A7` | `#0757DF` | `#03062A` |

## GitHub profile README

Place both horizontal SVGs next to the README and use GitHub's theme preference.

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="manyui-on-dark.svg">
  <img src="manyui-on-light.svg" alt="ManyUI-rs" width="370">
</picture>
```
