# 命令方式删除CF KV空间
1. 装 Node.js（LTS 版）

去官网 https://nodejs.org
 下载 Windows Installer (.msi) LTS（比如 20.x），双击安装。

关键：安装向导里 务必勾选 Add to PATH（默认一般勾着，别取消）。


通过ID删除指定KV空间
```
npx wrangler kv namespace delete 空间ID
```
通过名称删除指定KV名称的空间(加y跳过确认)
```
npx wrangler kv namespace delete 空间名称 -y
```
查看KV列表
```
npx wrangler kv namespace list
```
