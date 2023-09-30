# 能带计算基本流程

- **计算流程**

1. Materials project获取POSCAR、INCAR等文件
1. 按照POSCAR中元素顺序生成POTCAR文件
1. 静态自洽计算获取CHGCAR文件
1. vaspkit导出高对称性 KPOINTS 和 基于 Primitive Cell 的 POSCAR 文件
```
vaspkit --> 3 --> 303
```
1. 修改INCAR文件，提交vasp计算能带任务

1. vaspkit导出BAND.dat、KLABELS和BAND_GAP等文件
1. origin绘制能带

- **注意事项**

1. 能带计算的KPOINTS与普通计算的KPOINTS不一样，通常需要第一布里渊区内的一条或几条高对称点路径来计算能带性质。传统的做法是通过[SeeK-Path网站](https://www.materialscloud.org/tools/seekpath/)或者Material Studio软件获得晶体倒易空间第一布里渊区内的高对称点，再通过脚本插值生成高对称点路径上的K点，得到满足要求的KPOINTS。


# 静态自恰计算(SCF)

- **为什么使用vasp进行能带计算之前需要先静态自洽计算，获得CHGCAR文件?**

在进行能带计算之前进行静态自洽计算并获得CHGCAR文件的原因主要是为了提供初始的电荷密度分布。

在静态自洽计算中，VASP通过迭代求解Kohn-Sham方程来找到系统的基态电荷密度。这个基态电荷密度将用作后续计算的初始猜测。在能带计算中，电子的运动状态是通过解Kohn-Sham方程得到的，而这个方程的解依赖于初始的电荷密度。

CHGCAR文件包含了系统的电荷密度信息，它记录了每个原子周围的电荷分布。在进行能带计算时，这个文件用于提供初始的电荷密度分布，以便在新的k点网格上重新解Kohn-Sham方程。这有助于加速能带计算的收敛过程，因为它提供了一个更好的初始猜测。

总体而言，通过在静态自洽计算中获得CHGCAR文件，能够为后续的能带计算提供一个更准确和有效的起点。

- **为什么能带计算比自洽计算要求的K点数要高一些？**

在VASP计算中，能带计算比自洽计算要求的K点数要高一些的原因是为了更准确地描述电子能带结构。自洽计算主要用于确定体系的基态电子结构，而能带计算则是在自洽计算的基础上，通过对一系列K点进行计算，得到体系的能带结构。

在自洽计算中，只需要对少量的K点进行计算即可得到准确的电子结构信息。然而，在能带计算中，为了更全面地描述电子能带结构，需要对更多的K点进行计算。通过增加K点数目，可以更好地揭示体系中电子的行为和性质。

- **V2PC静态自洽计算INCAR文件**


```
ALGO = Normal
EDIFF = 1e-05
ENCUT = 520
IBRION = -1
ISIF = 3
ISMEAR = -5
ISPIN = 2
KPAR = 8
LAECHG = True
LASPH = True
LCHARG = True
LORBIT = 11
LREAL = Auto
LVHAR = True
LWAVE = False
MAGMOM = 4*0.003 4*-0.0
NELM = 100
NPAR = 4
NSW = 0
PREC = Accurate
SIGMA = 0.05
SYSTEM = Mp-8044
```

- **V2PC静态自洽计算KPOINTS文件**

```
Automatic kpoint scheme
0
Gamma
9 9 2
```



# vaspkit输出高对称性KPOINTS文件




# 能带计算






# 参考资料




