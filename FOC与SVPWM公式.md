## SVPWM基础学习笔记：

$$
将U_{ref}在6个扇区进行\alpha和\beta轴分解得到以下规律：
$$

$$
第I扇区：U_\alpha > 0,U_\beta > 0 且 \frac{U_\beta}{U_\alpha} < \sqrt{3}
$$

$$
第II扇区：U_\beta > 0 且 \frac{U_\beta}{|{U_\alpha}|} > \sqrt{3}
$$

$$
第III扇区:U_\alpha < 0,U_\beta > 0 且 -\frac{U_\beta}{U_\alpha} < \sqrt{3}
$$

$$
第IV扇区：U_\alpha < 0,U_\beta < 0且\frac{U_\beta}{U_\alpha} < \sqrt{3}
$$

$$
第V扇区：U_\beta < 0 且 -\frac{U_\beta}{|{U_\alpha}|} > \sqrt{3}
$$

$$
第VI扇区：U_\alpha > 0,U_\beta < 0 且 -\frac{U_\beta}{U_\alpha} < \sqrt{3}
$$

$$
\begin{aligned}
&通过分析得到：6个扇区的区分主要参数是 U_\beta ,\sqrt{3}U_\alpha - U_\beta,-(\sqrt{3}U_\alpha + U_\beta) \\
&注意：是这三轴，U_\alpha 而不能区分II与V区间
\end{aligned}
$$

为了方便计算，进一步将参数2和3进行因数变换，参数定义为：

$$
\begin{cases}
U_1 = U_\beta \\
U_2 = \frac{\sqrt{3}U_\alpha - U_\beta}{2} \\
U_3 = -\frac{\sqrt{3}U_\alpha + U_\beta}{2}
\end{cases}
$$

进一步规定：（进行离散）

$$
\begin{aligned}
&当U_1 > 0是 A = 1，否则 A = 0；当U_2 > 0时 B = 1,否则B = 0;当U_3 > 0时 C = 1，否则C = 0;\\
&设定加权公式：\\
&N = A + 2B + 4C (还是为了区分6个扇区)
\end{aligned}
$$
得到表格：

| 扇区 | N值  |  A,B,C的值  |    $U_x$(x=1,2,3)大小     |
| :--: | :--: | :---------: | :-----------------------: |
|  I   |  3   | A=1,B=1,C=0 | $U_1$>0, $U_2$>0, $U_3$<0 |
|  II  |  1   | A=1,B=0,C=0 | $U_1$>0, $U_2$<0, $U_3$<0 |
| III  |  5   | A=1,B=0,C=1 | $U_1$>0, $U_2$<0, $U_3$>0 |
|  IV  |  4   |             | $U_1$<0, $U_2$<0, $U_3$>0 |
|  V   |  6   |             |                           |
|  VI  |  2   |             |                           |





