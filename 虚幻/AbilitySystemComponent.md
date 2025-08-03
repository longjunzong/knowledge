# 从Pawn或者Character获取

>ACharacter* Character = GetCharacter();  
>if (Character)  
>{  
>	UAbilitySystemComponent* AbilitySystemComponent = CharacterFindComponentByClass-\<UAbilitySystemComponent>();
>}

# 从`AActor`获取
如果你没有角色的引用，但有一个 `AActor` 的引用（角色通常继承自 AActor），你可以通过 `FindComponentByClass` 方法来获取 `AbilitySystemComponent`

`AActor* Actor = GetOwner();`
`if (Actor)`  
`{`  
	`UAbilitySystemComponent* AbilitySystemComponent = Actor->FindComponentByClass<UAbilitySystemComponent>();`  
`}`  

# `从 UCharacterMovementComponent` 或 `UActorComponent` 获取  
如果你在一个` UActorComponent `或 `UCharacterMovementComponent` 中，你可以通过 GetOwner() 获取到对应的 `AActor `对象，然后从中找到 `AbilitySystemComponent`。
`UActorComponent* Component = GetOwner()->FindComponentByClass<UAbilitySystemComponent>();`
`if (Component)`
`{
    `UAbilitySystemComponent* AbilitySystemComponent = Cast<UAbilitySystemComponent>(Component);`
`}`

# 获取主玩家控制器中的 `AbilitySystemComponent`  
如果你正在处理玩家角色，并且该角色绑定了 `AbilitySystemComponent`，你也可以通过主玩家控制器（`APlayerController`）获取
```c++
APlayerController* PlayerController = GetWorld()->GetFirstPlayerController();
if (PlayerController)
{
    ACharacter* PlayerCharacter = Cast<ACharacter>(PlayerController->GetPawn());
    if (PlayerCharacter)
    {
        UAbilitySystemComponent* AbilitySystemComponent = PlayerCharacter->FindComponentByClass<UAbilitySystemComponent>();
    }
}
```


