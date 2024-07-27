# 最全Eclipse安装和配置环境教程（图文详解）
https://blog.csdn.net/maiya_yayaya/article/details/132208892


![image](https://github.com/user-attachments/assets/c6be6271-4e28-4d0d-aa5a-a46455218677)

1主菜单 
2包资源管理器视图 
3编辑器Text editor 
4工具栏tool bar 
5透视图快捷按钮
6大纲视图 
7视图快捷按钮 
8状态栏 
9问题视图

![image](https://github.com/user-attachments/assets/7f11a266-81cb-4cd5-a1c7-681c4c819e9f)

## 常用设置：
**设置主题色**：切换设置自带黑色“Dark”主题：Window –> Preferences –> General –>Appearance –> Theme。直接换到“Dark”主题就行。<br>

**更改字体和背景色**：选择所需修改的颜色项：在"Colors and Fonts"界面中，可以看到各种各样的颜色设置选项，包括编辑器、控制台、注释等。
如果我们想要修改编辑器（Text editor）的背景颜色，可以展开"Basic"选项，然后选择"Text Editors"。在右侧的面板中，你可以找到"Background color"选项
设置代码字体和大小：Window –> Preferences –> General –> Appearance –> Colors and Fonts，在“Colors and Fonts”中选择“Basic”–>”Text Font”，然后根据个人需要进行设置，参考链接：
https://cloud.tencent.com/developer/article/1795242

**对齐代码：右键点击代码编辑区域，选择 Source > Format**


# eclips 如何与github链接
使用SSH code 和eclips关联：
https://cloud.tencent.com/developer/article/1455729

eclipse中使用github之public key的生成和设置
https://blog.csdn.net/wu631464569/article/details/52038204

* HTTPS:
优点:更容易设置，因为它只需要用户名和密码（或个人访问令牌）。
不需要额外的配置，如 SSH 密钥。
**缺点:每次推送或拉取时需要输入用户名和密码，除非你使用 Git 凭据缓存。**
* SSH:
优点:更安全，因为它使用公钥加密。**一旦设置好 SSH 密钥，以后就不需要输入用户名和密码了。**
缺点:设置稍微复杂一些，因为需要生成并配置 SSH 密钥。

**[rejected - non-fast-forward] 表示你的本地仓库和远程仓库的历史不匹配，无法进行简单的快速前进（fast-forward）合并**，可以选择右下角push and commit 边上的force；

# 语法
**Project（命名小写，Java程序的最上级）>package（命名小写）>class（首字母大写：HelloWorld, Person）>method；**

**如何注释：/*中间是注释掉的内容*/**

**main方法是Java程序的入口点：**
其标准定义是public static void main(String[] args)程序用于从这里开始执行，没有这个无法运行
一个java项目的初始框架:
> public class World {<br>
> public static void main(String[] args) { <br>
> //your code here}<br>
> 	}<br>	    
> 	


**import java.util.*;**<br>
Java的实用工具类库java.util包。在这个包中，Java提供了一些实用的方法和数据结构。本章介绍Java的实用工具类库java.util包。在这个包中，Java提供了一些实用的方法和数据结构。例如，Java提供日期(Data)类、日历(Calendar)类来产生和获取日期及时间，提供随机数(Random)类产生各种类型的随机数，还提供了堆栈(Stack)、向量(Vector) 、位集合(Bitset)以及哈希表(Hashtable)等类来表示相应的数据结构

**Scanner类方式输入数字：**
> Scanner scanner = new Scanner(System.in);<br>
> System.out.print("Enter a int : ");<br>
> int a=scanner.nextInt();<br>





