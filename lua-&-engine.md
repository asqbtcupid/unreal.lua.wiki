Lua control ue4 engine through uobject system.

### Init & Shutdown

* Lua env will be initialized autoly When you call LuaCtor or LuaCall.

	You can call UTableUtill::Init() to invoke initialization explicitly.

* lua env won't be shutdown until you call UTable::shutdown() or exit game.

	In editor mode, Lua env will be shutdown before new game start.

	

### lua_State
There will be **only one** lua_State for each ue4 process.even if you play multiple gameinstance in editor mode.They share the same lua_State.

### Lua & C++

After Initilization,Lua will create item for each native uclass and put the item to _G.The key is the uclass's name and the value is a table contain the uclass's function.

* UObject
	
	When you get an uobject instance in lua,It's type is userdata.It's metatable is the _G[classname].
	
	1. UFUNCTION()
		
		Lua can call uobject's ufunction whose parameter type and return type are supported.
	2. UPROPERTY()
	
		the metatable's \_\_index let you get the property value by calling the related LuaGet_propertyname function.
		
		and the \_\_newindex let you set the property value by calling the related LuaSet_propertyname function.
		
	
	
* UStruct
	
	1. UPROPERTY()

	
* UEnum

	have a look to all_enum.lua.h
* Interface
### Lua call blueprint

*	UObject
* 	UStruct
