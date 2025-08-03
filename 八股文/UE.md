[UE4/5 开发面试题：Unreal - 知乎](https://zhuanlan.zhihu.com/p/579078025)
## 属性复制
默认情况下，每个复制的属性仅在它发生更改时复制。未发生更改的属性不会复制。
#### 在UE4中，Actor的EndPlay事件在哪些时候会调用
当当前关卡（Level）被卸载或游戏退出时，所有 Actor 的 EndPlay 都会被调用。

调用 AActor::Destroy() 时，Actor 会被销毁，并触发 EndPlay。

Actor 所属的 World 被销毁时.例如，服务器关闭或者 UWorld::DestroyWorld() 被调用。

关卡变化时：当 UGameplayStatics::OpenLevel() 或 UGameInstance::StartGameInstance() 被调用，导致新的关卡加载时，旧关卡中的 Actor 会被销毁，触发 EndPlay。

Actor 被移除出 World 时：例如，Actor 由于生命周期管理规则被移除（如 Seamless Travel 场景迁移）。

Play In Editor（PIE）结束时：在编辑器模式下，运行 Play 并停止游戏时，EndPlay 事件会被触发。

#### BlueprintImplementableEvent和BlueprintNativeEvent之间有什么区别
BlueprintImplementableEvent用于 **纯蓝图实现** 的事件，C++ 中不允许提供默认实现。但可以调用。调用时调用蓝图实现版，若蓝图未实现，则不会产生任何效果

BlueprintNativeEvent用于 既可以在 C++ 也可以在蓝图中实现 的事件。C++ 必须要提供默认实现，并且实现时要添加_Implementation，而蓝图可以选择性地覆盖它。
- 在 C++ 中调用 `BlueprintNativeEvent` 时，若调用不带_Implementation版本的，则调用蓝图里实现的，也可以调用带_Implementation版本的强制调用c++版本

#### BlurprintPure在什么时候使用
什么是 BlueprintPure？
不会修改对象的状态（即 不能改变成员变量）。
没有副作用（即 不会影响游戏世界）。
在蓝图中表现为"纯"函数，不需要执行引线（Exec Pin）

适合用于：
获取 Actor 或组件的状态（如 GetHealth()、GetAmmoCount()）。
数学计算（如 CalculateDistance()）。
转换数据（如 VectorToString()）。
不影响游戏状态的查询方法（如 IsPlayerAlive()）。

#### UE4对UStruct的内存会自动管理吗
在 **Unreal Engine 4 (UE4)** 中，`UStruct` 的内存管理 **取决于它的使用方式**。不同于 `UObject`，`UStruct` **本身不会被 UE4 的垃圾回收系统（GC）自动管理**，但其内部成员变量如果是 `UObject*` 指针，则仍然受 UE4 的 GC 影响。

**栈上分配 (`stack allocation`)**
- 如果 `UStruct` 作为普通变量（如局部变量、成员变量），它会和普通 C++ 结构体一样，**在栈或类的内存中存储，不受 UE4 GC 影响**。

如果 `UStruct` 作为 `UObject` 的 `UPROPERTY` 成员变量，UE4 会自动管理它的生命周期 **（但仅限 `UPROPERTY` 标记的成员）**。

**作为 `TArray<FMyStruct>`、`TMap<FKey, FMyStruct>` 等容器元素**
- `UStruct` 作为容器元素时，容器负责管理它的内存
- 
**`USTRUCT` 本身不会被 GC 自动回收**，它不像 `UObject` 那样受 UE4 GC 追踪。
- **但 `USTRUCT` 内部如果有 `UObject*` 成员，并且使用 `UPROPERTY()` 标记，那么它们仍然受 GC 影响**。

#### 在客户端是否可以获取到AIController
- **AIController 仅在服务器上存在**，它 **不会在客户端上自动创建或复制**。
- 服务器负责管理 AI，并将 AI 的动作 **同步** 到客户端，但客户端 **不会拥有 AIController** 的实例。

#### 客户端能执行RPC的对象
(1) `AActor`（并且 `bReplicates = true`）
(2) `UActorComponent`（并且 `bReplicates = true`，且依附于一个 `bReplicates=true` 的 `AActor`）
(3) `APlayerController`（客户端拥有）**
- **每个客户端都“拥有”它自己的 `APlayerController`**，所以可以直接调用 `Server RPC`。
(4) `APawn` 或 `ACharacter`或playerstate 。这些通常被controller控制，所以根据拥有链，它们也被客户端拥有

#### 在UE4的头文件中经常出现的*.generated.h是什么？
\*.generated.h 是由 Unreal Header Tool（UHT）自动生成的文件，它负责支持 反射系统（Reflection System）、网络复制（Replication） 和 蓝图（Blueprint） 相关的功能。

必须放在头文件的最后, \*.generated.h 依赖前面所有的 \#include，确保 UCLASS()、USTRUCT() 等声明已解析。

#### 对一个Actor调用AIMoveTo失败了，其可能原因是什么
1. AIController 不存在
2. AIController 未设置 `bCanMove`
3. 目标点无效.AIMoveTo 需要一个 有效的目标位置或 Actor，如果目标位置无效，AI 无法移动。
4. `AIMoveTo` 依赖 **NavMesh**（导航网格），如果没有正确放置 `NavMeshBoundsVolume`，AI **无法寻路**。

#### 说一说事件，宏，函数的区别
事件适合异步操作，函数适合同步操作
事件无法继承和重写，函数可以
![[Pasted image 20250302144329.png]]
#### Blueprintable和BlueprintType的意义
- `Blueprintable` 是一个宏，主要用于 **类（Class）**。它标记了一个 C++ 类允许被 **蓝图继承**，或者在 **蓝图中创建该类的实例**。它通常用于标记 **`UCLASS()`**，以允许该类在 **蓝图编辑器** 中作为父类使用，或者可以在蓝图中使用`Spawn Actor From Class`创建实例。

- `BlueprintType` 是一个宏，通常用于 **结构体（Struct）** 、 **枚举（Enum）** 或接口。它允许这些类型 **在蓝图中使用**，使得它们可以作为变量类型或者函数参数/返回值传递给蓝图。
- 通过 `BlueprintType`，你可以把 C++ 的结构体或枚举暴露给蓝图，使得这些类型能在蓝图中访问、创建、修改。

#### 客户端上面对一个Actor中的RPC事件调用失败，可能原因是什么
**actor的breplicates没开或没有与任何playercontroller相关**

**RPC 方法未正确定义**: 在 **C++ 代码中**，RPC 方法需要使用 `UFUNCTION` 宏来声明，并指定 `Server` 或 `Client` 属性。如果 RPC 方法没有正确使用这些宏定义，它将无法正确执行。

**网络延迟和带宽问题**: 在 **网络延迟较高** 或 **带宽限制** 的情况下，RPC 请求可能因为超时而失败。RPC 调用可能会因为延迟过长或服务器无法及时响应而被丢弃。

验证失败：如果使用了 `WithValidation` 关键字，必须实现 **验证函数**（`Validate`）。如果没有正确实现验证函数，或者验证失败，RPC 调用将被拒绝。

#### UE4中的RPC事件有哪些
UE4 中常见的 **RPC 类型** 包括：
1. **Server RPC（服务器端 RPC）**
2. **Client RPC（客户端 RPC）**
3. **Multicast RPC（多播 RPC）**
这些 RPC 类型可以通过 `UFUNCTION()` 宏来声明，宏的不同配置决定了函数的网络通信类型

#### 四元数相对于欧拉角的优点
 1. **避免万向锁（Gimbal Lock）**
- **欧拉角**的一个主要缺点是 **万向锁**，即在某些旋转组合下，欧拉角的某些轴（通常是俯仰轴）会对其他轴的旋转产生限制，使得旋转无法进行自由变换。这种情况通常发生在 **俯仰角（Pitch）达到±90度时**，这时会丧失对俯仰轴以外的旋转控制。
- **四元数**通过避免这种特殊的旋转轴限制，可以避免万向锁，保持旋转自由度，尤其适用于需要进行连续旋转的场景，比如摄像机控制、物体旋转等。

 2. **旋转计算更高效**
- 四元数的旋转计算通常比欧拉角更加高效。使用四元数进行旋转时，可以通过简单的乘法进行计算，而欧拉角的旋转需要三次三维矩阵运算，运算量较大，特别是当旋转顺序发生变化时，欧拉角的计算会更加复杂。
- 四元数在游戏引擎和物理模拟中尤为重要，因为它们可以更快速地计算物体的旋转状态。

#### UE4中的字符串有哪些
 **FString**
- **描述**：`FString` 是 UE4 中最常用的字符串类，主要用于处理 **动态** 字符串。它支持大部分常见的字符串操作，如拼接、比较、格式化等。
- **特性**：
    - 动态内存分配，能够自动扩展。
    - 支持 Unicode 字符，可以存储多语言文本。

 **FName**
- **描述**：`FName` 是一个 **轻量级的** 字符串类型，专门用于处理较短、频繁使用的字符串，通常用于标识符、标签等。不区分大小写。它通过哈希值和索引来优化性能，适合用作唯一标识符。
- **特性**：
    - 在内存中存储的是哈希值而非完整的字符数据，这使得 `FName` 在比较和存储时更高效。
    - 不支持像 `FString` 那样的文本修改，通常只能用于标识和查找。

 **FText**
- **描述**：`FText` 是用于处理本地化文本的类型，适用于需要支持 **多语言** 的游戏或应用。与 `FString` 不同，`FText` 支持国际化（i18n）和本地化（l10n），并且它在编译时会进行本地化处理。它也不能修改文本内容
- **特性**：
    - 适合用于显示给玩家的文本，例如 UI、对话框等。
    - 支持本地化，可以在不同语言环境下提供不同的文本内容。
    - 不像 `FString` 那样直接修改内容，主要通过本地化字符串的表来处理文本。

#### 获取和释放角色如何操作
通过Aplayercontroller 或 AController获取
```c++
APlayerController* PlayerController = UGameplayStatics::GetPlayerController(GetWorld(), 0); // 获取第一个玩家控制器
ACharacter* PlayerCharacter = PlayerController ? PlayerController->GetCharacter() : nullptr;

//或者
AController* Controller = GetController(); // 获取当前控制器（玩家或AI） 
APawn* ControlledPawn = Controller ? Controller->GetPawn() : nullptr; 
if (ControlledPawn) 
{ 
	ACharacter* Character = Cast<ACharacter>(ControlledPawn); 
	if (Character) { 
	// 执行对 Character 的操作 
	}
}
```

通过 `ACharacter` 类来获取场景中的所有角色，可以使用 `UGameplayStatics::GetAllActorsOfClass` 获取所有的 `ACharacter` 对象
`UGameplayStatics::GetAllActorsOfClass(GetWorld(), ACharacter::StaticClass(), FoundActors);`

#### UE4服务器的默认监听端口是哪一个？采用的是UDP还是TCP协议
**默认端口**：UE4 中的 **默认服务器监听端口** 是 **7777**
UE4 使用 **TCP** 和 **UDP** 协议，但通常在多人游戏中，**UDP** 协议被优先用于游戏数据传输，因为 UDP 相较于 TCP 具有更低的延迟和更高的性能，尤其是在需要实时更新数据（如位置信息、动作、状态等）时。
**TCP** 协议通常用于需要保证可靠性的数据交换，如登录、服务器连接验证和其他重要信息的传输。

#### UFUNCTION，UPROPERTY等宏的作用是什么
`UFUNCTION`、`UPROPERTY` 等宏用于为 C++ 类提供 **反射系统支持**，它们允许引擎在运行时访问和操作 C++ 类的成员，并使这些成员可以在 **蓝图 (Blueprint)**、**编辑器** 和 **网络** 等环境中使用。

#### 如何设置Actor的同步间隔？
UE4 默认会根据网络带宽和其他因素自动决定 Actor 的同步频率。如果你想要精确控制 Actor 的同步间隔，可以通过调整 **Actor** 的 `NetUpdateFrequency` 来设置，`NetUpdateFrequency`只是尝试，但不保证一定是更新那个数字。

如果希望在特定距离内进行同步更新，可以使用 **`NetCullDistanceSquared`** 来调整同步的范围。当 Actor 距离客户端过远时，UE4 会自动停止同步该 Actor，减少网络带宽的消耗。

#### 连接服务器的命令是什么，如何 传递参数
- **`?listen`**：如果是主机客户端，它允许本地作为服务器运行，即创建一个监听服务器。
- **`?game=<GameName>`**：指定游戏模式，通常用于传递自定义游戏模式（如果你有自定义的游戏规则或模式，可以通过该参数传递）。
- **`?log`**：将服务器日志输出到控制台。
- `?Map=<MapName>`：指定要加载的地图名称。
- `?player=<PlayerName>`：指定玩家名称。
open 192.168.1.100:7777?Map=MyMap?listen?game=MyCustomGameMode?player=Player1

#### 为什么需要TWeakPtr
1. 避免循环引用
2. 防止内存泄漏TWeakPtr 不会增加引用计数，因此它不会阻止对象的销毁。当对象销毁时，TWeakPtr 会自动变为 空（nullptr），并且不再引用已销毁的对象。

#### 如果要在游戏的开始和结束执行某些操作，可以在UE4哪儿处理
游戏开始时，通常需要执行一些初始化操作，如设置玩家控制、初始化游戏数据、加载关卡等。
以下是几种常见的处理方法：**AGameMode 或 AGameState**
- **`AGameMode`** 是管理游戏规则的类，通常用来处理游戏开始时的操作。在它的beginplay中搞
- **`AGameState`** 是一个专门用于在网络游戏中同步游戏状态的类，也可以在游戏开始时执行一些初始化操作。在它的beginplay中搞
- **在 GameInstance 中**：`UGameInstance` 是整个游戏生命周期内的一个单例类，它在游戏开始时初始化。写个类继承gameinstance，然后在他的init函数里搞

游戏结束时
当游戏结束时，通常需要清理资源、显示游戏结果、保存进度等
在 **AGameMode** 中的OnMatchStateChanged中处理
在 **`GameInstance`** 的 **`Shutdown`** 方法中执行清理操作。
在**Level Blueprint** 中的 **BeginPlay** 和 **EndPlay** 事件中执行操作

#### 若要C++中的属性暴露给蓝图，如何操作
使用 `UPROPERTY` 宏
![[Pasted image 20250302155043.png]]
#### 在C++中为对象设置默认值有哪些方法
在构造函数中设置默认值

对于通过 `UPROPERTY` 宏暴露的属性，你可以在声明属性时直接为其指定默认值。对于基本类型的属性，这通常会在 `.h` 文件中完成。

使用editdefaultsonly，在蓝图中设

在 `BeginPlay` 中设置默认值（针对动态初始化）

#### 对根组件设置Scale会有问题吗？
**影响所有子组件的缩放**
根组件是 Actor 的顶级组件，所有其他子组件都相对于根组件进行定位、旋转和缩放。因此，修改根组件的 **`Scale`** 将会影响到所有子组件的 **缩放**。这意味着，如果你对根组件设置了一个 **`Scale`**，所有的子组件的大小和比例也会相应地调整。

修改根组件的缩放可能会影响 **碰撞体积**。如果缩放比例过大或过小，可能会导致碰撞检测出现不一致的情况，影响角色或物体与其他物体的交互。

#### Montage是什么
**Montage**（动画蒙太奇）是一种用于控制和管理动画的系统，主要用于 **Skeletal Mesh**（骨骼网格）的动画。蒙太奇让你能够组合、混合和控制多个动画片段，并通过 **Blueprint** 或 **C++** 精确地控制它们的播放顺序、时机和过渡

蒙太奇主要由以下几个部分组成：
- **动画片段（Animation Sections）**：这些是蒙太奇中的不同动画片段。例如，一次攻击动作可能包含多个部分（准备动作、攻击动作、后摇动作等），每个部分都可以作为一个独立的动画片段。
- **槽（Slot）**：每个蒙太奇都包含一个或多个动画槽。动画槽定义了动画的具体播放位置，并且允许你将不同的动画片段播放到不同的槽上。例如，角色的上半身和下半身可以有不同的动画。
- **蒙太奇通知（Montage Notifies）**：这些通知可以插入到蒙太奇的特定时刻。当动画播放到特定的时间点时，你可以触发特定的事件。例如，攻击动画可以在动画的某个时刻触发伤害判定。

#### 蒙太奇的槽是什么（自己不懂）
在 Unreal Engine 4 (UE4) 中，**Montage Slot**（蒙太奇槽）是动画蒙太奇（Animation Montage）中的一个重要概念，它决定了 **动画片段（Animation Sections）** 播放的位置或层级。每个 **蒙太奇槽** 可以包含多个 **动画片段**，这些片段可以独立播放或相互混合。槽为多个动画的混合和控制提供了灵活性，尤其是在涉及角色的不同身体部分时，像是上半身和下半身的动画可以在不同的槽中播放，从而让你在不干扰其他部分动画的情况下控制某一部分动画。

 1. **Slot的基本概念**

一个 **蒙太奇槽** 就像是一个播放管道，动画片段会被放入槽中进行播放。槽的作用是定义哪些动画会被应用于角色的哪个部分。蒙太奇槽允许你对角色的不同身体部位（例如，头部、上半身、下半身等）进行单独的动画控制和混合。

- **一个槽对应一个身体部位**：例如，角色的上半身和下半身可以使用不同的蒙太奇槽来播放动画。你可以让上半身播放攻击动画，而下半身播放走路动画，这样可以实现自然的动画混合。
- **混合动画**：你可以将多个动画片段混合在同一个槽内，系统会根据定义的规则来混合和过渡这些动画。

1. **常见的蒙太奇槽类型**
- **Default Slot**：每个蒙太奇都有一个 **默认槽**（`Default Slot`），它是 **自动创建的**，用于播放蒙太奇中的大部分动画。通常情况下，角色的主要动画会被放置在这个槽中，例如站立、行走、跑步、跳跃等。
- **Custom Slots**：你可以根据需要创建 **自定义槽**，例如你可以创建 **上半身槽** 和 **下半身槽** 来分别控制角色的上半身和下半身的动画播放。

 1. **蒙太奇槽的作用**
- **分离不同的身体部位动画**：通过使用多个槽，你可以在不同的身体部位播放不同的动画，而不必担心它们之间的干扰。例如，角色可以在播放攻击动画时，继续播放下半身的行走动画，这样就可以实现在行走时攻击。
- **动画的过渡和混合**：槽允许你对多个动画进行过渡和混合。例如，角色的上半身和下半身可以在不同的蒙太奇槽中播放不同的动画，这样你可以更加自然地过渡不同的动作，避免它们之间的冲突。
- **控制动画的播放顺序**：你可以通过在槽中按顺序排列动画片段，控制它们的播放顺序。例如，可以在一个槽中播放攻击动画的多个部分（准备、攻击、结束等），并定义它们之间的播放时机。
- 
1. **如何使用蒙太奇槽**
在编辑 **Animation Montage** 时，你可以定义多个槽，并将不同的动画片段分配到这些槽中。这样，你就能够对每个槽内的动画进行精细的控制。例如：

- 打开蒙太奇资源并在其编辑器中，你可以在 **`Slot`** 选项卡中看到所有槽。
- 将不同的动画片段拖动到适当的槽中。
- 对每个槽应用 **动画混合规则** 或 **播放顺序**。

#### 如何销毁AIController
**直接销毁 AIController 对象** 如果你想销毁 **AIController** 对象，可以调用 **`Destroy()`** 方法，销毁它所控制的角色。你可以通过 `AIController` 的引用来销毁它。

确保在销毁控制器之前将其与角色的控制关系解除。如行为树

**从角色中移除控制器** 如果你只是想停止某个角色的控制并让其失去对该角色的控制（而不是完全销毁控制器），你可以使用 **`UnPossess()`** 方法来移除控制器对角色的控制。
```c++
AAIController* AIController = GetController<AAIController>();
if (AIController)
{
    AIController->UnPossess();  // 让 AIController 不再控制这个角色
}

```

#### 帧同步
帧同步（Frame Lockstep）是一种**保证多人游戏在同一时间步执行相同操作**的技术，主要用于 **RTS（即时战略）、格斗、MOBA 等游戏**，以确保所有玩家的游戏状态在不同客户端保持一致。UE4 默认采用的是**状态同步（State Replication）+ 服务器权威（Server Authority）**的模式，但如果你想实现**帧同步**，通常需要额外的开发。

UE4 自带的网络同步主要基于 **状态同步（State Replication）**：
1. **服务器权威（Server Authority）**：所有游戏逻辑由服务器决定，客户端只能发送输入和请求操作。
2. **属性复制（Replication）**：服务器同步 Actor 变量到客户端，保持状态一致。
3. **远程过程调用（RPC）**：客户端向服务器发送操作请求，服务器执行后同步给其他客户端。

改进关键点在于：
- **输入同步（Input Sync）**
    - 客户端只发送玩家的 **输入数据（如移动、攻击、技能等）** 到服务器。
    - 服务器收集所有客户端的输入，在同一个帧统一广播给所有玩家。
    - 客户端接收到所有玩家输入后，在本地模拟计算，确保所有玩家计算出的游戏状态一致。
- **确定性（Determinism）**
    - **游戏逻辑必须是完全确定性的**，保证在相同初始状态、相同输入下，所有客户端都能得出相同的结果。
    - 
**帧锁步（Lockstep）**
- 服务器作为裁判，收集所有客户端的输入，统一广播。
- 所有客户端必须等到所有玩家的输入都到达后，才执行计算（防止状态不同步）。
- 使用 **“输入缓存”** 机制处理网络延迟：
    - 若某一帧缺失了某个玩家的输入，则客户端等待一小段时间，若仍然未收到，则使用 **输入预测** 或 **默认输入**（如“上帧输入”）继续执行。
    
**回滚（Rollback）机制**
- 由于网络波动，客户端可能会丢失某些输入，因此需要回滚：
    - **本地先执行预测**（例如玩家 A 在第 10 帧按下跳跃键，客户端可以立即预测角色起跳）。
    - 当服务器返回第 10 帧的输入时，如果结果不同，则**回滚到第 10 帧，重新计算**后再执行后续帧。

#### 根组件
蓝图中创建的Actor 默认有DefaultSceneRoot组件。创建3个静态网格体，编译后**第一个网格体成为了根组件，后面的网格体默认附加到根组件上**，因为只能有一个根组件。

附加组件的方法分别是 SetupAttachment 和 AttachToComponent
SetupAttachment：- 通常在构造函数中、以及处理尚未注册的组件时调用。
AttachToComponent：- 立即将场景组件附加到另一个组件，通常在游戏进行中调用。允许Actor彼此之间进行附加，方法是将一个Actor的根组件附加到属于另一个Actor的组件。

一个纯C++的AActor类, 可以没有根组件
==具有Transform的Actor组件== 称为 **场景组件(SceneComponents)**，因此场景组件可以相对其附着的Actor有相对位移、旋转或者缩放

可以渲染的Actor组件 称为 **PrimitiveComponents**。是包含或生成某种几何图形的场景组件。比如：胶囊组件(CapsuleComponent)、静态网格体(StaticMeshComponent)和骨骼网格体(SkeletalMeshComponent)。胶囊组件生成用于碰撞检测的几何图形，但不会在游戏中显示；而网格体组件包含预构建的几何体（模型），这些几何体会被渲染，也可用于碰撞检测

具有复杂动画和运动的对象通常采用骨骼网格体。它通常和骨骼绑定，带有蒙皮。而静态网格体则没有这些功能，只能进行简单的位移和缩放

#### UE4中为什么大多数类都要继承自UObject类
`UObject` 是 Unreal 的核心基类，它提供了对 UE4 反射系统的支持，包括：
- **运行时类型识别（RTTI）**：可以在运行时检查类的类型（`IsA()`、`GetClass()`）。
- **序列化（Serialization）**：用于存储和加载对象的状态，支持存档（Save/Load）。

**垃圾回收（GC）**
UE4 使用自己的垃圾回收系统，所有继承自 `UObject` 的对象都可以由 UE4 追踪，避免手动管理内存：

 **蓝图（Blueprint）支持**
`UObject` 允许类被 UE4 的蓝图（Blueprint）系统使用：
- 继承 `UObject` 的类可以声明 `UCLASS()`，从而在蓝图中可见。
- 通过 `UFUNCTION()`，可以让 C++ 代码中的函数暴露给蓝图。

 **对象生命周期管理**
- `UObject` 允许使用 `CreateDefaultSubobject()` 和 `NewObject<T>()` 进行安全的对象创建，避免手动 `new` 和 `delete`。
- 支持 `BeginDestroy()`、`PostInitProperties()` 等生命周期函数，方便对象初始化和清理。

#### uobject封装了哪些常用方法
 **1. 对象创建 & 生命周期**
 `NewObject<T>(Outer, Class, Name, Flags)`
- **作用**：创建一个 `UObject` 实例。
- **示例**：
    `UMyObject* MyObject = NewObject<UMyObject>(this, UMyObject::StaticClass());`

`CreateDefaultSubobject<T>(Name)`
- **作用**：用于在 `AActor` 或 `UActorComponent` 之类的类中创建子对象（组件）。
- **示例**：
    `MyComponent = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MyMeshComponent"));`
    
 `GetOuter()`
- **作用**：获取当前对象的 "外部对象"（通常是创建它的对象，拥有它的对象）。
- **示例**：
    `UObject* Outer = MyObject->GetOuter();`
    
 `GetWorld()`
- **作用**：获取当前 `UObject` 所属的 `UWorld`，用于访问世界信息（如 `AActor`、`UGameInstance`）。
    `UWorld* World = GetWorld();`
    
 2.**反射系统**
 `GetClass()`
- **作用**：在**运行时**获取对象的 `UClass`，可以用于运行时类型检查。返回的时该类的实际类型
- **示例**：
    `if (MyObject->GetClass()->IsChildOf(UMyBaseClass::StaticClass())) {     // 该对象是 UMyBaseClass 或其子类 }`
    
 `IsA(UClass*)`

- **作用**：检查当前对象是否是某个类（或者是其子类）的实例。
- **示例**：
    `if (MyObject->IsA(UMyClass::StaticClass())) {     UE_LOG(LogTemp, Log, TEXT("This is an instance of UMyClass or its subclass")); }`
    
 `StaticClass()`
- **作用**：在**编译时**获取类的 `UClass`，用于类型检查或对象创建。它通过类名调用，不涉及任何对象实例
- **示例**：
    `UClass* MyClass = UMyObject::StaticClass();`

#### 在c++中如何调用UE4中的蓝图函数，蓝图中如何调用c++函数
要在 C++ 中调用蓝图定义的函数，需要：
1. **在 C++ 代码中定义一个  BlueprintImplementableEvent 的函数，在蓝图中实现该函数，然后在 C++ 代码中调用这个蓝图实现的函数**


蓝图调用 C++ 函数的方式有多种：
**方法 1**：使用 BlueprintCallable 或`BlueprintPure`
如上所示，C++ 函数 加上 BlueprintCallable，就可以在蓝图中使用

**方法2** 对于一些虚幻仅暴露给c++的接口，使用自定义 的c++函数包装一下。

 **方法 3：事件委托**
可以使用 `DECLARE_DYNAMIC_MULTICAST_DELEGATE` 在蓝图中 **广播事件**，蓝图可以绑定到这个委托。注意，那个委托需要加BlueprintAssignable的uproperty

#### 唯一的对象
![[Pasted image 20250303173423.png]]

#### UE4中使用组件时为什么需要注册，组件的生命周期是什么样的
- **让引擎管理组件**
    - 只有注册的组件，UE4 才会在合适的时机调用它们的 `Tick()`、`BeginPlay()` 等生命周期函数。
    - 例如，一个 `USceneComponent` 需要注册后，才能被纳入 **场景管理**，并正确参与 **变换（Transform）更新** 以及 **物理模拟**。
- **确保组件被正确初始化**
    - `RegisterComponent()` 触发 `OnRegister()` 回调，在这个阶段，组件可以执行额外的初始化逻辑，如绑定事件、分配资源等。
- **让组件能正确参与游戏逻辑和渲染**
    - 例如，一个 `UStaticMeshComponent` 需要注册后，才能让 `RenderThread` 识别它，并将它渲染到屏幕上。

 **什么时候需要手动注册？**
1. **如果组件是** `NewObject<UActorComponent>()` **创建**，但如果是`CreateDefaultSubobject` 创建的组件不需要手动注册。

## GAS网络
- **GAS组件网络模式必须是Mixed或Full，才会完整地同步GE**
- 在_AbilitySystemComponent.h_中有**EGameplayEffectReplicationMode**的定义，可以通过**UAbilitySystemComponent**::_SetReplicationMode_函数设置组件实例的网络模式。
```c++
/** Only replicate minimal gameplay effect info. Note: this does not work for Owned AbilitySystemComponents (Use Mixed instead). */
Minimal,
/** Only replicate minimal gameplay effect info to simulated proxies but full info to owners and autonomous proxies */
Mixed,
/** Replicate full gameplay info to all */
Full,
```

网络模式：standalone dedicated-server listen-server client
![[Pasted image 20250316164805.png]]

