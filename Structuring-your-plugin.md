# Structuring your plugin
Every class you want to translate should have a separate file or class with the appropriately named attribute.  
All your translator classes should be in a folder called translators.  

Then your plugin should look something like this.  
![](https://i.imgur.com/fAvi83S.png)  
This example shows what your plugin should include together with additional personal code.  
```CS
public void PostProcessTypeModel(TypeModel model, PluginPostProcessTypeModelEventInfo info)
{
    Helpers.Initialize(model);
    Translator.StartTranslating(this);
    info.IsDataModified = true;
}
```
