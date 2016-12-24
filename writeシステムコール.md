# writeシステムコール

いろんなところに書き込むシステムコール

##呼び出し方
```c
#include "(incdir)/yuri.h"

u32_t write(u32_t fd, char *buf, u32_t count);
```
引数

u32_t fd

=>ファイルディスクリプタ

char *buf

=>書き込むデータを保持したバッファ

u32_t count

=>書き込むバイト数

返り値

=>書き込んだバイト数

##サンプルコード

###ファイルに書き込む

```c
char buf[512] = "yuri os is the best(?).";
int fd = open("file.txt", O_RDONLY);
write(fd, buf, 512);
```


###標準出力に書き込む

```c
char buf[512] = "yuri os is the best(?)";
write(stdout, buf, 512);
```
