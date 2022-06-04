## 生命周期
* 生命周期函数通俗的讲就是组件创建、组件更新、组件销毁的时候会触发的一系列的方法
* 每个接口都有唯一的一个钩子方法，他们的名字是由接口名再加上ng前缀构成的，比如OnInit接口的钩子方法叫做ngOnInit.

## 生命周期钩子分类
1. 指令与组件共有的钩子
  ngOnChanges
  ngOnInit
  ngDoCheck
  ngOnDestory
2. 组件特有的钩子
  ngAfterContentInit
  ngAfterContentChecked
  ngAfterViewInit
  ngAfterViewChecked  

![](https://upload-images.jianshu.io/upload_images/12738399-0b449bfac87ef8f4.png?imageMogr2/auto-orient/strip|imageView2/2/w/218/format/webp)  

## Angular指令生命周期钩子的作用及调用顺序  
1. ngOnChanges- 当数据绑定输入属性的值发生变化时调用
2. ngOnInit- 在第一次ngOnChanges后调用
3. ngDoChecked- 自定义的方法，用于检测和处理值的改变
4. ngAfterContentChecked- 组件每次检查内容时调用
5. ngAfterContentChecked- 组件相应的视图初始化之后调用
6. ngAfterViewInit- 组件相应的视图初始化之后调用
7. ngAfterViewChecked- 组件每次检查视图时调用
8. ngOnDestory- 指令销毁前调用

## Angular 指令生命周期钩子详解
### 1. 构造函数
constructor是ES6中class新增的属性，在Angular中constructor用于注入依赖，组件的构造函数会在所有的生命周期钩子之前被调用，它主要用于依赖注入或执行简单的数据初始化操作








