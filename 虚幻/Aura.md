## 当有效果被应用到角色身上时，应该如何处理？
在设置好ASC的ability actor info之后，调用设置好后的回调函数AbilityActorInfoSet()。在这个函数里给引擎自带的委托OnGameplayEffectAppliedDelegateToSelf绑定一个RPC函数。这个函数查出该效果身上所带的标签（通常是一个消息标签），然后调用标签对应的行为（又是一个委托A）（如果是一个消息标签，可能会触发屏幕显示出消息的行为，如果是别的标签，就对应别的行为，这个逻辑写在那个委托A绑定的函数里）。委托A在OverlayWidgetController里绑定函数

## gameplay task
这将开启一个异步的任务。
首先在c++类中建一个类用于继承UAbilityTask。在这个类中需要有一个静态工厂方法用于生成该类的对象，这个方法的第一个参数和方法名是固定的。注意上面的宏，有点长。可以往这个方法的参数列表里append其他参数，但在这个方法里通常只是为了生成对象，所以一般如果要加额外的参数，对应也要给这个类加额外的成员变量，然后用那些参数为新生成的该类对象的成员变量赋值，返回新对象。
```c++
UFUNCTION(BlueprintCallable,Category="Ability|Task",meta=(DisplayName="TargetDataUnderMouse", HidePin = "OwingAbility", DefaultToSelf = "OwingAbility", BlueprintInternalUseOnly = "true"))
static UTargetDataUnderMouse* CreateTargetDataUnderMouse(UGameplayAbility* OwingAbility);
```

在蓝图中，执行该函数，就会返回一个该任务的对象。目前该节点在蓝图中的样子如下Async Task即为我们的那个函数返回的那个对象。但是现在这个节点没有任何异步任务和它绑定，因此要去c++类里面去加。
![[Pasted image 20250304110616.png]]

加的异步任务为动态代理的形式（就是declare 宏）
```c++
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FMouseTargetDataSignature, const FGameplayAbilityTargetDataHandle&, Data);

class 类名
{
	...
	UPROPERTY(BlueprintAssignable) 
	FMouseTargetDataSignature ValidData;
}
```
加了之后，节点变成下图。Data就是那个动态代理的参数，ValidData就是那个动态代理，动态代理通常就代表着一堆任务。因此我们就需要去广播那个代理，来让它完成那一组任务。广播是在c++里广播，绑定到那个代理身上的任务就是validData延伸出去的引脚。当c++里调用broadcast时，validdata引脚就会开始流动
![[Pasted image 20250304112519.png]]

现在存在一个问题。在技能被激活后，触发服务器端的激活函数，然后在两端的激活函数内部进行鼠标捕获位置，并广播出来（两端激活函数是相同的）。广播时需要一个参数，这个参数来源于客户端的鼠标捕获坐标，这个客户端的捕获坐标会自动通过RPC也传给服务端。由于需要客户端提交到服务器端，有网络的延迟，且客户端请求服务端也调用激活函数也需要延迟（为了让权威同步）。你无法确定哪个更快，比如当前问题就是AT激活时，坐标位置还没有提交到服务器，而服务器已经调用了激活函数了，所以在服务器向后运行时是没有坐标值的（就使用默认值0）。当然，若服务器先收到数据，再调用激活函数，那就没有问题。
好在，GAS系统里面想到了这一点，它内置一套TargetData的系统（FGameplayAbilityTargetData）帮助我们实现从客户端提交数据并实现了异步等待数据提交完成再向后执行的逻辑。通过ServerSetReplicatedTargetData()函数将数据上传到服务器，并在服务器生成或查找（FindorAdd）FAbilityTargetDataSetDelegate委托，并将数据广播出去，在技能里面，通过在AbilityTargetDataMap（Key是技能实例，value是TargetData）获取到实际数据，来运行后续的逻辑。

现在分两种情况讨论，假设每种情况下，客户端都已经执行到AbilitySystemComponent->ServerSetReplicatedTargetData这句话了：
1. targetdata先到，而activate后到。此时客户端执行的ServerSetReplicatedTargetData是一个对服务端的RPC，在服务端的对应implementation函数里会生成（FindorAdd）一个`FAbilityTargetDataSetDelegate`委托（该委托与original prediction key绑定），设置数据已确认，并广播那个委托。但此时那个委托没有被绑定任何函数，因此是空广播，之后客户端自己广播自己的自定义委托。等到服务端activate到了后，通过调用`AbilityTargetDataSetDelegate`函数来查找（FindorAdd）是否有对应original prediction key的委托，然后给那个委托绑定一个我们<font color="red">自定义的回调函数</font>（这里面广播我们自定义的异步任务）。之后调用`CallReplicatedTargetDataDelegatesIfSet`确认数据是否收到，若收到则再广播一次那个委托（防止之前的白广播），调用我们<font color="red">自定义的回调函数</font>。
2. targetdata后到，而activate先到。此时先调用`AbilityTargetDataSetDelegate`函数来查找（FindorAdd）是否有对应original prediction key的委托（此时对应add），然后给那个委托绑定一个我们<font color="red">自定义的回调函数</font>（这里面广播我们自定义的异步任务）。然后调用`CallReplicatedTargetDataDelegatesIfSet`确认数据是否收到，此时返回false。那么服务器就调用一个等待函数进行等待。当客户端数据到达后，`ServerSetReplicatedTargetData`会在数据首次到达时广播`FAbilityTargetDataSetDelegate`委托，且由于服务端先到，所以服务端已经给那个`FAbilityTargetDataSetDelegate`委托绑定了函数了，所以，服务端也运行自定义的异步任务。

最后服务端总是在<font color="red">自定义的回调函数</font>中运行自定义的异步任务，同时清理此次发送的targetdata（调用ConsumeClientReplicatedTargetData函数）。

## 经验值系统
![[Pasted image 20250401190643.png]]

![[Pasted image 20250401192702.png]]

## 制作混合动画
1. 需要建一个叫做blend space的蓝图，右键点击文件夹，animation->blend space，然后选择一个基本的动画，之后再去添加要混合进来的动画
2. 设置参数，当某个值达到什么时，就切换为另一个动画。主要是设置axis，可以设置横轴或纵轴，设置它们的最小值和最大值，我们通常使用横轴，纵轴就留着它为None
![[Pasted image 20250403225228.png]]
轴体现在下部的图里，可以看到横轴为speed，纵轴为None，与上图是对应的
![[Pasted image 20250403225515.png]]

然后我们把动画拖进去，拖进去的动画就在图里显示成一个点，如下图，我把idle拖到横轴为0处，把walk拖到横轴为100处。当speed等于100时，动画就完全由walk组成，当speed等于0时，动画完全由idle组成，speed为中间数时，就是两个动画根据比例的混合。<font color="red">现在关键在于如何设置speed的值</font>
![[Pasted image 20250403225636.png]]

此外还有别的参数，如weight speed，当设置它大于0时，他会在1/weight speed 秒内完成动作的转换，使得可以有更少的中间动作。
![[Pasted image 20250403230027.png]]

## 输入
1. 输入由action，input component，playercontroller，input mapping context ，input config共5部分组成。
2. input config是我们自己定义的数据资产，把action和gameplay tag绑定在一起，形成一个结构体，数据资产里就是那个结构体的数组。（我们只能对行为加标签，因为行为有具体的类型`UInputAction`,而按键没类型。）因此后面我们对技能处理时，也只能一个键对应一个行为，而不是一个技能行为对应一组按键。

3. action表示一类行为，它不包括具体的按键，只说明这类行为可以用一个什么数据类型表示。例如移动行为（上下左右）可以用一个二维向量表示，一个释放火球的行为可以用一个数字来表示。<font color="red">我们应该首先定义好行为</font>

4. input mapping context是蓝图类，它为各个行为安排输入映射，如为移动分配(WASD)四个按键，它的逻辑是，根据行为的数据类型生成一个初始值（例如移动行为是二维向量，那么生成一个初始值(1, 0)）。然后通过modifier对初始值进行修改，modifier可选的操作有取反，交换轴（(1,0)变成（0，1））等。之后若按下、放开、长按那些按键（视配置而定），即视为“**触发了行为**”。<font color="red">最后把input mapping context添加到增强输入子系统里，这个过程可以发生在自定义的playercontroller的begin play里</font>
```c++
	UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer());//获取当前本地玩家的输入子系统。它是虚幻引擎增强输入系统的一部分。
if(Subsystem) //对于多人游戏来说，客户端此时可能不会有自己的输入子系统
	Subsystem->AddMappingContext(AuraContext, 0);//将AuraContext添加到输入子系统中，0是映射的优先级。输入子系统会根据这个上下文来处理输入。
```
5.  input component. 它用于为行为绑定函数。即当**触发行为时**应该执行哪些对应的函数（按下、长按、松开）。它的核心成员函数为 BindAction。参数3通常为this，用于反射（绑定哪个对象上的函数），参数4是一个函数地址。参数二是按键方式枚举，start表示按下，release释放，held长按等。它通常被自动设置给playercontroller，成为其的一个成员变量InputComponent。在项目设置里修改default input component class项可以指定系统使用自己的子类。关于第五个参数，若不传第五个参数，则绑定的回调函数的入参需要被固定为
    `const FInputActionValue& InputActionValue`.
![[Pasted image 20250404212611.png]]

6. playercontroller 用于控制人物。在加载场景时，若game mode里指定了default pawn class类，则会自动生成一个那个类的实例并使用playercontroller**控制它**，即在那个实例上可以通过getplayercontroller函数得到playercontroller。人物被**控制**后，服务端会调用possessedby函数（客户端不会）。对于AI Controller，若希望一个角色被AI Controller控制，则需要设置其成员变量`AI Controller Class`，那是一个TSubClass类型，并且在编辑器的pawn栏里auto possess AI选择spwan and place in world。

	说回输入，在playercontroller类中，系统自动调用一个`SetupInputComponent()`的成员方法，可以重写那个成员方法来在里面获取 input component对象，进而进行技能输入映射的绑定。

当按下一个按键时，增强输入子系统就会感知到触发了哪个行为，然后通知input component执行对应函数并传递按下了哪个键。

针对技能行为们，我们为技能行为们只绑定一个函数，那个函数接受一个参数为input config中与之对应的tag。然后调用ASC中定义的方法，去遍历角色身上可激活的技能，当匹配到对应的input tag时，激活它。为此，我们还要重写技能类，在它身上放一个成员变量表示input tag。在give时，调用`AbilitySpec.GetDynamicSpecSourceTags().AddTag(AuraAbility->StartupInputTag);`把tag加到技能里

## 调试技巧

画调试箭头
`UKismetSystemLibrary::DrawDebugArrow(AActor* 世界上下文物体,FVector 箭头起点,FVector 箭头终点,int 箭头粗细, FlinearColor::Red,int 箭头持续时间)`


屏幕上打字
FString Message = FString::Printf(TEXT("Tag数：%d"), NewCount);
GEngine->AddOnScreenDebugMessage(-1, 5.0f, FColor::Yellow, Message);

## 修改配置文件
打开虚幻工程下的Config文件

DefaultGame.ini
添加如下语句。
第二句表示使用我们自己的AbilitySystemGlobalsClass
第三句指定GameplayCueNotify的文件夹，防止游戏在整个工程中搜索GameplayCueNotify，减慢速度。

 \[/Script/GameplayAbilities.AbilitySystemGlobals]
+AbilitySystemGlobalsClassName="/Script/Aura_Learn.AuraAbilitySystemGlobals"
+GameplayCueNotifyPaths=/Game/Blueprints/AbilitySystem/GameplayCueNotify

---

DefaultEngine.ini
在顶部添加如下语句
表明每次网络更新，最多发送10个GameplayCue。10完全够用了

\[ConsoleVariables]
net.MaxRPCPerNetUpdate=10

多人游戏使用会话
```
[/Script/Engine.GameEngine]      +NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="OnlineSubsystemSteam.SteamNetDriver",DriverClassNameFallback="OnlineSubsystemUtils.IpNetDriver")

[OnlineSubsystem]
DefaultPlatformService=Steam

[OnlineSubsystemSteam]
bEnabled=true
bInitServerOnClient=true
SteamDevAppId=480

[/Script/OnlineSubsystemSteam.SteamNetDriver]
NetConnectionClassName="OnlineSubsystemSteam.SteamNetConnection"
```