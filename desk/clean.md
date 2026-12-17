[← Poco’s desk · 返回主页](https://github.com/Casp3rM0)

# List cleaner · 列表去重

从表格里复制一列数据，粘贴进脚本，保留每一项首次出现的位置。<br>
Paste a column from a spreadsheet and keep the first occurrence of each item.

```text
pear        pear
apple   →   apple
pear        桃子
桃子
```

**使用 · Use**

把下面的代码保存为 `clean.py`，运行 `python3 clean.py`，粘贴列表。用 Ctrl+D 结束输入，Windows 下用 Ctrl+Z 再回车。<br>
Save as `clean.py`, run `python3 clean.py` and paste the list. Finish with Ctrl+D, or Ctrl+Z then Enter on Windows.

```python
import sys

seen = set()
for line in sys.stdin:
    item = line.strip()
    if item and item not in seen:
        seen.add(item)
        print(item)
```

也可以直接读取文件。脚本会去掉空行和首尾空白，区分大小写。<br>
You can also read a file. Blank lines and surrounding whitespace are removed. Matching is case-sensitive.

```sh
python3 clean.py < list.txt
```
