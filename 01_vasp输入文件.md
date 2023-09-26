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





# POTCAR

```

```