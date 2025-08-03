
## GameplayEffectContext
`FGameplayEffectContext`是GAS体系中用于传递上下文信息的结构，提供必要的上下文和附加数据支持。主要用于`GameplayAbility`(GA)、`GameplayEffect`(GE)、`GameplayCue`(GC)的上下文信息传递

`FGameplayEffectContextHandle`封装`FGameplayEffectContext`共享指针，通过Handle可以直接获取和操作FGameplayEffectContext实例
`TSharedPtr<FGameplayEffectContext> Context = Handle->Data`

`FGameplayEffectContextHandle`在绝大多数情况下替代`FGameplayEffectContext`作为参数传递或者变量存放， 因为内部包含的是实例的共享指针而且支持网络复制。内部封装`FGameplayEffectContext`共享指针，自然可以存放子类实例。**可以通过创建`FGameplayEffectContext`的子类来扩展上下文信息，附加额外的信息。**

一般用法是在触发时创建上下文信息`FGameplayEffectContext`，在整个执行过程中可以通过`FGameplayEffectContextHandle`填充、修改、传递上下文信息。

FGameplayEventData是GA在尝试激活时可以传入的参数信息，激活成功后在GA的实例中保存了一份FGameplayEventData的数据。
![[Pasted image 20250306154540.png]]

GameplayEffect(GE)通过**FGameplayEffectContext**传递上下文信息:
![[Pasted image 20250306155553.png]]

为什么FGameplayEffectContext要封装成一个Handle结构而不是直接使用基类指针呢。因为涉及到了网络复制，F类(结构体或者不继承自UObject的原生类)是无法通过指针进行网络复制的，所以将其封装成一个Handle结构体，再通过实现Handle结构体的自定义网络序列化NetSerialize来达到网络复制的目的。

### 访问链
**FGameplayEffectSpec**(对象)->EffectContext  得到contexthandle
**ContextHandle**(对象)->Data   得到`TSharedPtr<FGameplayEffectContext>`对象
**TSharedPtr\<FGameplayEffectContext\>** (对象).Get()    得到FGameplayEffectContext的原始指针

### 参数说明
![[Pasted image 20250306164809.png]]