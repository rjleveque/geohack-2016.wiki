Some of the examples require code from [GeoClaw](http://www.geoclaw.org), which is distributed as part of [Clawpack](http://www.clawpack.org).  

To get a version that works with these examples, the easiest way is the following command (which will leave a directory `clawpack` in `$HOME/src`, or elsewhere if you change the `src` target in this command):

```
pip install --src=$HOME/src -e git+git@github.com:clawpack/clawpack.git@geohack-2016#egg=clawpack
```

This clones the repository https://github.com/clawpack/clawpack and checks out the branch `geohack-2016` which might be updated as needed in the future.

