luaconfig.ini is used to control lua glue generation.

### After you modify luaconfig.ini.you have to make tiny change to any uclass's header file to let UnrealHeaderTool run on next compilation.

## 1. GeneratedCodeDir

It's the dir where generated code resist.

The dir sit in **_Plugins/LuaPlugin/Source/LuaPluginRuntime_** and _**Plugins/LuaPlugin/Source/LuaCircularModules**_

## 2. SupportedModules

specific which module you want to access in lua.

you have to add the module to LuaPluginRuntime.build.cs 's PublicDependencyModuleNames or PrivateDependencyModuleNames.

## 3. ChangeableModules

by default, All the class's glue code of the module are put to a single cpp file.Because compile faster,good for engine module.

But not good for gamemodule.when you change some source code.You have to recompile all the glue code cpp.

Mark the module to changeable module,Then luaplugin will generate cpp file for each class.

## 4. CircularModules

if your gamemodule want to interact with Lua.it will dependent on LuaPluginRuntime module.

if your lua code want to interact with gamemodule,Then LuaPluginRuntime will dependent on gamemodule.

They dependent on each other that will fail on compile.

Mark the gamemodule to circularmodules will eliminate the circular dependent.

## 5. SupportedStruct

There are some struct, They aren't USTRUCT in UE4, such as FVector which mark with noexport macro, just cheat UHT to generate 
refelction code for them.

LuaPlugin won't generated glue for such struct by default.

## 6. NoSupportedStruct

Some struct glue code will cause compile or link error.So don't support them.

## 7. PrivatePropertyStruct

The member are accessed in public on USTRUCT version.

But in the runtime version,member is define as private.

That will cause compile error.such as FTransform.

## 8. NoCopyStruct

some struct's copy constructor is define in private.So let LuaPlugin know.Then it won't generate copy function for such struct.

## 9. NoNewStruct

some struct didn't use compiler default constructor.And they are not API struct.

Let LuaPlugin know,Then it won't generate new function for such struct.

## 10. NotSupportedClass

Don't generate glue for this class beacause of some reason.for example, compile error or link error.

## 11. NotSupportedClassFunction
 
Don't generate glue for this function beacause of some reason.for example, compile error or link error.

## 12. NotSupportedClassProperty

Don't generate glue for this property beacause of some reason.for example, compile error or link error.