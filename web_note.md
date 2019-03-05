1.登录云服务器,点击“登录”
![云主机控制台](https://github.com/MrSUhj/web_note/blob/master/云主机控制台.jpg)
2.点击“立即登录”
 ![](https://github.com/MrSUhj/web_note/blob/master/lijidenglu.jpg)
3.用户名注意是：root,密码为创建云主机时的密码，点击“确认”
 ![](https://github.com/MrSUhj/web_note/blob/master/denglujiemian.jpg)

登录成功后会进入一个这样的界面
 ![](https://github.com/MrSUhj/web_note/blob/master/yuncmd.jpg)
4.在上图命令行下安装gcc， 
在终端输入以下命令: 
sudo apt-get install build-essential 
sudo apt-get install gcc 
sudo apt-get install g++
或者参考下面链接，用yum安装。如果yum也未安装，请用wget命令
https://blog.csdn.net/stonexmx/article/details/51072287
5.按照下面链接步骤配置nginx
https://baijiahao.baidu.com/s?id=1609639479375276185&wfr=spider&for=pc
6.配置成功后，在浏览器输入公网IP地址可以看到如下界面
 ![](https://github.com/MrSUhj/web_note/blob/master/success_nginx.jpg)
这个界面其实就在云主机的/usr/local/nginx/html/ 目录下，所以我们把自己写好的html文件传到该目录下就可以了。
先cd /usr/local/nginx/html/,然后mv index.html old_index.html（修改文件名，避免后面上传的index.html文件重名）
7.上传本地文件至云服务器
打开本地主机的cmd。我写好的html文件存放在D:\web_kaifa\libai\。
在本地的终端上才能将本地的文件拷入服务器
输入命令：
D:\web_kaifa\libai\index.html root@129.28.37.182: /usr/local/nginx/html/index.html
输入登录云主机的密码
上传成功见下图
 ![](https://github.com/MrSUhj/web_note/blob/master/upload_img.jpg)
然后在浏览器输入：129.28.37.182\index.html，就可以看到自己写的那个界面。
 ![](https://github.com/MrSUhj/web_note/blob/master/upload_part.jpg)
我写了几个html,所以多上传了几次，应该有直接上传文件夹的方法吧。这个下次找找看。
 
之前上传的时候没有上传到云服务器的/usr/local/nginx/html/目录下，所以一直没成功。
临时写个一个文档，方便下次配置，希望对大家有帮助。/黑脸

小组成员遇到的问题：
1.中文乱码问题，在书写html文件时未加上utf-8
2.重装系统后向云服务器上传文件失败，如果之前向云服务器传输过文件，本地C盘的.ssh文件夹下会留下痕迹。重装系统后验证key值改变，验证方式的key值改变，所以会导致上传文件失败。解决办法是：根据错误提示，删除C盘.ssh文件夹下的文件。
