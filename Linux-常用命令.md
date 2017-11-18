- 随机从目录中选取文件
```
shuf -zn8 -e all/*.txt | xargs -0 cp -vt sample/
```