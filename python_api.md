# Python API

Shuriken offers different functionalities from its library API in a Python API. For using the Python API we need to install Shuriken library in our system, once we have installed shuriken, we will be able to use the Python API.

This API is still experimental, this is a work in progress.

## Installation of Shuriken

From the root repository of shuriken we will run the next commands:

```bash
# be sure we are in root
$ cd <path-to-folder>/Shuriken-Analyzer
# configure the project in Release mode
$ cmake -S . -B build/ -DCMAKE_BUILD_TYPE=Release
...
# build the project
$ cmake --build build/ -j
[  2%] Building CXX object _deps/extern_spdlog-build/CMakeFiles/spdlog.dir/src/spdlog.cpp.o
...
[ 93%] Built target shuriken-obj
[ 93%] Built target dex-obj
[ 95%] Linking CXX shared library libshuriken.so
[ 95%] Built target shuriken
[ 97%] Building CXX object shuriken-dump/CMakeFiles/shuriken-dump.dir/shuriken-dump.cpp.o
[100%] Linking CXX executable shuriken-dump
[100%] Built target shuriken-dump
# install it on the system (it needs root)
$ sudo cmake --install build/
```

By default on Linux, shuriken library will be installed in `/usr/local/lib/libshuriken.so`, now we have it in a path where Python can find it.

## Installing Python library

In the path `Shuriken-Analyzer/shuriken/bindings/Python/` we have a `setup.py` that will allow you to install shuriken library in your system (currently only with support for Linux systems). The installer will compile and install `libshuriken.so` in your system, and then it will install the python package. For running the installer we will just move to the folder where the installer is and run `pip` tool:

```console
$ cd Shuriken-Analyzer/shuriken/bindings/Python/
$ pip install .
```

Or if you want to see the installation process:

```console
$ pip install . --verbose
```

The installer will ask for our password to install `libshuriken` into the system, since we use a cmake installer.


## Using Python library

If you have installed the library, you should be able to use the library from anywhere in your system, if not, you can move into the Python binding folder:

```bash
$ cd Shuriken-Analyzer/shuriken/bindings/Python
```

Now we can start a python shell, and start working with shuriken library for Python. The first thing we will do is to load the library, and the library will look for `libshuriken.so` in different folders, we will get a message if Python find it:

```python
>>> from shuriken import *
Library loaded from: /usr/local/lib
```

Now we can check the documentation of any of the classes from the python API:

```python
>>> help(hdvmclass_t)
class hdvmclass_t(_ctypes.Structure)
 |  Structure representing the classes in the DEX file
 |  
 |  Fields:
 |  - class_name (type: c_char_p): Name of the class the class belongs to
 |  - super_class (type: c_char_p): Super class of the class
 |  - source_file (type: c_char_p): Source file of the class
 |  - access_flags (type: accessflags_e): access flags from the class
 |  - direct_methods_size (type: c_uint16): number of direct methods
 |  - direct_methods (type: POINTER(hdvmmethod_t): array of direct methods
 |  - virtual_methods_size (type: c_uint16): number of virtual methods
 |  - virtual_methods (type: POINTER(hdvmmethod_t): array of virtual methods
 |  - instance_fields_size (type: c_uint16): number of instance fields
 |  - instance_fields (type: POINTER(hdvmfield_t): instance fields
 |  - static_fields_size (type: c_uint16): number of static fields
 |  - static_fields (type: POINTER(hdvmfield_t): static fields
```

We will use the `Dex` object to read a `dex` file from the system, and we will check how to use its methods to retrieve information from the `dex` file:

```python
>>> help(Dex)
class Dex(builtins.object)
 |  Dex(dex_path: str = None)
 |  
 |  Object that will load a dex from a provided path.
 |  All the returned structures belong to `dex.py`
 |  
 |  Methods defined here:
 |  
 |  __del__(self)
 |  
 |  __init__(self, dex_path: str = None)
 |      Initialize self.  See help(type(self)) for accurate signature.
 |  
 |  analyze_classes(self)
 |      Analyze the classes, add fields and methods into the classes, optionally
 |      create the xrefs.
 |  
 ...
```

Let's load a Dex file, and see the output:

```python
>>> dex = Dex("<path-to>/Shuriken-Analyzer/shuriken/tests/compiled/DexParserTest.dex")
[2024-08-11 18:26:54.535] [stderr] [info] Start parsing dex file
[2024-08-11 18:26:54.537] [stderr] [info] Start parsing header
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing header
[2024-08-11 18:26:54.537] [stderr] [info] Started parsing map_list at offset 1452
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing map_list
[2024-08-11 18:26:54.537] [stderr] [info] Start parsing strings
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing strings
[2024-08-11 18:26:54.537] [stderr] [info] Start parsing types
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing types
[2024-08-11 18:26:54.537] [stderr] [info] Started parsing of protos
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing of protos
[2024-08-11 18:26:54.537] [stderr] [info] Started parsing of fields at offset 364
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing of fields
[2024-08-11 18:26:54.537] [stderr] [info] Started parsing methods at offset 388
[2024-08-11 18:26:54.537] [stderr] [info] Finshed parsing methods
[2024-08-11 18:26:54.537] [stderr] [info] Started parsing classes
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing classes
[2024-08-11 18:26:54.537] [stderr] [info] Finished parsing dex file
```

Now we have a `dex` file loaded into `dex` object. Now we can go over all the `hdvmclass_t` that also contains the `hdvmmethod_t`s and the `hdvmfield_t`. Let's print some information from each one:

```python
>>> dex.get_number_of_classes()
1
>>> clazz = dex.get_class_by_id(0)
>>> clazz.class_name
b'DexParserTest'
>>> str(clazz.access_flags)
'ACC_PUBLIC'
>>> clazz.direct_methods_size
4
>>> method = clazz.direct_methods[1]
>>> method.
method.access_flags    method.code            method.dalvik_name     method.method_name     
method.class_name      method.code_size       method.demangled_name  method.prototype       
>>> str(method.access_flags)
'ACC_PRIVATE'
>>> method.dalvik_name
b'LDexParserTest;->calculateSum(II)I'
>>> method.demangled_name
b'int DexParserTest->calculateSum(int,int)'
>>> clazz.instance_fields_size
2
>>> field = clazz.instance_fields[0]
>>> str(field.type)
'FUNDAMENTAL'
>>> field.type_value
b'I'
>>> field.type.value == htype_e.FUNDAMENTAL
True
```

### Analysis Classes

Previous classes only provide basic information, analysis classes use disassembly data and previous classes to obtain more information. For example, methods provide access to basic blocks which contains instructions, together with this, we also have exception handler information. For classes, methods and fields we also have information from cross-references.

First of all, we have to ask the `dex` object to disassemble our methods:

```python
>>> dex.disassemble_dex()
[2024-08-11 18:43:30.541] [stderr] [info] Starting disassembly of the DEX file
[2024-08-11 18:43:30.541] [stderr] [info] Finished method disassembly
```

Once the methods have been disassembled, we will analyze the classes in order to create the analysis objects, we will call `create_dex_analysis` as parameter we will provide the value `1` to ask Shuriken to calculate the cross-references. After that we call `analyze_classes` to analyze the classes:

```python
>>> dex.create_dex_analysis(1)
[2024-08-11 18:46:27.461] [stderr] [info] Analysis: correctly added parser to analysis object
>>> dex.analyze_classes()
[2024-08-11 18:46:45.308] [stderr] [info] Cross-references correctly created
```

Now we can use previous objects, in order to retrieve the analysis objects in the next way:

```python
for j in range(int(dex.get_number_of_classes())):
    # retrieve the hdvmclass_t
    class_: hdvmclass_t = dex.get_class_by_id(j)
    # retrieve the class name
    class_name = class_.class_name.decode()
    # retrieve the analysis class
    class_analysis: hdvmclassanalysis_t = dex.get_analyzed_class(class_name)
    # go over the method analysis
    for i in range(int(class_analysis.n_of_methods)):
        # retrieve a method analysis
        method_analysis: hdvmmethodanalysis_t = class_analysis.methods[i].contents
        print(f"Method name: {method_analysis.full_name.decode()}")
    for i in range(int(class_analyhsis.n_of_fields)):
        field_analysis: hdvmfieldanalysis_t = class_analysis.fields[i].contents
        print(f"Field name: {field_analysis.name.decode()}")
```