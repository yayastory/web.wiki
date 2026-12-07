Welcome to the web wiki!
# download

https://wordpress.org/
下载wordpress

<img width="451" height="310" alt="Screenshot 2026-12-07 at 12 59 50" src="https://github.com/user-attachments/assets/9bbb34d5-46f2-4c0e-82d9-b545f81145ac" />

<img width="719" height="715" alt="Screenshot 2026-12-07 at 13 24 58" src="https://github.com/user-attachments/assets/52ccaed1-3a63-45e7-b863-8c413090287d" />

<img width="312" height="292" alt="Screenshot 2026-12-07 at 13 27 15" src="https://github.com/user-attachments/assets/680f89c6-cbdb-4ffd-8e10-db064f8dbb59" />
记得同意权限。

configure改名字，防止冲突。
<img width="623" height="272" alt="Screenshot 2026-12-07 at 14 50 06" src="https://github.com/user-attachments/assets/ddee480c-c399-4964-bb84-b9b5824b6c0a" />

删除public文件
go xamp - htdoc - 删除这个文件夹里的所有内容

<img width="415" height="225" alt="Screenshot 2026-12-07 at 15 01 47" src="https://github.com/user-attachments/assets/dc4f7905-eaaf-490e-a12f-f36a6c666abc" />

在刚刚删除的地方，copy上下载的wordpress压缩包并解压，然后再把解压包里的所有文件在cut到当前地址
<img width="537" height="366" alt="Screenshot 2026-12-07 at 15 06 14" src="https://github.com/user-attachments/assets/40fe84cf-47f8-4699-be71-9ebaa74aaaf9" />

<img width="374" height="200" alt="Screenshot 2026-12-07 at 15 07 33" src="https://github.com/user-attachments/assets/f683d510-f176-4abf-b743-1d92bbcdd9e2" />

重新刷新后，就会发现里面的界面变成了登陆加载界面。
<img width="1070" height="676" alt="Screenshot 2026-12-07 at 15 09 09" src="https://github.com/user-attachments/assets/02554e8e-480a-420e-a3a2-41f0ed2c4edf" />

待会儿在这个文件里写入permission
<img width="346" height="175" alt="Screenshot 2026-12-07 at 15 16 54" src="https://github.com/user-attachments/assets/5df41c79-f1f1-4730-a142-f8284c49ab94" />

# start the sham server 

xampp - start your server
<img width="629" height="353" alt="Screenshot 2026-08-17 at 11 33 23" src="https://github.com/user-attachments/assets/f8f4e483-4885-4193-bc89-45003b3bf3a2" />

<img width="447" height="259" alt="Screenshot 2026-08-17 at 11 34 13" src="https://github.com/user-attachments/assets/5a59e45b-e59c-4204-9bb9-0a3a6a784d34" />


<img width="315" height="203" alt="Screenshot 2026-08-17 at 11 35 42" src="https://github.com/user-attachments/assets/0ad974bc-ee81-4eea-9ab2-51ac0818bbb1" />

**htdoc folder is the folder that holding all public files. so you can just copy all wordpress doc into here.**

## change the permission
<img width="713" height="381" alt="Screenshot 2026-08-17 at 11 39 10" src="https://github.com/user-attachments/assets/6820e2b3-dec3-4117-8358-3d0d4f662470" />

change the permission of **xamp**: read and write

<img width="717" height="328" alt="Screenshot 2026-08-17 at 11 43 43" src="https://github.com/user-attachments/assets/25eaec2f-9bf5-4dfe-91c7-47d85920122b" />

change the permission of **htdoc** of **hp-content**: read and write

also change the permission **htdoc** of **hp-content** - **plugin** and **theme** **htdoc** of **hp-content**

## login the locahost admin setting
地址栏里输入:localhost::8080/phpmyadmin
user name: biting
password: qwert

<img width="1257" height="735" alt="Screenshot 2026-08-17 at 11 58 14" src="https://github.com/user-attachments/assets/ef7b86ed-2706-43bb-a2dd-4647ebef8baf" />

## add the new user:
if you want to check the data base or add the new user:
**http://localhost:8080/phpmyadmin/**
database:
<img width="1154" height="659" alt="Screenshot 2026-08-17 at 11 52 49" src="https://github.com/user-attachments/assets/5d1c6c29-7533-4185-a451-a5188b7dca99" />

go to user account
<img width="871" height="634" alt="Screenshot 2026-08-17 at 11 53 46" src="https://github.com/user-attachments/assets/dc9f34fc-0ca9-4cba-be76-e08e474cc08e" />

<img width="1045" height="396" alt="Screenshot 2026-08-17 at 11 58 54" src="https://github.com/user-attachments/assets/21f0eef4-88f6-4504-8cb6-7aefd8062eff" />

另外，在admin界面里新增一个database name：wpp
<img width="1025" height="435" alt="Screenshot 2026-12-07 at 15 47 02" src="https://github.com/user-attachments/assets/164a0ea5-3521-463b-9809-529c1342dffb" />

在登陆界面同样写上 wpp才能登陆

登陆：
# bug fixed
1.confidential
<img width="311" height="359" alt="Screenshot 2026-09-12 at 13 23 19" src="https://github.com/user-attachments/assets/f112ee27-1bd5-47aa-aff1-4d06c01de9c8" />

2.htdoc wp-config.php

<img width="455" height="313" alt="Screenshot 2026-09-12 at 13 24 14" src="https://github.com/user-attachments/assets/782325f1-308e-4701-a3aa-91ff6746edb9" />

**3.增加第86行 的define**
define('FS_METHOD'，'direct')；

<img width="735" height="468" alt="Screenshot 2026-09-12 at 13 26 24" src="https://github.com/user-attachments/assets/49f11464-813e-4df7-b745-136d89475a33" />







