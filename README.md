# SRL Reference

## Srl Library Reference

Standard Runtime Library consists of one module named `Srl` which contains the following modules and classes:

### Network Module

`Network` module contains functions for making network requests. It has the following members:

#### getBuildDependencies

```
func getBuildDependencies(): Array[String];
```

Returns the required dependencies names needed in case of building executable version of projects that use this module.
In the case of `Network` module the function returns one library which is Curl.
`Network` module contains the full path for the file, not only its name because Alusus depends on a version of Curl bundled with Alusus.

#### get

```
1: func get (
     url: ptr[array[Char]], result: ptr[ptr], resultCount: ptr[Int]
   ): Bool;
2: func get (
     url: ptr[array[Char]], filename: ptr[array[Char]]
   ): Bool;
```

1. Get the resource specified by the url and return it.
2. Get the resource specified by the url and store it in the specified file.

#### uriEncode

```
func uriEncode(CharsPtr): String;
```

URL encodes the given string.

#### uriDecode

```
func uriDecode(CharsPtr): String;
```

URL decodes the given string.
