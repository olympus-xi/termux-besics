# clang

ใช้คอมไพล์ภาษา C

```bash
pkg install clang
clang --version
```

ตัวอย่างไฟล์ `hello.c`

```c
#include <stdio.h>

int main(void) {
    printf("สวัสดีจาก C\n");
    return 0;
}
```

คอมไพล์แล้วรัน

```bash
clang hello.c -o hello
./hello
```
