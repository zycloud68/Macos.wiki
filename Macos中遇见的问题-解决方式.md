# Homebrew安装app出现的问题
curl: (7) Failed to connect to desktop.githubusercontent.com port 443: Connection refused
## 第一种解决方式：
在可以实现科学上网的前提下执行：
- 将7890 和 789 需要换成你自己的端口
- export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:789。
## 第二种解决方式：
在网络中将DNS改为8.8.8.8 或者114.114.114.114
## 第三种解决方式：
https://zhuanlan.zhihu.com/p/124199138

