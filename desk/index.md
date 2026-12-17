[← Poco’s desk · 返回主页](https://github.com/Casp3rM0)

# File index · 文件清单

给一个文件夹做目录，把子文件夹里的文件也列出来。<br>
List the files in a folder and its subfolders, one relative path per line.

```text
notes/ideas.md
notes/读书笔记.md
photos/morning light.jpg
```

**使用 · Use**

在 macOS 或 Linux 的终端进入目标目录，再运行下面的命令。<br>
In a macOS or Linux terminal, open the folder you want to list and run this command.

```sh
find . -name '.*' ! -name . -prune -o -type f -print | sed 's|^\./||' | LC_ALL=C sort
```

命令只打印清单，跳过隐藏文件、隐藏目录和符号链接。文件名中的换行会分成多行。<br>
This prints the list without changing files. Hidden entries and symbolic links are skipped. Names containing line breaks span multiple lines.
