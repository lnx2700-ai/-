# 含误差 PSF 逆滤波的频域分析

## 问题建模

真实退化核 $h$ 与其估计 $\hat{h}$ 的频域关系为：

$$
\hat{H}(\omega) = H(\omega) \cdot E(\omega)
$$

其中 $E(\omega)$ 为估计误差项。

---

## 逆滤波传递函数

定义逆滤波的传递函数为：

$$
G(\omega) = \frac{\hat{H}(\omega)}{H(\omega)} = E(\omega)
$$

当误差满足  
$|E(\omega)| < \delta \ll 1/\epsilon$（其中 $\epsilon$ 为噪声水平）时，  
逆滤波在有效频带内保持数值稳定性。

---

## 核心结论

对于**紧支集、频谱平滑衰减**的 PSF（如高斯型），  
适度的 PSF 估计误差所引起的传递函数偏离，  
反而可能补偿原始频谱的高频衰减，从而实现**有效频带拓展**。

---
![geogebra-export](https://github.com/user-attachments/assets/06464ebf-e2dd-4b1d-8233-7a28acac6111)
## 普适条件

设真实 PSF 频谱满足：

$$
H(\omega) \sim \exp(-c|\omega|^\alpha)
$$

估计误差满足：

$$
E(\omega) \sim \exp(-\Delta c|\omega|^\alpha)
$$

则逆滤波传递函数为：

$$
G(\omega) \sim \exp(-\Delta c|\omega|^\alpha)
$$

当 $\Delta c < 0$（即对 PSF 带宽的**高估**）时，高频响应将获得指数级增强。


---

## 局限性

上述结论仅适用于：

- 解析形式已知  
- 频谱光滑  
- 单调衰减  

的 PSF 核。

对于**非光滑或振荡型 PSF**（如运动模糊、散焦环状 PSF），  
估计误差将引发显著的频域放大与不稳定性，  
需进行单独的误差敏感性分析。
