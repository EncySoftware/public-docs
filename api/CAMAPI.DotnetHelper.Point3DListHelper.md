# <a id="CAMAPI_DotnetHelper_Point3DListHelper"></a> Class Point3DListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)

```csharp
public static class Point3DListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[Point3DListHelper](CAMAPI.DotnetHelper.Point3DListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_Point3DListHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPoint3DList__STTypes_TST3DPoint_"></a> Add\(ComWrapper<ICamApiPoint3DList\>, TST3DPoint\)

Add a point and return its index

```csharp
public static int Add(this ComWrapper<ICamApiPoint3DList> listCom, TST3DPoint point)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)\>

`point` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Point3DListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPoint3DList__"></a> Count\(ComWrapper<ICamApiPoint3DList\>\)

Number of points in the list

```csharp
public static int Count(this ComWrapper<ICamApiPoint3DList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_Point3DListHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPoint3DList__System_Int32_"></a> Item\(ComWrapper<ICamApiPoint3DList\>, int\)

Get point by index

```csharp
public static TST3DPoint Item(this ComWrapper<ICamApiPoint3DList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

