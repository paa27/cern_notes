tags: #python 

# Commands

Autoreload modules when executing cell

```python
%load_ext autoreload
%autoreload 2
```

Connect to jupyter remotely:

~~~BASH
jupyter notebook --no-mathjax --no-browser --ip 0.0.0.0 --port 8899 --notebook-dir=.
~~~

To save a figure in the same shape as that displayed in the jupyter notebook use:

~~~python
plt.savefig("output.png", bbox_inches="tight")
~~~

reload module manually:
```python
import importlib
importlib.reload(_module_)
```

