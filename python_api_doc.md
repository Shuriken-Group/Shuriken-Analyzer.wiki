<a id="shuriken"></a>

# shuriken

<a id="shuriken.Dex"></a>

## Dex Objects

```python
class Dex(object)
```

Object that will load a dex from a provided path.
All the returned structures belong to `dex.py`

<a id="shuriken.Dex.get_number_of_strings"></a>

#### get\_number\_of\_strings

```python
def get_number_of_strings() -> ctypes.c_size_t
```

**Returns**:

Number of strings available in the DEX file

<a id="shuriken.Dex.get_string_by_id"></a>

#### get\_string\_by\_id

```python
def get_string_by_id(id: ctypes.c_size_t) -> ctypes.c_char_p
```

**Arguments**:

- `id`: id of the string to retrieve

**Returns**:

string from the provided id

<a id="shuriken.Dex.get_number_of_classes"></a>

#### get\_number\_of\_classes

```python
def get_number_of_classes() -> ctypes.c_uint16
```

**Returns**:

Number of classes available in the DEX file

<a id="shuriken.Dex.get_class_by_id"></a>

#### get\_class\_by\_id

```python
def get_class_by_id(id: ctypes.c_uint16) -> hdvmclass_t | None
```

**Arguments**:

- `id`: id of the class to retrieve

**Returns**:

:class:`hdvmclass_t` structure

<a id="shuriken.Dex.get_class_by_name"></a>

#### get\_class\_by\_name

```python
def get_class_by_name(name: str) -> hdvmclass_t | None
```

**Arguments**:

- `name`: name of the class to retrieve

**Returns**:

:class:`hdvmclass_t` structure

<a id="shuriken.Dex.get_method_by_name"></a>

#### get\_method\_by\_name

```python
def get_method_by_name(method_name: str) -> hdvmmethod_t | None
```

**Arguments**:

- `method_name`: dalvik name from the method to retrieve
(e.g. LclassName;->methodName(parameters)RetType)

**Returns**:

:class:`hdvmmethod_t` structure

<a id="shuriken.Dex.disassemble_dex"></a>

#### disassemble\_dex

```python
def disassemble_dex()
```

Apply the disassembly to the DEX file methods

<a id="shuriken.Dex.get_disassembled_method"></a>

#### get\_disassembled\_method

```python
def get_disassembled_method(
        method_name: str) -> dvmdisassembled_method_t | None
```

**Arguments**:

- `method_name`: Method name to retrieve its disassembled object

**Returns**:

disassembled method with disassembly information

<a id="shuriken.Dex.create_dex_analysis"></a>

#### create\_dex\_analysis

```python
def create_dex_analysis(create_xrefs)
```

Create a DEX analysis object inside of context, for obtaining the analysis

user must also call `analyze_classes`.

**Arguments**:

- `create_xrefs`: Boolean flag to create xrefs or not

<a id="shuriken.Dex.analyze_classes"></a>

#### analyze\_classes

```python
def analyze_classes()
```

Analyze the classes, add fields and methods into the classes, optionally
create the xrefs.

<a id="shuriken.Dex.get_analyzed_class"></a>

#### get\_analyzed\_class

```python
def get_analyzed_class(class_name: str) -> hdvmclassanalysis_t | None
```

**Arguments**:

- `class_name`: Name of the class to retrieve its analysis

**Returns**:

:class:`hdvmclassanalysis_t` structure

<a id="shuriken.Dex.get_analyzed_class_by_hdvmclass"></a>

#### get\_analyzed\_class\_by\_hdvmclass

```python
def get_analyzed_class_by_hdvmclass(class_: ctypes.POINTER(
    hdvmclass_t)) -> hdvmclassanalysis_t | None
```

**Arguments**:

- `class_`: :class:`hdvmclass_t` structure to retrieve

**Returns**:

:class:`hdvmclassanalysis_t` structure

<a id="shuriken.Dex.get_analyzed_method"></a>

#### get\_analyzed\_method

```python
def get_analyzed_method(method_name: str) -> hdvmmethodanalysis_t | None
```

**Arguments**:

- `method_name`: Method name to retrieve its analysis

**Returns**:

:class:`hdvmmethodanalysis_t` structure

<a id="shuriken.Dex.get_analyzed_method_by_hdvmmethod"></a>

#### get\_analyzed\_method\_by\_hdvmmethod

```python
def get_analyzed_method_by_hdvmmethod(method: ctypes.POINTER(
    hdvmmethod_t)) -> hdvmmethodanalysis_t | None
```

**Arguments**:

- `method`: :class:`hdvmmethod_t` structure

**Returns**:

:class:`hdvmmethodanalysis_t` structure

<a id="shuriken.Apk"></a>

## Apk Objects

```python
class Apk(object)
```

Object that will load an APK from a provided path.
All the returned structures belong to `dex.py`

<a id="shuriken.Apk.get_number_of_dex_files"></a>

#### get\_number\_of\_dex\_files

```python
def get_number_of_dex_files() -> int
```

**Returns**:

Number of DEX files inside of the APK

<a id="shuriken.Apk.get_dex_file_by_index"></a>

#### get\_dex\_file\_by\_index

```python
def get_dex_file_by_index(idx: int) -> str | None
```

**Arguments**:

- `idx`: Index of the DEX file

**Returns**:

DEX file string

<a id="shuriken.Apk.get_number_of_classes_for_dex_file"></a>

#### get\_number\_of\_classes\_for\_dex\_file

```python
def get_number_of_classes_for_dex_file(dex_file: str) -> int
```

**Returns**:

Number of classes inside the DEX file

<a id="shuriken.Apk.get_hdvmclass_from_dex_by_index"></a>

#### get\_hdvmclass\_from\_dex\_by\_index

```python
def get_hdvmclass_from_dex_by_index(
        dex_file: str, idx: ctypes.c_uint16) -> hdvmclass_t | None
```

**Arguments**:

- `dex_file`: DEX file from the APK
- `idx`: index of the DEX file

**Returns**:

hdvmclass_t

<a id="shuriken.Apk.get_disassembled_method_from_apk"></a>

#### get\_disassembled\_method\_from\_apk

```python
def get_disassembled_method_from_apk(
        method_name: str) -> dvmdisassembled_method_t | None
```

**Arguments**:

- `method_name`: Method name to retrieve its disassembled object

**Returns**:

disassembled method with disassembly information

<a id="shuriken.Apk.get_analyzed_class_from_apk"></a>

#### get\_analyzed\_class\_from\_apk

```python
def get_analyzed_class_from_apk(class_name: str) -> hdvmclassanalysis_t | None
```

**Arguments**:

- `class_name`: Name of the class to retrieve its analysis

**Returns**:

:class:`hdvmclassanalysis_t` structure

<a id="shuriken.Apk.get_analyzed_class_by_hdvmclass_from_apk"></a>

#### get\_analyzed\_class\_by\_hdvmclass\_from\_apk

```python
def get_analyzed_class_by_hdvmclass_from_apk(class_: ctypes.POINTER(
    hdvmclass_t)) -> hdvmclassanalysis_t | None
```

**Arguments**:

- `class_`: :class:`hdvmclass_t` structure to retrieve

**Returns**:

:class:`hdvmclassanalysis_t` structure

<a id="shuriken.Apk.get_analyzed_method_from_apk"></a>

#### get\_analyzed\_method\_from\_apk

```python
def get_analyzed_method_from_apk(
        method_full_name: str) -> hdvmmethodanalysis_t | None
```

**Arguments**:

- `method_full_name`: Method name to retrieve its analysis

**Returns**:

:class:`hdvmmethodanalysis_t` structure

<a id="shuriken.Apk.get_analyzed_method_by_hdvmmethod_from_apk"></a>

#### get\_analyzed\_method\_by\_hdvmmethod\_from\_apk

```python
def get_analyzed_method_by_hdvmmethod_from_apk(method: ctypes.POINTER(
    hdvmmethod_t)) -> hdvmmethodanalysis_t | None
```

**Arguments**:

- `method`: :class:`hdvmmethod_t` structure

**Returns**:

:class:`hdvmmethodanalysis_t` structure

<a id="shuriken.dex"></a>

# shuriken.dex

<a id="shuriken.dex.htype_e"></a>

## htype\_e Objects

```python
class htype_e(ctypes.c_int)
```

DexTypes of the DVM we have by default fundamental,
classes and array DexTypes.

Fields:
- FUNDAMENTAL: fundamental type (int, float...)
- CLASS: user defined class
- ARRAY: an array type
- UNKNOWN: maybe wrong?

<a id="shuriken.dex.hfundamental_e"></a>

## hfundamental\_e Objects

```python
class hfundamental_e(ctypes.c_int)
```

enum with the fundamental DexTypes

<a id="shuriken.dex.accessflags_e"></a>

## accessflags\_e Objects

```python
class accessflags_e(ctypes.c_uint16)
```

access flags from the Dalvik Virtual Machine

Fields:
- ACCESS_FLAGS_NONE: No access flags
- ACC_PUBLIC: public type
- ACC_PRIVATE: private type
- ACC_PROTECTED: protected type
- ACC_STATIC: static (global) type
- ACC_FINAL: final type (constant)
- ACC_SYNCHRONIZED: synchronized
- ACC_VOLATILE: Java volatile
- ACC_BRIDGE:
- ACC_TRANSIENT:
- ACC_VARARGS:
- ACC_NATIVE: native type
- ACC_INTERFACE: interface type
- ACC_ABSTRACT: abstract type
- ACC_STRICT:
- ACC_SYNTHETIC:
- ACC_ANNOTATION:
- ACC_ENUM: enum type
- UNUSED:
- ACC_CONSTRUCTOR: constructor type
- ACC_DECLARED_SYNCHRONIZED:

<a id="shuriken.dex.dexinsttype_e"></a>

## dexinsttype\_e Objects

```python
class dexinsttype_e(ctypes.c_int)
```

Instruction types from the Dalvik Virtual Machine

<a id="shuriken.dex.hdvmfield_t"></a>

## hdvmfield\_t Objects

```python
class hdvmfield_t(ctypes.Structure)
```

Structure which keeps information from a field
this can be accessed from the class data.


Fields:
- class_name (type: c_char_p): Name of the class the field belong to
- name (type: c_char_p): Name of the field
- type (type: htype_e): Type of the field
- fundamenta_value (type: hfundamental_e): In case `type` == FUNDAMENTAL in case of ARRAY if the base type is a fundamental value, it contains that value
- type_value (type: c_char_p): String value of the type
- access_flags (type: accessflags_e): access flags from the field

<a id="shuriken.dex.hdvmmethod_t"></a>

## hdvmmethod\_t Objects

```python
class hdvmmethod_t(ctypes.Structure)
```

Structure which keeps information from a method
this can be accessed from the class data.

Fields:
- class_name (type: c_char_p): Name of the class the method belongs to
- method_name (type: c_char_p): Name of the method
- prototype (type: c_char_p): Prototype of the method
- access_flags (type: accessflags_e): access flags from the method
- code_size (type: c_uint32): number of bytes from the code
- code (type: POINTER(c_uint8)): pointer to a code buffer
- dalvik_name (type: c_char_p): Full Dalvik name
- demangled_name (type: c_char_p): Demangled name

<a id="shuriken.dex.hdvmclass_t"></a>

## hdvmclass\_t Objects

```python
class hdvmclass_t(ctypes.Structure)
```

Structure representing the classes in the DEX file

Fields:
- class_name (type: c_char_p): Name of the class the class belongs to
- super_class (type: c_char_p): Super class of the class
- source_file (type: c_char_p): Source file of the class
- access_flags (type: accessflags_e): access flags from the class
- direct_methods_size (type: c_uint16): number of direct methods
- direct_methods (type: POINTER(hdvmmethod_t): array of direct methods
- virtual_methods_size (type: c_uint16): number of virtual methods
- virtual_methods (type: POINTER(hdvmmethod_t): array of virtual methods
- instance_fields_size (type: c_uint16): number of instance fields
- instance_fields (type: POINTER(hdvmfield_t): instance fields
- static_fields_size (type: c_uint16): number of static fields
- static_fields (type: POINTER(hdvmfield_t): static fields

<a id="shuriken.dex.hdvminstruction_t"></a>

## hdvminstruction\_t Objects

```python
class hdvminstruction_t(ctypes.Structure)
```

Structure for an instruction in the dalvik virtual machine

Fields:
- instruction_type (type: dexinsttype_e): Instruction type enum
- instruction_length (type: c_uint32): length of the instruction
- address (type: c_uint64): idx of the instruction
- op (type: c_uint32): opcode of the instruction
- disassembly (type: c_char_p): disassembly of the instruction

<a id="shuriken.dex.dvmhandler_data_t"></a>

## dvmhandler\_data\_t Objects

```python
class dvmhandler_data_t(ctypes.Structure)
```

Structure that keeps information about a handler

Fields:
- handler_type (type: c_char_p): type of handled exception
- handler_start_addr (type: c_uint64): start address of the handler

<a id="shuriken.dex.dvmexceptions_data_t"></a>

## dvmexceptions\_data\_t Objects

```python
class dvmexceptions_data_t(ctypes.Structure)
```

Structure with the information from the exceptions
in the code

Fields:
- try_value_start_addr (type: c_uint64): start address of the try
- try_value_end_addr (type: c_uint64): last address of the try
- n_of_handlers (type: c_size_t): number of handlers associated with the try
- handler (type: POINTER(dvmhandler_data_t)): pointer to an array of dvmhandler_data_t

<a id="shuriken.dex.dvmdisassembled_method_t"></a>

## dvmdisassembled\_method\_t Objects

```python
class dvmdisassembled_method_t(ctypes.Structure)
```

Structure that represents a disassembled method from
the dalvik file

Fields:
- method_id (type: POINTER(hdvmmethod_t)): pointer to the method
- n_of_registers (type: c_uint16): number of registers
- n_of_exceptions (type: c_size_t): number of exception information structures
- exception_information (type: POINTER(dvmexceptions_data_t)): all the exceptions from the method
- n_of_instructions (type: c_size_t): number of instructions in the method
- instructions (type: hdvminstruction_t): array of all the instructions in the method
- method_string (type: c_char_p): full disassembled method

<a id="shuriken.dex.hdvmclassanalysis_t"></a>

## hdvmclassanalysis\_t Objects

```python
class hdvmclassanalysis_t(ctypes.Structure)
```

Structure that represents a classanalysis

Fields:
- is_external (type: c_char_p): is external class?
- extends_ (type: c_char_p): Name of the class it extends
- name_ (type: c_char_p): Name of the class
- n_of_methods (type: c_size_t): number of methods
- methods (type: POINTER(POINTER(hdvmmethodanalysis_t))): pointer to an array of methods
- n_of_fields (type: c_size_t): number of fields
- fields (type: POINTER(POINTER(hdvmfieldanalysis_t))): pointer to an array of fields
- n_of_xrefnewinstance (type: c_size_t): number of xrefnewinstance
- xrefnewinstance (type: POINTER(hdvm_method_idx_t)): New instance of this class
- n_of_xrefconstclass (type: c_size_t): number of xrefconstclass
- xrefconstclass (type: POINTER(hdvm_method_idx_t)): use of const class of this class
- n_of_xrefto (type: c_size_t): number of xrefto
- xrefto (type: POINTER(hdvm_classxref_t)): Classes that this class calls
- n_of_xreffrom (type: c_size_t): number of xreffrom
- xreffrom (type: POINTER(hdvm_classxref_t)): Classes that call this class

<a id="shuriken.dex.hdvmmethodanalysis_t"></a>

## hdvmmethodanalysis\_t Objects

```python
class hdvmmethodanalysis_t(ctypes.Structure)
```

Structure representing method analysis in HDVM.

Fields:
- name (type: c_char_p): Name of the method.
- descriptor (type: c_char_p): Descriptor of the method.
- full_name (type: c_char_p): Full name of the method, including class name and descriptor.
- external (type: c_int): Flag indicating if the method is external or not.
- access_flags (type: accessflags_e): Access flags of the method.
- class_name (type: c_char_p): Name of the class to which the method belongs.
- basic_blocks (type: POINTER(basic_blocks_t)): Pointer to the basic blocks of the method.
- n_of_xrefread (type: c_size_t): Number of field reads in the method.
- xrefread (type: POINTER(hdvm_class_field_idx_t)): Pointer to the xrefs of field reads.
- n_of_xrefwrite (type: c_size_t): Number of field writes in the method.
- xrefwrite (type: POINTER(hdvm_class_field_idx_t)): Pointer to the xrefs of field writes.
- n_of_xrefto (type: c_size_t): Number of methods called by this method.
- xrefto (type: POINTER(hdvm_class_method_idx_t)): Pointer to the methods called from this method.
- n_of_xreffrom (type: c_size_t): Number of methods that call this method.
- xreffrom (type: POINTER(hdvm_class_method_idx_t)): Pointer to the methods that call this method.
- n_of_xrefnewinstance (type: c_size_t): Number of instances where this method is used to create new instances.
- xrefnewinstance (type: POINTER(hdvm_class_idx_t)): Pointer to the new instances created by this method.
- n_of_xrefconstclass (type: c_size_t): Number of instances where this method uses a const class.
- xrefconstclass (type: POINTER(hdvm_class_idx_t)): Pointer to the const classes used by this method.
- method_string (type: c_char_p): Cache of the method string.

<a id="shuriken.dex.hdvmfieldanalysis_t"></a>

## hdvmfieldanalysis\_t Objects

```python
class hdvmfieldanalysis_t(ctypes.Structure)
```

Structure representing field analysis in HDVM.

Fields:
- name (type: c_char_p): Full name of the FieldAnalysis.
- n_of_xrefread (type: c_size_t): Number of references where the field is read.
- xrefread (type: POINTER(hdvm_class_method_idx_t)): Pointer to the methods where the field is read.
- n_of_xrefwrite (type: c_size_t): Number of references where the field is written to.
- xrefwrite (type: POINTER(hdvm_class_method_idx_t)): Pointer to the methods where the field is written to.

<a id="shuriken.dex.hdvm_class_method_idx_t"></a>

## hdvm\_class\_method\_idx\_t Objects

```python
class hdvm_class_method_idx_t(ctypes.Structure)
```

Xref structure that contains class, method, and instruction address.

Fields:
- cls (type: POINTER(hdvmclassanalysis_t)): Pointer to the class of the xref.
- method (type: POINTER(hdvmmethodanalysis_t)): Pointer to the method of the xref.
- idx (type: c_int64): Instruction address or index.

<a id="shuriken.dex.hdvm_class_field_idx_t"></a>

## hdvm\_class\_field\_idx\_t Objects

```python
class hdvm_class_field_idx_t(ctypes.Structure)
```

Xref structure that contains class, field, and instruction address.

Fields:
- cls (type: POINTER(hdvmclassanalysis_t)): Pointer to the class of the xref.
- field (type: POINTER(hdvmfieldanalysis_t)): Pointer to the field of the xref.
- idx (type: c_int64): Instruction address or index.

<a id="shuriken.dex.hdvm_method_idx_t"></a>

## hdvm\_method\_idx\_t Objects

```python
class hdvm_method_idx_t(ctypes.Structure)
```

Xref that contains a method and instruction address

Fields:
- method (type: POINTER(hdvmmethodanalysis_t)): Pointer to the method of the xref.
- idx (type: c_int64): Instruction address or index.

<a id="shuriken.dex.hdvm_class_idx_t"></a>

## hdvm\_class\_idx\_t Objects

```python
class hdvm_class_idx_t(ctypes.Structure)
```

Xref that contains class and instruction address

Fields:
- cls (type: POINTER(hdvmclassanalysis_t)): class of the xref
- idx (type: c_int64): Instruction address

<a id="shuriken.dex.hdvm_reftype_method_idx_t"></a>

## hdvm\_reftype\_method\_idx\_t Objects

```python
class hdvm_reftype_method_idx_t(ctypes.Structure)
```

Structure that contains a type of reference, a method analysis where reference is
and the idx in the method where the reference to a class is

Fields:
- refType (type: dexref_type_e): type of the reference
- methodAnalysis (type: POINTER(hdvmmethodanalysis_t)): Pointer to the method of the xref
- idx (type: c_uint64): Index of the reference

<a id="shuriken.dex.hdvm_classxref_t"></a>

## hdvm\_classxref\_t Objects

```python
class hdvm_classxref_t(ctypes.Structure)
```

Reference of classes-methods and reference type.

Fields:
- classAnalysis (type: POINTER(hdvmclassanalysis_t)): pointer to a class analysis with the class of the xref
- n_of_reftype_method_idx (type: c_size_t): number of references of type `hdvm_reftype_method_idx_t`
- hdvmReftypeMethodIdx (type: POINTER(hdvm_reftype_method_idx_t)): array of `hdvm_reftype_method_idx_t` references

<a id="shuriken.dex.hdvmbasicblock_t"></a>

## hdvmbasicblock\_t Objects

```python
class hdvmbasicblock_t(ctypes.Structure)
```

Structure that stores information of a basic block.

Fields:
- n_of_instructions (type: c_size_t): Number of instructions in the block.
- instructions (type: POINTER(hdvminstruction_t)): Pointer to the instructions in the block.
- try_block (type: c_int): Flag indicating if this block is a try block.
- catch_block (type: c_int): Flag indicating if this block is a catch block.
- handler_type (type: c_char_p): String representing the handler type.
- name (type: c_char_p): Name of the basic block.
- block_string (type: c_char_p): String representation of the entire basic block.

<a id="shuriken.dex.basic_blocks_t"></a>

## basic\_blocks\_t Objects

```python
class basic_blocks_t(ctypes.Structure)
```

Structure that stores all the basic blocks
from a method.

Fields:
- n_of_blocks (type: c_size_t): number of blocks in the method
- block (type: POINTER(hdvmbasicblock_t)): Pointer to the basic blocks.

