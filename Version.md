## Getting Version

You can get the version number by doing the following:

### Prior to v1.3

```python

from inspyre_toolbox.version import VERSION

VERSION.full

# [OUT]: '1.2'

```

### In v1.3+

```python

from inspyre_toolbox.version import FULL as V_FULL

V_FULL

# [OUT] '1.2.4a1' 

```

***


## Checking Update Status

You can find out if there's an update available by just asking the program;

```python

from inspyre_toolbox.version import UPDATE_PENDING

UPDATE_PENDING

# [OUT]: True
```