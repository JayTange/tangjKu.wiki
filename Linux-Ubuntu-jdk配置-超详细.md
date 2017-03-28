##### 一、下载JDK
- jdk版本建议是gz形式的，rpm是RedHat里面的命令，所以下载rpm格式的时候回遇到问题

##### 二、 打开虚拟机，创建目录
1 创建目录 #mkdir home
2 转到该目录下 cd home
3 输入rz，选择下载好的.gz文件

##### 三、解压
输入命令 tar -xvzf jdk-7u25-linux-x64.tar.gz
解压的时候就会冒出一大串，说明解压成功

#### 四、配置环境变量
输入命令 vi ~/.bashrc,进入vim模式进行编辑
修改如下：

 
    export JAVA_HOME=/home/codebrother/jdk/jdk1.7.0_25
    export JAVA_BIN=$JAVA_HOME/bin
    export JAVA_LIB=$JAVA_HOME/lib
    export CLASSPATH=.:$JAVA_LIB/tools.jar:$JAVA_LIB/dt.jar
    export PATH=$JAVA_BIN:$PATH
 

#### 五、查看

- 输入java-version

#### 参考资料
- [可参考][1]

[1]:http://www.cnblogs.com/007sx/p/5995064.html