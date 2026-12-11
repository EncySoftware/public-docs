# <a id="CAMAPI_DotnetHelper_FaceMapFile"></a> Class FaceMapFile

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Face map file ICamApiViewPort.SaveFaceMap and ICamIpcViewPort.SaveFaceMap write (version 3): the number of the face
or mesh seen in every pixel of the map of the camera given, 0 where none is seen, the normal and the depth of every
pixel, the FullName of every number and the camera the map was drawn with.

```csharp
public sealed class FaceMapFile
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceMapFile](CAMAPI.DotnetHelper.FaceMapFile.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Properties

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Count"></a> Count

How many numbers the map has: they run from 1 to Count without gaps.

```csharp
public int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Depths"></a> Depths

Z of the point seen in every pixel in the axes of the screen, the Z ModelToScreen gives it, in millimetres,
greater nearer to the viewer, in the order of Numbers; NaN where nothing is seen.

```csharp
public float[] Depths { get; }
```

#### Property Value

 [float](https://learn.microsoft.com/dotnet/api/system.single)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_FullNames"></a> FullNames

FullNames by number: element 0 is an empty string for the pixels where no face is seen, element k is the
FullName of number k.

```csharp
public string[] FullNames { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Height"></a> Height

Height of the map in pixels.

```csharp
public int Height { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_ModelToScreen"></a> ModelToScreen

A point of the geometry model as the row (x, y, z, 1) times this matrix gives (X, Y, Z, 1) in the axes of the
screen, the axes of ViewBox and Depths: 16 numbers row by row.

```csharp
public double[] ModelToScreen { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_ModelView"></a> ModelView

Model view matrix the faces were drawn into the map with: 16 numbers row by row, see Projection.

```csharp
public double[] ModelView { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Normals"></a> Normals

The normal of every pixel, 4 numbers a pixel in the order of Numbers - X, Y, Z of the flat normal of the triangle
seen there in the axes of the screen (X to the right, Y up, Z to the viewer) times 127, and 0; all 0 where
nothing is seen.

```csharp
public sbyte[] Normals { get; }
```

#### Property Value

 [sbyte](https://learn.microsoft.com/dotnet/api/system.sbyte)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Numbers"></a> Numbers

Numbers of the pixels row by row from the top, each row from left to right.

```csharp
public uint[] Numbers { get; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Projection"></a> Projection

Projection matrix the faces were drawn into the map with: 16 numbers row by row. A point of the geometry
model as the row (x, y, z, 1) times ModelView times Projection gives its clip coordinates (X, Y, Z, W).

```csharp
public double[] Projection { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Version"></a> Version

Version of the file, 3.

```csharp
public uint Version { get; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_ViewBox"></a> ViewBox

Edges of the map in the axes of the screen: Min.X, Min.Y, Max.X, Max.Y.

```csharp
public double[] ViewBox { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_ViewMatrix"></a> ViewMatrix

Matrix of the camera the map was drawn with, as ICamApiViewPort.Matrix: 16 numbers row by row.

```csharp
public double[] ViewMatrix { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)\[\]

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Width"></a> Width

Width of the map in pixels.

```csharp
public int Width { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Item_System_Int32_System_Int32_"></a> this\[int, int\]

Number of pixel (x, y) of the map, from the top-left corner. ArgumentOutOfRangeException outside the map.

```csharp
public uint this[int x, int y] { get; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

## Methods

### <a id="CAMAPI_DotnetHelper_FaceMapFile_DepthAt_System_Int32_System_Int32_"></a> DepthAt\(int, int\)

Depth of pixel (x, y) of the map, from the top-left corner, see Depths; NaN where nothing is seen.
ArgumentOutOfRangeException outside the map.

```csharp
public float DepthAt(int x, int y)
```

#### Parameters

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`y` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [float](https://learn.microsoft.com/dotnet/api/system.single)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_FullNameAt_System_Int32_System_Int32_"></a> FullNameAt\(int, int\)

FullName of the face or mesh seen in pixel (x, y) of the map; an empty string where none is seen.
ArgumentOutOfRangeException outside the map.

```csharp
public string FullNameAt(int x, int y)
```

#### Parameters

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`y` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_NormalAt_System_Int32_System_Int32_"></a> NormalAt\(int, int\)

Unit normal of pixel (x, y) of the map, from the top-left corner, in the axes of the screen; (0, 0, 0) where
nothing is seen. ArgumentOutOfRangeException outside the map.

```csharp
public (float X, float Y, float Z) NormalAt(int x, int y)
```

#### Parameters

`x` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`y` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 \([float](https://learn.microsoft.com/dotnet/api/system.single) [X](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single,system.single,system.single\-.x), [float](https://learn.microsoft.com/dotnet/api/system.single) [Y](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single,system.single,system.single\-.y), [float](https://learn.microsoft.com/dotnet/api/system.single) [Z](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.single,system.single,system.single\-.z)\)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_Read_System_String_"></a> Read\(string\)

Reads the file. Throws when the file is not a whole face map of version 3.

```csharp
public static FaceMapFile Read(string path)
```

#### Parameters

`path` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [FaceMapFile](CAMAPI.DotnetHelper.FaceMapFile.md)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_TryCopyToUInt16_System_UInt16___"></a> TryCopyToUInt16\(ushort\[\]\)

Copies the numbers into destination as 16-bit numbers, row by row from the top. False, with destination
untouched, when a number in Numbers does not fit 16 bits.

```csharp
public bool TryCopyToUInt16(ushort[] destination)
```

#### Parameters

`destination` [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)\[\]

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_FaceMapFile_TryProject_System_Double_System_Double_System_Double_System_Double__System_Double__"></a> TryProject\(double, double, double, out double, out double\)

Point of the map a point of the geometry model falls on, in pixels from the top-left corner of the map:
column (X/W + 1)/2·Width, row (1 - Y/W)/2·Height; pixel (x, y) covers columns x to x + 1 and rows y to y + 1.
False when the point is not in front of the camera (W is not positive).

```csharp
public bool TryProject(double x, double y, double z, out double column, out double row)
```

#### Parameters

`x` [double](https://learn.microsoft.com/dotnet/api/system.double)

`y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`z` [double](https://learn.microsoft.com/dotnet/api/system.double)

`column` [double](https://learn.microsoft.com/dotnet/api/system.double)

`row` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

