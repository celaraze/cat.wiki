基于 Python 的开源项目 `https://github.com/huashengdun/webssh`，在服务器端配合 Chemex 同时部署 Web SSH 后可以直接在设备管理界面对标识为 Linux 的设备主机进行 SSH 在线访问。

## 安装

`pip install webssh` 或者 `pip3 install webssh`，按照本地的 Python 环境选择。

## 开启服务

`wssh --port=8222`，成功后即在本地 `8222` 端口上启动 Web SSH 服务。

## Web访问

此时可以通过访问 `http://127.0.0.1:8222/?hostname=test.com&username=root&password=123456&command=ls` 来进行远程访问，此处的 `password` 字段为 `base64` 编码后的密码字符串，`command` 参数为当连接建立后执行的自定义命令。