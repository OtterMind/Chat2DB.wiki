# 源码部署
## 运行环境
![image](https://github.com/chat2db/Chat2DB/assets/157001655/409a4f22-44dc-409f-a83a-18dcba2e8178)

_**注意**_：本项目必须由**Open JDK17及以上（不是Oracle JDK）**支持，Node版本在16及以上。

### 前端部署（本次部署默认由IDEA实现）
1. **进入目录**：首先进入项目工程的‘chat2db-client’目录下：
<img width="690" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/f0cb253c-ac20-48fa-9f4f-46c77bf8d83c">



2. **编译项目**：然后运行‘yarn’命令编译前端项目,耐心等待
<img width="691" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/32b24ee6-7086-4767-b47c-f453ef279620">



3. **启动项目**：使用‘yarn run start:web’打开项目。
<img width="690" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/f24dbf5a-817b-48af-a21a-2817846626a2">
<img width="691" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/78f829bb-f3ed-4203-b980-16a976e4efa1">



### 后端部署
1. **进入目录**：首先进入项目工程的chat2db-server目录下
<img width="690" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/8e6458ac-b27c-4e22-9838-f46b4e145422">




2. **清理编译**：清理并编译代码，跳过测试运行

命令： _mvn clean install -DskipTests_


<img width="691" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/75c16091-2f28-4492-b3be-695d809fda45">



3. **进入target目录**：

命令： _cd chat2db-server-start/target_



<img width="689" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/f2b45744-f9cc-4c7a-b28a-5ac65859d8c8">

4. **启动程序**：启动Java后端程序（本次部署默认由IDEA实现）

- 方式1:使用‘java -jar’命令启动项目
命令： _java -jar chat2db-server-start.jar --spring.profiles.active=release_

<img width="853" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/4bdc9dfc-e2e3-4b24-889b-e708be0d058d">



- 方式2:直接在IDEA的启动类中启动

<img width="1469" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/f0ad26e0-5dc8-4c02-966e-0eeb4680780b">


以上步骤完成后，就可以看到网页端已经成功打开啦！

<img width="1470" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/a8a6d9e2-8c1b-4d98-a269-06503b5e201c">



---

**可能会遇到的问题：**

_**Windows：**_

问题1：准备用yarn开启项目时报错：

> yarn : 无法加载文件
> C:\Users\AppData\Roaming\npm\yarn.ps1，因为在此系统上禁止运行脚本。有关详细信息，请参阅
> https:/go.microsoft. com/fwlink/?LinkID=135170 中的
> about_Execution_Policies。 所在位置 行:1 字符: 1  

**解决**：打开WindowsPowerShell命令窗口，使用命令发现是Windows自动禁止运行脚本（第一行），允许此系统运行脚本（第二行）

```bash
Get-ExecutionPolicy
Set-ExecutionPolicy RemoteSigned
```

问题2：yarn在安装时报以下错误：
 

>  yarn : 无法将“yarn”项识别为
> cmdlet、函数、脚本文件或可运行程序的名称。请检查名称的拼写，如果包括路径，请确保路径正确，然后再试一次   所在位置 行:1 字符:1

  
**解决**：首先查看了node的版本，然后下载yarn。

```bash
PS E:\Chat2DB\chat2db-client> node --version（查看node是否满足项目运行需要）
PS E:\Chat2DB\chat2db-client> npm i -g yarn（下载并安装yarn）
```

---

_**Mac：**_

问题3:在执行mvn clean install -DskipTests过程中报错：

```bash
Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.11.0:compile (default-compile) on project chat2db-server-tools-base: Fatal error compiling: java.lang.NoSuchFieldError: Class co
```

**解决** ：
1. 检查项目的maven配置是否有问题，确保你使用的 JDK 版本与 Maven 项目兼容：
![在这里插入图片描述](https://img-blog.csdnimg.cn/direct/2b124d20e40847f68864e7c4fc2a3d92.png)

2. 检查和设置 JAVA_HOME，确保你的系统配置了正确的 JAVA_HOME 环境变量，并且该变量指向一个兼容的 JDK 版本，将以下内容配置到. ~/.zshrc
![在这里插入图片描述](https://img-blog.csdnimg.cn/direct/ae757b4a50174425b22c0328de8af201.png)
![在这里插入图片描述](https://img-blog.csdnimg.cn/direct/7379d73abd304da7a417b388697a6d2e.png)


# Docker部署
## 命令行操作：
1. 拉取chat2db镜像
<img width="1219" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/b41e6639-0023-4de3-b6c4-94daac3d8398">

2. 查看镜像，可以看到拉取成功。
<img width="961" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/a4d5f608-7206-4cf8-be6c-3a3f19f32eec">


3. 设置镜像源，更改名称（chat2db）和端口号（10824），使用‘docker ps’可以看到正在运行中的容器。

命令：_**docker run -itd chat2db/chat2db:latest -p 10824:10824 --name chat2db**_

<img width="1218" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/26adca84-1641-4e9f-b592-87e2c0fdbba9">


4. 打开网页输入‘localhost：10824’成功！

<img width="1470" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/5d6ee97a-922b-4f8e-9d00-64fba580667c">




## 可视化操作（在客户端上操作）：

1. 打开docker客户端，在应用商店中搜索‘chat2db’，选择第一10K+下载量，最新版本并‘pull‘镜像

<img width="1470" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/5db1947b-6d82-448c-bc13-471f48d81ec5">

<img width="801" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/520b9d81-4147-4068-8761-d721a3b67a97">

2. 启动镜像

<img width="297" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/9010ecc2-656d-4aa1-badb-26102914d193">


<img width="1164" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/e9a0cf2b-8980-4439-9a9c-fb73b08f2abf">

3. 设置镜像参数

<img width="550" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/d722aed6-55f4-4f83-8dbf-7bf7202723b0">

4. 检查容器运行状态

<img width="298" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/593d6aec-78e1-41ff-8be1-dae4860ed1b1">


<img width="1122" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/ea0c8b84-bede-4e4d-a8ea-41226fa8d952">

5. 打开网页输入‘localhost：10824’成功！
<img width="1470" alt="image" src="https://github.com/chat2db/Chat2DB/assets/157001655/5d6ee97a-922b-4f8e-9d00-64fba580667c">
