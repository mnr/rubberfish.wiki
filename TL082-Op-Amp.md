
http://www.ti.com/lit/ds/symlink/tl082-n.pdf

| pin | TL082 | TL082 | pin |
|---|---|---|---|
|  signal to [L293d motor driver](L293-Quadruple-Half-H-Motor-Driver)  | Output A | V+ | +5v |
| Speaker out from PAM 8406   | Inverting Input A | Vout B | [RPi GPIO](Raspberry-Pi-GPIO-Pinout) |
|  Speaker in from PAM 8406 | Non-Inverting Input A | Inverting Input B | patched to Vout B |
| gnd  | V- | Non-Inverting Input B | Copy of Signal to [L293d Motor driver](L293-Quadruple-Half-H-Motor-Driver) |

PAM 8406 -> [PAM8406 MiNi Amplifier Board Module(5W+5W) D Class Amplifier Board](https://www.amazon.com/gp/product/B017CWRYD4/) )
