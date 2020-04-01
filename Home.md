1. # Mac-Record
mac开发环境记录

### 软件
##### 1.坚果云 [地址](https://www.jianguoyun.com/s/downloads)
	主要用于保存经常编辑备份的文件，如keepassxc的数据库
##### 2.keepassxc [地址](https://github.com/keepassxreboot/keepassxc)
	穷孩子的密码管理工具，当时用不起1Password另外找的
##### 3.Mounty [地址](https://mounty.app/)
	用于以读写模式在macOS下重新挂载受写保护的NTFS卷
##### 4.spectacle [地址](https://www.spectacleapp.com/)
        快捷键调整窗口,(Magnet Mac更好用，但是收费)
### 开发环境
##### MySQL [地址](https://dev.mysql.com/downloads/)
        选MySQL Community Server
        安装后执行vim ~/.bash_profile
        添加PATH=${PATH}:/usr/local/mysql/bin
        最后在命令行输入source ~/.bash_profile

### idea配置
##### 1.设置Tab多行显示
 > Preferences: Editor > General > Editor Tabs 
* 去勾 Show tabs in one row  显示几行
* Tab limit:99 限制数量
##### 2.自动导包
 > Preferences: Editor > General > Auto Import 
* 勾 Add unambiguous imports on the fly：快速添加明确的导入。
* 勾 Optimize imports on the fly：快速优化导入，优化的意思即自动帮助删除无用的导入。
##### 3.补全代码
> Preferences: Editor > General > Code Completion
* 去勾 Match case 
* 勾 insert selected suggestion by pressing space,dot,or other context-dependent keys 输入点或空格时自动进行代码补全
* 勾 show full method signatures 显示参数的完整信息
* show the parameter info popup in 100 ms 在100ms时自动展示文档
