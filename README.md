# Gobol Terminal Color

Independent Gobol terminal color package located at `C:\Users\35921\projects\color`.

## Import

```gobol
import color;
```

## String trait methods

With `TerminalColor` implemented for `str`, every string can be styled directly:

```gobol
"Red text".red()
"Blue text".blue()
"Custom foreground".color(4)
"256-color text".fg256(208)
"Truecolor text".rgb(255, 180, 60)
"Bold text".bold()
"Underlined text".underline()
"Red background".bg(1)
"RGB background".bg_rgb(30, 30, 30)
```

## API

- `reset()`
- Styles: `bold()`, `dim()`, `italic()`, `underline()`, `blink()`, `reverse()`, `hidden()`, `strike()`
- 16-color: `fg16(code)`, `bg16(code)`
- 256-color: `fg256(code)`, `bg256(code)`
- Truecolor: `fg_rgb(r, g, b)`, `bg_rgb(r, g, b)`
- Convenience: `fg_wrap(text, code)`, `bg_wrap(text, code)`, `rgb_wrap(text, r, g, b)`, `rgb_bg_wrap(text, r, g, b)`
- Combined style: `styled(text, style, foreground, background)`
- RGB adjustment: `adjust_rgb(r, g, b, dr, dg, db)`, `adjust_bg_rgb(...)`
- Convenience adjustment: `brighten_rgb(r, g, b, amount)`, `darken_rgb(r, g, b, amount)`
- RGB mixing: `blend_rgb(r1, g1, b1, r2, g2, b2, ratio)` where ratio is 0-100
- Printing: `print(text)`, `println(text)`, `print_rgb(text, r, g, b)`, `println_rgb(text, r, g, b)`

RGB values and 256-color codes are clamped to their valid ranges.

## Run

```powershell
cd C:\Users\35921\projects\color
grape run
```
