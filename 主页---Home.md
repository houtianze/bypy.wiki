# 欢迎来到bypy的wiki！/ Welcome to the bypy wiki! 

### 有啥经验交流，使用技巧，注意事项之类的就直接加到这里吧。谢谢。
### You can share your experiences, tips and gotchas here, thanks.



### 首次授权登陆百度云失效后，如何开启第二次授权？
首次配置成功，但由于修改了百度云的密码，导致不能同步，请问，如何再次进行授权？

#### 更新token方法：
1. 删除旧token（请慎用-rf参数）：
```
rm -rf ~/.bypy
```
2. 登入百度网盘，在`https://passport.baidu.com/accountbind?tpl=`上将原有的“百度个人云存储Python客户端”删除；
3. 重新获取token：
```
./bypy.py info
```
4. 这时，按照bypy.py的提示，浏览百度网盘的账号授权网页，同意连接，再复制token；
5. 然后回到终端将token粘贴到终端命令行，回车，have fun！