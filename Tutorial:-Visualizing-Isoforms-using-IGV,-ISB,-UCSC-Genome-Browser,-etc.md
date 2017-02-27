Last Updated: 2017/02/17

## Using ISB (Iso-Seq Browser)

* [GitHub repo](https://github.com/goeckslab/isoseq-browser)
* [preprint paper](http://biorxiv.org/content/early/2017/01/25/102905)

ISB builds upon Tom Skelly's [MatchAnnot](https://github.com/tomskelly/matchAnnot) tool that compares aligned PacBio isoforms against an annotation (ex: Gencode) and [Iso-View](https://github.com/Magdoll/IsoView), an R-based isoform viewer. It uses [Anaconda](https://www.continuum.io/downloads) for easy installation.

### Installing ISB

The directions provided on the GitHub README is very straightforward. You just need to install [Anaconda]((https://www.continuum.io/downloads)) first. 

**Note 1:** ISB uses Python2. By default Anaconda may be running on Python3. You can verify this by invoking the Python interpreter and looking at the version.

```
Python 2.7.12 |Continuum Analytics, Inc.| (default, Jul  2 2016, 17:42:40) 
[GCC 4.4.7 20120313 (Red Hat 4.4.7-1)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
Anaconda is brought to you by Continuum Analytics.
Please check out: http://continuum.io/thanks and https://anaconda.org
```

If you have Python 3.x, you can downgrade to Python 2.7.x following [this tutorial](http://chris35wills.github.io/conda_python_version/). I tested using Python 2.7.13.

**Note 2:** On MacOS, the `make run` command will fail if you don't have `wget` already installed. You can use [Homebrew](https://brew.sh/) to get `wget`. This should not be problem on Unix/Linux which usually has `wget`.


### Running ISB

