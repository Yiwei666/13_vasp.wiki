# 计算流程

1. 能带计算
2. 态密度计算

# 态密度计算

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







# 参考资料



