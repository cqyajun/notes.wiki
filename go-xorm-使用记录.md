~/.zshrc  无法匹配参数

setopt no_nomatch  

1、安装 go-xorm

 go get github.com/go-xorm/cmd/xorm
 go build -tags mysql

 export PATH=$PATH:/Users/iii/go/src/github.com/go-xorm/cmd/xorm

例子：
setopt no_nomatch
source ~/.zsh/zsh-autosuggestions/zsh-autosuggestions.zsh
export PATH=/opt/local/bin:/opt/local/sbin:$PATH
export PATH=$PATH:/Users/iii/devtools/androidsdk/platform-tools
export PATH=$PATH:/usr/local/opt/mysql@5.7/bin
export PATH=$PATH:/Users/iii/go/src/github.com/go-xorm/cmd/xorm

2、使用

xorm reverse mysql root:root@/xorm?charset=utf8 /Users/iii/go/src/github.com/go-xorm/cmd/xorm/templates/goxorm

会创建对应的 文件




