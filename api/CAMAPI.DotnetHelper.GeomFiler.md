# <a id="CAMAPI_DotnetHelper_GeomFiler"></a> Class GeomFiler

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ISTGeomFiler](STGeomApiTypes.ISTGeomFiler.md)

```csharp
public static class GeomFiler
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeomFiler](CAMAPI.DotnetHelper.GeomFiler.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeomFiler_CloseFile_CAMAPI_DotnetHelper_ComWrapper_STGeomApiTypes_ISTGeomFiler__"></a> CloseFile\(ComWrapper<ISTGeomFiler\>\)

Finish writing the SGF file

```csharp
public static bool CloseFile(this ComWrapper<ISTGeomFiler> geomFilerCom)
```

#### Parameters

`geomFilerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ISTGeomFiler](STGeomApiTypes.ISTGeomFiler.md)\>

Object

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Success status

### <a id="CAMAPI_DotnetHelper_GeomFiler_OpenFile_CAMAPI_DotnetHelper_ComWrapper_STGeomApiTypes_ISTGeomFiler__System_String_STGeomApiTypes_ISTGeomReceiver_"></a> OpenFile\(ComWrapper<ISTGeomFiler\>, string, ISTGeomReceiver\)

Open the SGF file and read it

```csharp
public static bool OpenFile(this ComWrapper<ISTGeomFiler> geomFilerCom, string fileName, ISTGeomReceiver receiver)
```

#### Parameters

`geomFilerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ISTGeomFiler](STGeomApiTypes.ISTGeomFiler.md)\>

Object

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

The path to the SGF file

`receiver` [ISTGeomReceiver](STGeomApiTypes.ISTGeomReceiver.md)

The interface where the SGF file will be read

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Success status

### <a id="CAMAPI_DotnetHelper_GeomFiler_StartFile_CAMAPI_DotnetHelper_ComWrapper_STGeomApiTypes_ISTGeomFiler__System_String_"></a> StartFile\(ComWrapper<ISTGeomFiler\>, string\)

Start writing SGF file

```csharp
public static bool StartFile(this ComWrapper<ISTGeomFiler> geomFilerCom, string fileName)
```

#### Parameters

`geomFilerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ISTGeomFiler](STGeomApiTypes.ISTGeomFiler.md)\>

Object

`fileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

The path to the SGF file

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

Success status

### <a id="CAMAPI_DotnetHelper_GeomFiler_WriteGeometry_CAMAPI_DotnetHelper_ComWrapper_STGeomApiTypes_ISTGeomFiler__System_Action_STGeomApiTypes_ISTGeomReceiver__"></a> WriteGeometry\(ComWrapper<ISTGeomFiler\>, Action<ISTGeomReceiver\>\)

Cast the filer to [ISTGeomReceiver](STGeomApiTypes.ISTGeomReceiver.md) and invoke the given action.
Use this instead of <code>AsInstanceOf</code> to keep the cast inside the MTA lambda.

```csharp
public static void WriteGeometry(this ComWrapper<ISTGeomFiler> geomFilerCom, Action<ISTGeomReceiver> action)
```

#### Parameters

`geomFilerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ISTGeomFiler](STGeomApiTypes.ISTGeomFiler.md)\>

`action` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[ISTGeomReceiver](STGeomApiTypes.ISTGeomReceiver.md)\>

