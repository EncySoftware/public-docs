# <a id="CAMIPC_DotnetHelper_IteratorHelper"></a> Class IteratorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for iterators

```csharp
public static class IteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IteratorHelper](CAMIPC.DotnetHelper.IteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_IteratorHelper_AsComEnumerable__2_CAMAPI_DotnetHelper_ComWrapper___0__System_Func___0___1__System_Func___0_System_Boolean__System_Func___0_System_Boolean__System_Func___0_System_Boolean__System_Action___0__"></a> AsComEnumerable<TIter, TNode\>\(ComWrapper<TIter\>, Func<TIter, TNode?\>, Func<TIter, bool\>, Func<TIter, bool\>?, Func<TIter, bool\>?, Action<TIter\>?\)

List all nodes in iterator, depth first

```csharp
public static IEnumerable<TNode> AsComEnumerable<TIter, TNode>(this ComWrapper<TIter> iter, Func<TIter, TNode?> current, Func<TIter, bool> moveToSibling, Func<TIter, bool>? moveToChild, Func<TIter, bool>? moveToParent, Action<TIter>? reset) where TIter : class where TNode : IDisposable
```

#### Parameters

`iter` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<TIter\>

`current` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<TIter, TNode?\>

`moveToSibling` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<TIter, [bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>

`moveToChild` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<TIter, [bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>?

`moveToParent` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<TIter, [bool](https://learn.microsoft.com/dotnet/api/system.boolean)\>?

`reset` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<TIter\>?

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<TNode\>

#### Type Parameters

`TIter` 

`TNode` 

