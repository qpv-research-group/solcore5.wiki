Solcore has the standard ASTM solar spectra built in.  We can easily plot these with a short snippet of code:

`import numpy as np
import matplotlib.pyplot as plt
from solcore.light_source import LightSource

# Setup the AM1.5G solar spectrum
wl = np.linspace(300, 4000, 4000) * 1e-9    #wl contains the x-ordinate in wavelength
am15g = LightSource(source_type='standard', x=wl, version='AM1.5g')

plt.figure(1)
plt.plot(*am15g.spectrum(), label='AM1.5G')
#Question:   .spectrum() returns a tuple, what does the * do?
plt.xlim(300, 3000)
plt.xlabel('Wavelength (nm)')
plt.ylabel('Power density (Wm$^{-2}$nm$^{-1}$)')
#plt.tight_layout()
plt.legend()
plt.show()`  

The resulting chart is below: 

![image](https://user-images.githubusercontent.com/128552/159405116-51b7b4c7-816f-4d2b-87d4-9a7943115d37.png)
