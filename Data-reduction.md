# Data Reduction

# Data Reduction with Photodiode
Performing the data reduction using Photodiode measurements must be done by setting the following

```python
data_hdul['PSA_POWER_METER'] = photodiode_array
```

Where `photodiode_array` is an array or list of photodiode power measurements that has the same length as the `data_hdul['PSA_IMAGES']`. 