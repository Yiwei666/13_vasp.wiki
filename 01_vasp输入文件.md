# 输入文件

* 对于VASP计算来说，INCAR ， KPOINTS， POSCAR 和POTCAR 是必不可少的输入文件，必须有

   * INCAR 告诉VASP算什么，怎么算。
   * KPOINTS 包含计算的K点信息（K点是什么，这个问题很抽象，脑子里先记住，计算的时候必须有这个东西）。
   * POSCAR是计算模型结构的文字描述，也就是各个原子在xyz方向的坐标信息。
   * POTCAR对应的是计算过程中每个原子的平面波基组，描述体系中对应的原子核和电子的相关信息。

# INCAR




# KPOINTS


# POSCAR

```
O atom in a box
1.0 ! universal scaling parameters
8.0 0.0 0.0 ! lattice vector a(1)
0.0 8.0 0.0 ! lattice vector a(2)
0.0 0.0 8.0 ! lattice vector a(3)
O           ! O element
1           ! number of atoms
Cartesian   ! positions in
cartesian
coordinates
0 0 0
```


    第一行：同样随便写，但不能不写；
    第二行：Scale factor，称为缩放系数，这里是1.0；简单介绍下缩放系数：
    本例子中我们把O原子放在一个Box里面，box尺寸为8 $\times$ 8 $\times$ 8 $\AA{^3}$
    如果把1.0 改成1.1， 那么box的尺寸就是8.8 $\times$ 8.8 $\times$ 8. $\AA{^3}$
    如果要改变scale factor，要保持体系是分数坐标系。（下面会介绍到。）

    本人喜欢一直用1.0。然后直接改box大小。

    第三到五行：是组成格子的三条边的坐标信息；从原点出发，在xyz轴上分别取8$\AA$。这个很容易理解；
    第六行：体系中的元素，这里我们算的是氧原子，所以写：O，即氧的元素符号。需要注意的有以下几点：
    vasp4.xx版本里面没有这一行，不过现在几乎没人用4.X的版本了；但是如果你接触到ASE，会发现ASE默认保存的POSCAR是4.X的版本；这个要注意。
    O的符号和数字0容易混淆，一定要注意；
    第一个元素符号要顶格写，前面不要有空格，有可能会出错；
    如果计算文件夹里面，已经有与结构相一致的POTCAR，那么POSCAR里面即使删了这一行有不会影响计算，VASP计算的时候按照VASP4.X的格式读取，但输出文件CONTCAR中会把该行自动加上，加上的元素则以POTCAR为准。（新手跳过）
    第七行：与第六行中元素相对应的原子数目，这里我们只有1个氧原子，所以写成1；
    第八行：体系中原子的坐标系，可以为笛卡尔坐标，也可以为分数坐标系。注意的有以下几点：
    C或者c代表笛卡尔坐标， D或者d代表分数坐标系；
    这一行同KPOINTS的第三行一样，即只认第一个字母；Cartesian和cat效果一样， Direct 和 dog 效果一样。
    VASP输出文件CONTCAR里面采用的是分数坐标系。
    第九行：体系中原子的坐标信息。这里我们把O原子放到了原点（0.0 0.0 0.0）的位置，大家也可以随便放一个位置，比如：（4.0 5.0 6.0），（1.1 2.5 6.5）都是可以的。由于周期性的存在，不管你怎么放，相邻两个格子之间氧原子的距离都是一样的。
    写完之后，和INCAR，KPOINTS文件一样，直接保存成POSCAR即可。




# POTCAR

```

```


**参考资料**

https://lvaspthw.readthedocs.io/en/latest/LVASPTHW/Ex_07/
