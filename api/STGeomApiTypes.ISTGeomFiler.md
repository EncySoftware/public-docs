# <a id="STGeomApiTypes_ISTGeomFiler"></a> Interface ISTGeomFiler

Namespace: [STGeomApiTypes](STGeomApiTypes.md)  
Assembly: STGeomApiTypes.dll  

```csharp
[Guid("DBB8B036-6D6C-4F90-AEB6-A2BE211F6318")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ISTGeomFiler
```

## Methods

### <a id="STGeomApiTypes_ISTGeomFiler_CloseFile"></a> CloseFile\(\)

```csharp
bool CloseFile()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomFiler_OpenFile_System_String_STGeomApiTypes_ISTGeomReceiver_"></a> OpenFile\(string, ISTGeomReceiver\)

```csharp
bool OpenFile(string FileName, ISTGeomReceiver Receiver)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Receiver` [ISTGeomReceiver](STGeomApiTypes.ISTGeomReceiver.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomFiler_StartFile_System_String_"></a> StartFile\(string\)

```csharp
bool StartFile(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_ISTGeomFiler_StartReadFile_System_String_"></a> StartReadFile\(string\)

```csharp
ISGFFile StartReadFile(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ISGFFile](STGeomApiTypes.ISGFFile.md)

### <a id="STGeomApiTypes_ISTGeomFiler_StopReadFile_STGeomApiTypes_ISGFFile__"></a> StopReadFile\(out ISGFFile\)

```csharp
void StopReadFile(out ISGFFile sgfFile)
```

#### Parameters

`sgfFile` [ISGFFile](STGeomApiTypes.ISGFFile.md)

