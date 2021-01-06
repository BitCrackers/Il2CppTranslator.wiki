# [Translator](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/Translator.cs), [ITranslator](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/ITranslator.cs), [TranslatorAttribute](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/TranslatorAttribute.cs)
Every class you want to translate should implement the ITranslator interface.
```CS
class YourClassname : ITranslator {
```
This class is used in your main plugin file in the **PostProcessTypeModel** function.
To start the translation process call the **StartTranslating** function.
```CS
Translator.StartTranslating(this)
```
This will locate all the classes with the Translator attribute.
Your class should implement the following functions.
```CS
public void Initialize() {
void TranslateFields() {
void TranslateMethods() {
void TranslateDerivedTypes() {
```
It should also contain the following members.
```CS
public string Name { get; }
public List<System.Type> Dependencies { get; }
```
The **Initialize** function should attempt to find the class that you are looking for and save it in the instance of your translator eg.  
```CS
TypeTranslator _type;
```
The **TranslateFields** function should include all your code that attempts to translate the class like FieldTranslators.
The same goes for the other Translate... functions.  