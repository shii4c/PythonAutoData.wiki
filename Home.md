# Python AutoData

This is auto allocate dict and list like Perl.

```
import autodata

d = autodata.autodict()
d["key1"]["key2"] = "val" # become d["key1"] == {"key2": "val"}
d["key2"] += 1            # become d["key2"] == 1
d["key3"][2] = 1          # become d["key3"] == [None, None, 1]
```
