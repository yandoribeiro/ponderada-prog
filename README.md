<img width="1847" height="720" alt="image" src="https://github.com/user-attachments/assets/3f2b880e-9998-4fcc-b0d9-ae6ca6ff3062" />

Link tinkercad:
https://www.tinkercad.com/things/fxjNlR2sbtD/editel?returnTo=%2Fdashboard%2Fdesigns%2F3d&sharecode=xcAmPo3xBmqWc6zH8Pzj4XoPH6pxP-XRfyLTl66jKjg

# Código para gerar os Gráficos:

```
import pandas as pd
import matplotlib.pyplot as plt
from io import StringIO

# Dados copiados do Tinkercad
dados = """
803 5.00 0.00
1205 4.95 0.05
1607 4.75 0.25
2010 4.57 0.43
2412 4.38 0.62
2813 4.21 0.79
3216 4.05 0.95
3618 3.89 1.11
4021 3.73 1.27
4423 3.59 1.41
4825 3.45 1.55
5227 3.31 1.69
5629 3.18 1.82
6032 3.05 1.95
6434 2.93 2.07
6836 2.82 2.18
7238 2.71 2.29
"""

# Ler os dados em DataFrame
df = pd.read_csv(StringIO(dados), sep=" ", header=None, names=["Tempo_ms", "Tensao_R", "Tensao_C"])
df["Tempo_s"] = df["Tempo_ms"] / 1000

# Criar figura com 3 subplots
fig, axes = plt.subplots(3, 1, figsize=(10, 12), sharex=True)

# -------------------------------
# 1️⃣ Tensão no Resistor
axes[0].plot(df["Tempo_s"], df["Tensao_R"], marker="o", color="red")
axes[0].set_title("Tensão no Resistor vs Tempo")
axes[0].set_ylabel("V (Resistor)")
axes[0].grid(True)

# -------------------------------
# 2️⃣ Tensão no Capacitor
axes[1].plot(df["Tempo_s"], df["Tensao_C"], marker="o", color="blue")
axes[1].set_title("Tensão no Capacitor vs Tempo")
axes[1].set_ylabel("V (Capacitor)")
axes[1].grid(True)

# -------------------------------
# 3️⃣ Junção das duas curvas
axes[2].plot(df["Tempo_s"], df["Tensao_R"], marker="o", color="red", label="Resistor")
axes[2].plot(df["Tempo_s"], df["Tensao_C"], marker="o", color="blue", label="Capacitor")
axes[2].set_title("Tensão no Resistor e no Capacitor vs Tempo")
axes[2].set_xlabel("Tempo (s)")
axes[2].set_ylabel("V")
axes[2].legend()
axes[2].grid(True)

plt.tight_layout()
plt.show()
```

# Gráficos:

<img width="989" height="1190" alt="image" src="https://github.com/user-attachments/assets/b54cae12-7699-432c-9484-1a7992cc1e00" />

<img width="989" height="1190" alt="image" src="https://github.com/user-attachments/assets/0f3dac27-46ee-4cd4-a1be-c8d8d069b3ae" />

<img width="989" height="1190" alt="image" src="https://github.com/user-attachments/assets/fff384d2-b3f0-4050-945a-a1449436cd48" />
