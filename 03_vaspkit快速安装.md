# 安装步骤

1. 使用wget下载vaspkit的安装包到自定义的目录

```
wget -O vaspkit.1.4.1.linux.x64.tar.gz https://sourceforge.net/projects/vaspkit/files/Binaries/vaspkit.1.4.1.linux.x64.tar.gz/download
```

2. 对安装包进行解压缩

```
tar -zxvf vaspkit.1.4.1.linux.x64.tar.gz
```

3. 将解压缩目录中的配置文件`how_to_set_environment_variable`复制到当前用户的家目录下`~/.vaspkit`，如果当前用户为root，则家目录位于`/root`。使用`cd`命令可以直接进入家目录

```
cp -f how_to_set_environment_variable  ~/.vaspkit
```

注意：`~/.vaspkit` 是隐藏文件，需要使用如下命令才能列出

```
ls -a
```

4. 编辑配置文件，指定赝势路径、python路径等

```
vi ~/.vaspkit
```






# 参考资料

- vaspkit官网：https://vaspkit.com/installation.html

