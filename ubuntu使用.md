```
压缩分割400M
$ tar cf - t |split -b 400m - ../android/env/

解压
cat a* | tar x
```