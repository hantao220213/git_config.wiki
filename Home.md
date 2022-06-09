#  git clone 不能访问https 解决步骤；
* git config --list --show-origin 查看git默认配置。
* git config --global http.sslverify false 不起用ssh
* git config --global url."https://".insteadOf git://  将https 转为git
* 仓库地址前缀https换成 git (vim .git/config)
* vim /home/xxx/.gitconfig 文件中 git转为https 的删除





