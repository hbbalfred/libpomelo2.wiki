在Unity中使用libpomelo2
======================

* [libpomelo2](https://github.com/NetEase/libpomelo2)
* [gyp](https://gyp.googlecode.com)

由于NetEase调整策略，pomelo的客户端代码只用c维护，其它语言仅作为native扩展。
所以要在Unity中使用libpomelo2，就需要实现Unity Plugin.

* [Unity Plugin手册](http://docs.unity3d.com/Manual/Plugins.html)

首先，要弄清楚在Unity中调用dll有两种情况：

1. 用c#写的dll（或者说Unity能识别的语言写的dll），这种叫静态调用。
用起来和源码没有区别，相当于一个编译好的代码库。
写这种dll的时候，不能使用Unity支持范围外的语言特性，比如目前Unity支持到.NetFramework 3.5。
还有如果dll内要用UnityEngine的程序，需要先引用Unity的dll。

   [官方介绍](http://docs.unity3d.com/Manual/UsingDLL.html)

2. 用其它语言比如c/c++写的dll，这种叫动态调用。
这个涉及.Net里的PInvoke（平台调用服务）。

   大坑预警！！

   * [PInovke介绍](https://msdn.microsoft.com/zh-cn/library/aa288468(v=vs.71).aspx)
   * [PInvoke科普](http://blog.csdn.net/yapingxin/article/details/7288325)
   * [PInvoke详解](http://www.mono-project.com/docs/advanced/pinvoke/)

**PInvoke系列教程**
- http://manski.net/2012/05/pinvoke-tutorial-basics-part-1/
- http://manski.net/2012/06/pinvoke-tutorial-passing-strings-part-2/
- http://manski.net/2012/06/pinvoke-tutorial-passing-parameters-part-3/
- http://manski.net/2012/06/pinvoke-tutorial-pinning-part-4/

**c返回类型是`const char*`时，c#的返回类型为什么要用`IntPtr`而不用`String`**
- https://stackoverflow.com/questions/370079/pinvoke-for-c-function-that-returns-char

**c在回调c# delegate时，由于GC导致的报错该如何避免**
- https://stackoverflow.com/questions/5618919/c-sharp-dll-p-invoke-callbackoncollecteddelegate-error

**接上，为何传递给c的回调函数，不能直接是函数定义，而必须是函数引用**
- https://stackoverflow.com/questions/1681930/what-is-the-difference-between-a-delegate-instance-and-a-method-pointer
