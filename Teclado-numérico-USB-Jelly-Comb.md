
(foto)

## Caracterísicas

* Teclado numérico de 19 teclas
* [Referencia en amazon](https://www.amazon.es/gp/product/B07CQGWNP2/ref=ppx_yo_dt_b_asin_title_o00__o00_s00?ie=UTF8&psc=1)

## Fase 1

En la primera fase se usan los mismos nombres de pines que se pueden leer en la **serigrafía** del **PCB** del interior

![](https://github.com/Obijuan/FPGA-keyboard/raw/master/wiki/jelly-keyboard/jelly-01.png)

Los pines **C** se refieren a columnas y los **R** a filas (rows). En total hay **12 pines**, **6 filas** y **6 columnas**


|      |  C8 | C9  | C17 | C18 | C19 | C13 |
|------|-----|-----|-----|-----|-----|-----|
|**R0**|  7  |     |  +  |  9  |  8  |     |
|**R1**|  4  | Back|     |  6  |  5  |     |
|**R2**|  1  |     |Enter|  3  |  2  |     |
|**R3**|     |     |     |  .  |  0  | 00  |
|**R4**|NumLo|     |     |  *  |  /  |     |
|**R5**|     |     |     |  -  |     |     |


La **matriz de conexionado** es así:

![](https://github.com/Obijuan/FPGA-keyboard/raw/master/wiki/jelly-keyboard/jelly-02.png)

**Matriz simplificada**

![](https://github.com/Obijuan/FPGA-keyboard/raw/master/wiki/jelly-keyboard/jelly-03.png)


