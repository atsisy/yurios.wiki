# readシステムコール

いろんなところから読み込むシステムコール

##呼び出し方
```c
#include "(incdir)/yuri.h"

u32_t read(u32_t fd, char *buf, u32_t count);
```
引数

u32_t fd

=>ファイルディスクリプタ

char *buf

=>データを読み込むバッファ

u32_t count

=>読み込むバイト数

返り値

=>読み込んだバイト数

##サンプルコード

###ファイルから読み取る

```c
char buf[512];
int fd = open("file.txt", O_RDONLY);
read(fd, buf, 512);
```


###標準入力から読み取る

```c
char buf[512];
read(stdin, buf, 512);
```
