> :notebook_with_decorative_cover: **Note**<br><br> Looking for [exceptions related to the version module](https://github.com/tayjaybabee/Inspyre-Toolbox/wiki/Exceptions#version)?

## Getting Version

You can get the version number by doing the following:

### Version < v1.3

```python

from inspyre_toolbox.version import VERSION

VERSION.full

# [OUT]: '1.2'

```

### Version > v1.3

```python

from inspyre_toolbox.version import FULL as V_FULL

V_FULL

# [OUT] '1.3a1' 

```

***


## Checking Update Status

You can find out if there's an update available by just asking the program;

```python

from inspyre_toolbox.version import UPDATE_PENDING

UPDATE_PENDING

# [OUT]: True
```