# [Helpers](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Util/Helpers.cs)
The helpers class contains a selection of static methods you can use to navigate around the **TypeModel** created by [Il2CppInspector](https://github.com/djkaty/Il2CppInspector).  
To use the class make sure to first call the `Helpers.Initialize()` function in your **PostProcessTypeModel** function with the TypeModel provided as argument.
```CS
Helpers.Initialize(model);
```
### Helper functions
**GetType** attempts to find a type by name.
```CS
TypeInfo GetType(string name);
```
**GetField** attempts to find a field by name.
```CS
FieldInfo GetField(string name);
```
**GetMethod** attempts to find a method by name.
```CS
MethodInfo GetMethod(string name);
```
**GetTypeWithNumStaticFields** returns all types with the amount of static fields
```CS
IList<TypeInfo> GetTypeWithNumStaticFields(int count);
```
**FindTypeWithSequence** attempts to find a type with a sequence field types.
```CS
TypeInfo FindTypeWithSequence(IEnumerable<string> sequence);

Helpers.FieldSequenceEqual(new List<string>() { "*", "*", "Single", "Single", "AudioClip", "ParticleSystem", "*", "*", "Single", "Collider2D", "*", "Coroutine" });
```