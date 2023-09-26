# 输入文件

```
INCAR      in    **
STOPCAR    in
stout      out
POTCAR     in     **
KPOINTS    in     **
IBZKPT     out
POSCAR     in     **
CONTCAR    out
CHGCAR     in/out
CHG        out
WAVECAR    in/out
TMPCAR     in/out
EIGENVAL   out
DOSCAR     out
PROCAR     out
OSZICAR    out
PCDAT      out
XDATCAR    out
LOCPOT     out
ELFCAR     out
PROOUT     out
```

在VASP（Vienna Ab initio Simulation Package）中，INCAR、KPOINTS、POSCAR和POTCAR是控制计算和描述体系的关键输入文件。以下是它们的简要介绍：

* INCAR（Input Cards）：
    * INCAR文件包含了VASP计算的控制参数和选项。
    * 它决定了计算的性质，如能量优化、分子动力学、电子结构等。
    * 您可以在INCAR中设置能带结构、优化算法、自洽迭代次数、截止能量、自旋极化等参数。
    * 这是VASP中最重要的输入文件之一，决定了计算的性质和精度。

* KPOINTS：
    * KPOINTS文件定义了在布里渊区域（k空间）中选择的离散k点网格。
    * 这些k点网格用于计算电子波函数和电子结构。
    * KPOINTS文件中的k点密度和分布方式对计算的精度和效率有很大影响。
    * 可以使用自动或手动方式生成k点网格，具体取决于研究问题和所需精度。

* POSCAR（Position Cards）：
    * POSCAR文件包含了晶体结构的原子坐标和晶格参数。
    * 它定义了模拟的体系的几何结构，包括原子种类、坐标和晶格矢量。
    * 您可以在POSCAR中指定不同元素的数量、晶格常数、原子坐标等信息。
    * 这个文件是VASP中用于构建模拟体系的基础。

* POTCAR（Potential Cards）：
    * POTCAR文件包含了原子种类的赝势（pseudopotential）信息。
    * 赝势是一种有效的方法，用于减少计算中需要考虑的电子数量，从而提高计算效率。
    * 每个元素都需要对应的赝势文件，VASP使用POTCAR来确定使用哪些赝势。
    * POTCAR文件中的信息确定了如何处理原子核和核外电子相互作用。

这些文件一起定义了VASP计算的参数、计算体系的结构以及如何处理电子结构。正确配置和理解这些文件对于成功运行VASP模拟和获得准确的结果至关重要。通常，用户需要根据研究问题和体系的特性来调整这些文件中的参数和设置。

# INCAR




# KPOINTS

```
K-POINTS      #  第一行随便写都行，但不能没有
 0            #  数字零，不是字母O，格子自动生成
Gamma         #  gamma centered 
1 1 1         #  1*1*1 
0 0 0         #  S1 S2 S3， 一般保持 0 0 0 不变。
```

* 该 KPOINTS 文件里面 共有 5 行 , 后面为 注释
* 第 一行可以随便写内容 但不能没有 ;
* 第二 行是数字 0, 不是字母 O, 0 在这里表示的是自动生成 K 点。
* 第三 行 ,VASP 只认 第一个 字母 g 大小写均可。也可以写成 gamma
* 第四行，为生成对应数目的 K 点，一会详细讲。本例为 1 × 1 × 1 ，只有一个 k 点 。
* 第 五行是， k 点的 shift 值，一般不需要调， 0 0 0 即可
* 对于 原子或者分子的计算 ,K 点取一个 gamma 点（ 1 1 1 ）就够了，多的 K 点是能提高周期性镜像分子间的相互作用精度，这部分能量是我们不想要的。
* Gamma 点 在 VASP 计算中非常重要 建议是 永远用 gamma centered, 也就是第三行保持 G 不变。另外一种是原始的 Monkhorst Pack 网格。
* 在文章计算说明部分应该给出所使用的 k 点数量，因为如果不这样做，就很难对这些结果再现。
* 增大超晶胞的体积减少了达到收敛时所需要的 k 点数量，因为实空间体积的增加对应于倒易空间体积的减少。
* 如果计算中涉及不同体积的超晶胞，并需要对其结果进行比较，则在倒易空间中选定 k 点时，需要使不同超晶胞倒易空间中的 k 点密度大体相同，这是使这些计算在 k 空间中具有类似的收敛精度的有效方法。说白了， a × ka = b × kb = c × kc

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


* 第一行：同样随便写，但不能不写；
* 第二行：Scale factor，称为缩放系数，一般 1.0 即可。一般在做晶胞体积和能量关系曲线中用到，在其他计算中很少用。比如：这一行写成 1.1 ，代表下面的晶胞的 a,b,c 矢量，和所有的原子坐标都要乘以 1.1。
* 第三到五行是格子在三个方向上的晶格矢量信息 ; 比如： 8.0 0.0 0.0 ，代表晶胞的 a 边是垂直于 y 和 z 坐标轴的，在 x 方向上长 8 个埃。
* 第六行 元素符号 如有多个原子则依次用空格隔开。比如 O Al C H
* 第七行 对应第六行元素原子的数目，注意是一一对应的
* 第八行的 Cartesian, 同 KPOINTS 的第三行 只认第一个字母 , C 或者 c 代表笛卡尔坐标 , D 或者 d 代表分数坐标系 Direct, 值得注意的是 ,VASP 输出文件 CONTCAR 里面采用的是分数坐标系。两个坐标系的区别从第 8 行开始 前面的七行都保持完全一致。 也就是说 如果想实现两个坐标系之间转换 我们只需改变第 7 行后面的部分即可 这个也可以用 VESTA 完成。
* 第 9 行是氧原子的坐标信息。



用vesta 可以非常方便的生成 POSCAR比如我们把上节课下载好的Al2O3.cif 文件拖到 vesta 里。
File Export Data 里，保存类型选择 VASP 即可。会生成一个 vasp 后缀的文件，我们只需要把文件名重命名为 POSCAR 即可


# POTCAR

POTCAR 怎么生成：

下面是普适的方法，在 linux 服务器里操作。其他的用脚本自动生成的放法很多，可以自己研究。

第一步，把官网下载的赝势文件解压到到 ~/bin 目录，方法：

```
1) potpaw_PBE.54.tar.gz 上传到服务器的 ~/bin 目录。
2) cd ~/bin
3) mkdir pbe54
4) cp potpaw_PBE.54.tar.gz ./pbe54
5) cd ./pbe54
6) tar -zxvf potpaw_PBE.54.tar.gz
```

第二步，生成赝势文件，统一格式，比如我的POSCAR 里有 Al O 两种元素：

```bash
cat ~/bin/pbe54/Al/POTCAR ~/bin/pbe54/O/POTCAR > POTCAR
```
POTCAR 中的元素顺序一定要和 POSCAR 保持一致 否则计算会出错。


**参考资料**

https://lvaspthw.readthedocs.io/en/latest/LVASPTHW/Ex_07/
