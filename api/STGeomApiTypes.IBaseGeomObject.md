# <a id="STGeomApiTypes_IBaseGeomObject"></a> Interface IBaseGeomObject

Namespace: [STGeomApiTypes](STGeomApiTypes.md)  
Assembly: STGeomApiTypes.dll  

```csharp
[Guid("CDCE0802-CAD1-4599-A9F9-879172A19B07")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IBaseGeomObject
```

## Methods

### <a id="STGeomApiTypes_IBaseGeomObject_CopyFrom_STGeomApiTypes_IBaseGeomObject_"></a> CopyFrom\(IBaseGeomObject\)

```csharp
bool CopyFrom(IBaseGeomObject Source)
```

#### Parameters

`Source` [IBaseGeomObject](STGeomApiTypes.IBaseGeomObject.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_IBaseGeomObject_GetCADID"></a> GetCADID\(\)

```csharp
string GetCADID()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IBaseGeomObject_GetName"></a> GetName\(\)

```csharp
string GetName()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IBaseGeomObject_SetCADID_System_String_"></a> SetCADID\(string\)

```csharp
void SetCADID(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IBaseGeomObject_SetName_System_String_"></a> SetName\(string\)

```csharp
void SetName(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

