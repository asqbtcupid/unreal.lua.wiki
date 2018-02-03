1.copy LuaSource and Plugins to your project.

![](https://github.com/asqbtcupid/asqbtcupid.github.com/blob/master/_image/unreallua/install1.png?raw=true)

2.modify luaconfig.ini, Replace all "CatchMe" with your GameModule's name.

![](https://github.com/asqbtcupid/asqbtcupid.github.com/blob/master/_image/unreallua/install2.png?raw=true)

3.modify LuaPluginRuntime.build.cs, Replace "CatchMe" with your GameModule's name.

### It's PublicIncludePathModuleNames!!!

### It's PublicIncludePathModuleNames!!!

### It's PublicIncludePathModuleNames!!!

![](https://github.com/asqbtcupid/asqbtcupid.github.com/blob/master/_image/unreallua/install3.png?raw=true)

4.modify LuaCircularModules.build.cs, Replace "CatchMe" with your GameModule's name.

![](https://github.com/asqbtcupid/asqbtcupid.github.com/blob/master/_image/unreallua/install4.png?raw=true)

5.If you want to use Lua in c++, modify your project.build.cs, add "LuaPluginRuntime" to your PublicDependencyModuleNames.

![](https://github.com/asqbtcupid/asqbtcupid.github.com/blob/master/_image/unreallua/install5.png?raw=true)

## Link Error part1

![](https://github.com/asqbtcupid/asqbtcupid.github.com/blob/master/_image/unreallua/install6.png?raw=true)

When you add new module to support or add new UCLASS, you may meet link error something like "FixLinkFunc_xxxxxx".

Don't worry, make tiny change to your project.build.cs such as empty space.In this repository,It's CatchMe.build.cs.

Then compile again,Link error will disappear.

## Link Error part2

If link error still exist, figure out which UCLASS or USTRUCT cause from output log.Then config luaconfig.ini to stop exported them to lua.

