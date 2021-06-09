import numpy as np
import matplotlib.pyplot as plt
#sin(),cos()图
x = np.linspace(0,100,100)
plt.subplot(2, 1, 1)
plt.plot(x, np.sin(x))
plt.subplot(2, 1,2)
plt.plot(x, np.cos(x))
plt.show()