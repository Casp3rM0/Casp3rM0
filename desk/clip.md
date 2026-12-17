[← Poco’s desk · 返回主页](https://github.com/Casp3rM0)

# Link clipper · 网页转 Markdown 链接

把网页标题和地址合成一条 Markdown 链接，方便贴进笔记。<br>
Turn a page title and URL into a Markdown link for your notes.

```md
[Poco’s notes](<https://example.com/notes>)
```

**安装 · Setup**

新建浏览器书签，命名为「复制链接」，把下面一整行填进书签的网址栏。<br>
Create a bookmark named “Link clipper” and paste this entire line into its URL field.

```javascript
javascript:(()=>{const t=(document.title.trim()||location.hostname).replace(/\s+/g,' ').replace(/[\\[\]_*~`<>]/g,c=>'\\'+c);prompt('复制链接 / Copy link','['+t+'](<'+location.href+'>)')})()
```

**使用 · Use**

在普通网页上点击书签，复制弹窗里的文字。分享前记得检查网址里有没有私人参数。<br>
Click the bookmark on a web page and copy the result. Check the URL for private parameters before sharing.
