# <a id="STGeomApiTypes_ISGFFileHeader"></a> Interface ISGFFileHeader

Namespace: [STGeomApiTypes](STGeomApiTypes.md)  
Assembly: STGeomApiTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A0C0C116-57FF-4188-B096-7A79C32D3D62")]
public interface ISGFFileHeader
```

## Properties

### <a id="STGeomApiTypes_ISGFFileHeader_MajorVersion"></a> MajorVersion

```csharp
int MajorVersion { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STGeomApiTypes_ISGFFileHeader_MetaWriter"></a> MetaWriter

```csharp
ISGFMetaWriter MetaWriter { get; }
```

#### Property Value

 [ISGFMetaWriter](STGeomApiTypes.ISGFMetaWriter.md)

### <a id="STGeomApiTypes_ISGFFileHeader_MinorVersion"></a> MinorVersion

```csharp
int MinorVersion { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STGeomApiTypes_ISGFFileHeader_RawMetaJSON"></a> RawMetaJSON

```csharp
string RawMetaJSON { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="STGeomApiTypes_ISGFFileHeader_Assign_STGeomApiTypes_ISGFFileHeader_"></a> Assign\(ISGFFileHeader\)

```csharp
void Assign(ISGFFileHeader Source)
```

#### Parameters

`Source` [ISGFFileHeader](STGeomApiTypes.ISGFFileHeader.md)

