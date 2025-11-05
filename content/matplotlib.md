tags: #python 

# Plot ratios




# Legend

Legend outside plot:

~~~python
plt.legend(bbox_to_anchor=(1,1), loc="upper left")
~~~

# Gif plot

~~~python

import imageio

with imageio.get_writer(f"mygif.gif", mode='I', fps=1) as writer:
    for frame in frames:
        f, ax = plt.subplots()
        ax.plot()       
        plt.savefig(f"tmp.png")
        plt.close(f)
        image = imageio.imread(f"tmp.png")
        writer.append_data(image)
        #Removes the image at the end
        os.remove(f"tmp.png")

~~~

# Heatmap plot

~~~python
f_tomos.subplots_adjust(top=0.55)
cbar_ax = f_tomos.add_axes([0.2, 0, 0.6, 0.01])
f_tomos.colorbar(contour_map, cax=cbar_ax, label='Counts [arb.]', orientation='horizontal')
~~~

# Kernel plot

~~~python

def plot_kernels(self, x_grid, y_grid, x=None, y=None, ax=None):  
  
 f = None  
 if ax is None:  
 f, ax = plt.subplots()  
  
    kde_pct = 0 # Percentage of canvas taken by kernel  
  
 if x is not None and y is not None:  
 # Create density estimations  
  
 kdex = gaussian_kde(x)  
        xs_kde = np.linspace(x_grid.min(), x_grid.max(), 1000)  
        kdex_eval = kdex(xs_kde)  
  
        kdey = gaussian_kde(y)  
        ys_kde = np.linspace(y_grid.min(), y_grid.max(), 1000)  
        kdey_eval = kdey(ys_kde)  
  
        # Plot kernels  
  
 kdex_ax = ax.twinx()  
  
        kdex_ax.spines['right'].set_visible(False)  
        kdex_ax.spines['top'].set_visible(False)  
        kdex_ax.set_yticks([])  
  
        kdey_ax = ax.twiny()  
        kdey_ax.spines['bottom'].set_visible(False)  
        kdey_ax.spines['left'].set_visible(False)  
        kdey_ax.set_xticks([])  
  
        kdex_ax.plot(xs_kde, kdex_eval, color='gray')  
        kdey_ax.plot(kdey_eval, ys_kde, color='gray')  
  
        kde_pct = 0.05  
 kdex_ax.set_ylim(0, kdex_eval.max() / kde_pct)  
        kdey_ax.set_xlim(0, kdey_eval.max() / kde_pct)  
  
        ax.scatter(x, y, color='gray', s=1, label='Particles')  
  
    # Style  
  
 ax.set_xlim(x_grid.mean() - (1 + 4 * kde_pct) * (x_grid.max() - x_grid.min()) / 2,  
                x_grid.mean() + (1 + 4 * kde_pct) * (x_grid.max() - x_grid.min()) / 2)  
    ax.set_ylim(y_grid.mean() - (1 + 4 * kde_pct) * (y_grid.max() - y_grid.min()) / 2,  
                y_grid.mean() + (1 + 4 * kde_pct) * (y_grid.max() - y_grid.min()) / 2)  
  
    return {'fig': f, 'ax': ax}

~~~

# Colors

![[Pasted image 20220106121551.png]]

# Styles

link: https://matplotlib.org/stable/tutorials/introductory/customizing.html

# Load several images

~~~python

import os
import matplotlib.pyplot as plt
import matplotlib.image as img

import pandas as pd

from IPython.display import Image
from IPython.display import display

image_names = ['dpp_dists.png', 'spill_in_time.png', 'spill_in_freq.png', 'pspace_map.png', 'dpp_means.png', 'dpp_stds.png']


for idx in df.index:
    f, axs = plt.subplots(1, len(image_names), figsize=(10*len(image_names), 5))
    for n, image_name in enumerate(image_names):
        image_path = DATADIR + f'/{idx}/{image_name}'
        if os.path.isfile(image_path):
            image = img.imread(image_path)
            axs[n].imshow(image)
~~~