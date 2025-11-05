links:
tags: #python 

# Yann's start-up script

`/eos/project-a/abt-group/Software/Swan/startup_PRO`

# Datetime

Convert from timestamp in ns to datetime:

~~~python
from datetime import datetime
datetimes = [datetime.fromtimestamp(t*1e-9) for t in cyclestamps]
~~~

Convert from datetime to timestamp in ns:

~~~python
[t.timestamp()*1e9 for t in datetimes]
~~~




# Tools

For inspecting the source code of a given class/function:

~~~python
import inspect

print(inspect.getsource(foo))
~~~
