links: [[CERN Tools]], 
tags: #software#computing  #measurement 

docu: https://nxcals-docs.web.cern.ch/current/

Examples on my swan: https://swan002.cern.ch/user/paarruti/notebooks/SWAN_projects/NXCALS/NXCALS-Demo.ipynb

# Data sources

- Timber website: 
	- timber.web.cern.ch
	- pytimber is really slow
	- Find the property in timber -> look at 'source' columns -> use that in pyspark
- ccde: ccde.cern.ch
- ccdb: ccdb.cern.ch
- FESA navigator

# SWAN

The link on how to set up NXCALS queries on SWAN: https://indico.cern.ch/event/834069/contributions/3580815/attachments/1922813/3185005/swan_for_nxcals.pdf

http://nxcals-docs.web.cern.ch/0.5.9/user-guide/swan/notebook-examples/

But basically:
- Activate the spark connection via the icon bar and tick the NXCALS box
- And use this snippet:

~~~python

from cern.nxcals.pyquery.builders import *

start = "2021-10-01 00:00:00.000"
stop = "2021-10-03 00:30:00.000"
param = "F61.BLM008-ST/Samples"

spills = DevicePropertyQuery.builder(spark).system("CMW") \
                     .startTime(start).endTime(stop).entity()\
                     .parameter(param).buildDataset()
~~~

- Useful operations:

~~~python

meas_tmp.filter(meas_tmp.selector==selector).select("cyclestamp", "value").sort("cyclestamp").toPandas()


joined = tgmData.join(data, "cyclestamp") \
.select("USER", "DEST", "cyclestamp","dcBefEje1") \
.sort("cyclestamp")

~~~

- Easy way to create several starts and stop concatenated:

~~~
starts = np.arange(0, 4)*np.timedelta64(1, 'h') + np.datetime64("2022-06-01 09:31:00")
stops = np.arange(1, 4)*np.timedelta64(1, 'h') + np.datetime64("2022-06-01 09:31:00")
~~~