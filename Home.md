# Welcome to the compiler wiki!

### memo
yaccのメインの関数名は%start hogeのhoge  
型は(lexer)-> lexbuf -> exp(=Syntax.t)

### バイナリ形式PPM
ヘッダはASCIIで
```
P6
64 64
```
各ピクセルのRGBを3Byteで書く。改行はなし