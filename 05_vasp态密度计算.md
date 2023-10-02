# 计算流程
1. 自洽计算获取CHGCAR文件
1. vaspkit获取KPOINTS文件
1. 能带非自洽计算（非必要，可选）
1. 态密度非自洽计算
1. vaspkit后处理态密度数据
1. origin绘图

# 态密度计算

态密度计算需要如下文件：INCAR、POSCAR、POTCAR、KPOINTS、CHGCAR，上述文件中除INCAR文件外，其余文件与能带计算均相同。

- **INCAR输入文件**

```
ALGO = Normal
EDIFF = 1e-05
ENCUT = 520
IBRION = -1
ISIF = 3
ISMEAR = 0
ISPIN = 2

ICHARG = 11

KPAR = 8
LAECHG = True
LASPH = True

# LCHARG = True
LCHARG = .FALSE.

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

EMIN = -10     #此为DOS图的能量范围，根据能带的能量范围来决定min和max是多少。
EMAX = 10
NEDOS  = 801   #这个应该是DOS的采点个数，弄高一点无所谓。

```

注意：上述态密度计算的INCAR文件相比于能带计算的INCAR文件，主要新增了如下部分

```
EMIN = -10     #此为DOS图的能量范围，根据能带的能量范围来决定min和max是多少。
EMAX = 10
NEDOS  = 801   #这个应该是DOS的采点个数，弄高一点无所谓。
```

- **态密度非自洽计算输出文件**

```
.
├── AECCAR0
├── AECCAR1
├── AECCAR2
├── CHG
├── CHGCAR
├── CONTCAR
├── DOSCAR
├── EIGENVAL
├── INCAR
├── KPOINTS
├── LOCPOT
├── OSZICAR
├── OUTCAR
├── PCDAT
├── POSCAR
├── POTCAR
├── PROCAR
├── REPORT
├── slurm-2678854.out
├── sub.sh
├── vasprun.xml
├── WAVECAR
└── XDATCAR
```


# vaspkit后处理态密度数据





# 参考资料



