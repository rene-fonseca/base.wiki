**ATTENTION: If you want to use Jupyter locally you should run it inside a Docker. This is not specific to C++ but also applies to Python and similar unrestricted environments.**

You can see some notebook examples at:
https://github.com/rene-fonseca/base/tree/master/notebooks

![](https://mybinder.org/static/logo.svg)

Before you setup Jupyter locally you can try it out online via mybinder.org:

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/rene-fonseca/base/master?urlpath=lab)
[![](https://images.microbadger.com/badges/version/renefonseca/jupyter-cling.svg)](https://microbadger.com/images/renefonseca/jupyter-cling)

1. To run locally you should install Docker Desktop.

2. Next you can get the Jupyter image with xeus/cling and BASE framework:
```shell
docker pull renefonseca/jupyter-cling:latest
```

3. And finally simply run Jupyter with a command like this:
```shell
docker run -it -e JUPYTER_ENABLE_LAB=1 --rm -p 8888:8888 renefonseca/jupyter-cling:latest
```

Follow the presented instructions to open Jupyter in your browser.

Note that you can use this image for testing Std C++ also. You do not need to use the BASE framework.

![](https://user-images.githubusercontent.com/58829966/74880735-20cb7700-536c-11ea-9779-f3b50ec43608.png)

### Performance

Using C++ allows you to share data directly between threads within the same process. Python uses a global shared lock which can prevent efficient multi-threading. To workaround this limitation you will commonly use multiple processes to ensure independent computations. However, this approach makes it more complicated to transfer data around or to work concurrently on the same mutable data.
