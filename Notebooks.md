# An Overview of possible underlying Notebook systems


## Jupyter
[Jupyter][jupyter] is a Python based notebook, which allows the usage of multiple language settings, in this case Scala + Spark.

### Installation
Jupyter is installed via `pip`. To install, run the following [commands][jupyter-install]:

    # May be required for underlying C code
    sudo apt-get install build-essential python3-dev   
    pip3 install jupyter

This leaves you with a Python version, to get Scala you need to integrate [jupyter-scala][jupyter-scala].

    curl -L -o jupyter-scala https://git.io/vzhRi && chmod +x jupyter-scala && ./jupyter-scala && rm -f jupyter-scala

Call to start server on localhost:8888:

    jupyter notebook 

From there you can select `Scala2.11` from `New` to create a new Scala notebook.

 
## Spark-Notebook
[Spark Notebook][spark-notebook] is a notebook developed for Spark. It's main usage is with Scala, other languages (Python, R, ...) are following.
The easiest way to install this notebook is to got to the [website][spark-notebook-download], configure the required version and download it. Then run the following commands:
 
    tar -xzf spark-notebook-<CONFIG>.tar.gz spark-notebook
    cd spark-notebook  # Required for relative conf paths in application
    bin/spark-notebook  # This starts the notebook on localhost:9000
    
**Opinion**: This seems to be the easiest to install by far. It comes with out of the box Spark/Hadoop/Hive/Parquet/... support. It is well maintained and still in active development.

## Zeppelin
view running instance




[jupyter]: http://jupyter.org/
[jupyter-install]: http://jupyter.readthedocs.org/en/latest/install.html#existing-python-new-jupyter
[spark-notebook]: https://github.com/andypetrella/spark-notebook
[spark-notebook-download]: http://spark-notebook.io/
[jupyter-scala]: https://github.com/alexarchambault/jupyter-scala