c++只能调用lua里定义的全局方法，调用的方法非常简单：
```
不需要返回值：
UTableUtil::call(function_name, parameter1, parameter2, ...);
需要返回值时：
UTableUtil::callr<returntype>(function_name, parameter1, parameter2, ...);
```
不需要指定实参的类型和个数，需要指定返回值的类型。

实参都是值传递，支持以下类型

* UCLASS系列的类实例的指针

* luaconfig.ini导出的struct结构体

* c++的基本类型，int, float, double, bool

* FString,FText,FName虚化字符串类

* TArray\<T\> T为以上这些类型，到lua时里被转化成了table类型，下标从1开始，lua里改变table里的值，不会影响到原始的TArray数组

* TWeakObjectPtr\<T\>T为特殊的几个类，

当传递类实例指针传进lua时，lua里可以用该实例来调用定义了UFUNCTION的成员函数，和读写定义了UPROPERTY的成员变量
