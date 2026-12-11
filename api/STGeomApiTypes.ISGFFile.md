# <a id="STGeomApiTypes_ISGFFile"></a> Interface ISGFFile

Namespace: [STGeomApiTypes](STGeomApiTypes.md)  
Assembly: STGeomApiTypes.dll  

```csharp
[Guid("69B688F8-605E-48A9-A3B5-BB66E989CD10")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ISGFFile
```

## Properties

### <a id="STGeomApiTypes_ISGFFile_Header"></a> Header

```csharp
ISGFFileHeader Header { get; }
```

#### Property Value

 [ISGFFileHeader](STGeomApiTypes.ISGFFileHeader.md)

## Methods

### <a id="STGeomApiTypes_ISGFFile_SaveToReceiver_STGeomApiTypes_ISTGeomReceiver_"></a> SaveToReceiver\(ISTGeomReceiver\)

```csharp
bool SaveToReceiver(ISTGeomReceiver Receiver)
```

#### Parameters

`Receiver` [ISTGeomReceiver](STGeomApiTypes.ISTGeomReceiver.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

