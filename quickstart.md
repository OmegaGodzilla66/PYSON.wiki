# Quickstart guide #

To get started using PYSON, first install the pyson-data package using the pip package manager

> ⚠️ **Warning:** Do not confuse the `pyson-data` package with the `pyson` package. They are entirely different packages! ⚠️
```
pip install pyson-data
```
From then, to use pyson in your projects, simply import it at the start of your project. It is conventional to import the pyson-data package as pyson because people are lazy and want to type less.

 > ⚠️ **IMPORTANT:** When imported, the ` - ` character is replaced with a ` _ ` character ⚠️

```python
import pyson_data as pyson
```
Once you have imported the pyson-data package, you can verify the installation by setting up your first pyson file!
```python
pyson.write("test.pyson", "Hello", "String", "World")
```

From then, you are ready to start reading and writing pyson in your .pyson files!