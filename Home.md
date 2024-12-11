This Plugin has been built with full support for implementation in both pure C++ and UE5 Blueprint projects.

To get started with TwitchIO, please follow the appropriate **Getting Started** section for your preferred implementation method:
- [Blueprints](#getting-started-blueprints)
- [Pure C++](#getting-started-pure-c)

## Getting Started: Blueprints

To get started using TwitchIO in Blueprints, create a new Blueprint Class.

Inside the Blueprint class, create a new **Create** node (`TwitchIO > State > Create`) and attach this node to the beginning of your initialization chain.  
![Creating a TwitchWrapper](./assets/getting_started.png "Creating a TwitchWrapper")  
You can now configure your Blueprint's Event Graph initialization chain. See the [Blueprint: Connections](./Blueprint-Connections) page for next steps.

## Getting Started: Pure C++

To get started using TwitchIO in pure C++, create a new C++ class using the **Tools > New C++ class...** menu option.  
In the new dialog, select the appropriate Parent class that you want to use.

> [!NOTE]
> This example uses `Actor` as a parent class.

Inside the newly created Header file, add a Shared Pointer to the `FTwitchManager` class. This example also adds an `EndPlay` method in preparation for the next steps:
```cpp
// MyTestActor.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
// vvv Add this line here, BEFORE the .generated #include vvv
#include <TwitchIO/Public/Twitch/TwitchManager.h>
#include "MyTestActor.generated.h"

UCLASS()
class AMyTestActor : public AActor
{
	GENERATED_BODY()
	
public:	
	AMyTestActor();

protected: 
	virtual void BeginPlay() override;
// vvv Only add this line here if you intend on disconnecting TwitchIO using the EndPlay event vvv
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;

// vvv Add these 2x lines here vv
private:
	TSharedPtr<TwitchIO::FTwitchManager> Twitch;
};
```

Inside the newly created Source file, initialize the Shared Pointer:
```cpp
// MyTestActor.cpp
#include "MyTestActor.h"

AMyTestActor::AMyTestActor()
{
// vvv Add this line here vvv
    Twitch = MakeShared<TwitchIO::FTwitchManager>();
}

void AMyTestActor::BeginPlay()
{
	Super::BeginPlay();
}

// vvv Add these 3x lines here if you are using the EndPlay event vvv
void AMyTestActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Super::EndPlay(EndPlayReason);
}
```

You can now configure your C++ initialization chain. See the [Pure C++: Connections](./CPP-Connections) page for next steps.
