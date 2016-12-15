# seekシステムコール

ファイルの読み込み位置を移動させるシステムコール

##呼び出し方
```c
#include "(incdir)/yuri.h"

seek(int fd, off_t offset, int whence);
```
引数

u32_t fd

=>ファイルディスクリプタ

off_t offset

=>移動するオフセット

int whence

=>シーク方式

返り値

=>移動したオフセット

##サンプルコード

###ファイルをシークする

```c
u32_t fd = open("file.txt", O_RDONLY);

seek(fd, 16, SEEK_CUR);
```