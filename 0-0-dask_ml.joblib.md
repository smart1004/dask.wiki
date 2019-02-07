http://ml.dask.org/

https://github.com/dask/dask-examples/tree/master/machine-learning   

import dask_ml.joblib
from sklearn.externals import joblib
client = Client()
with joblib.parallel_backend('dask'):
    # your scikit-learn code  

ㅇDask joblib backend 는 좋은 상태야. scaling out 하는데, CPU-bound workloads를    
ㅇscale out하기 위해, RAM-bound workloads를 /  사용해라 Dask's inbuilt models and methods를   

NOTE:   
  Note that the Dask joblib backend is useful for scaling out CPU-bound workloads; workloads with datasets that fit in RAM, but have many individual operations that can be done in parallel.    

To scale out to RAM-bound workloads (larger-than-memory datasets) you should use Dask's inbuilt models and methods.

