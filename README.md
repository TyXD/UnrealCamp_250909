# 🎮 [내일배움캠프 언리얼엔진] PlayerController와 Enhanced Input

> ## **학습 키워드**
>
> *   `PlayerController`: 플레이어의 입력을 받아 캐릭터에 명령을 내리는 두뇌.
> *   `Possess` & `UnPossess`: 컨트롤러가 특정 Pawn에 빙의하거나 해제하는 과정.
> *   `Enhanced Input System`: UE5의 모던하고 유연한 입력 관리 시스템.
> *   `Input Action (IA)`: '점프', '이동' 등 플레이어의 행동을 추상화한 단위.
> *   `Input Mapping Context (IMC)`: IA와 실제 키보드/마우스 입력을 연결하는 매핑 파일.
> *   `Local Player Subsystem`: 플레이어별로 IMC를 활성화/비활성화하는 관리자.

<br>

---

## **1. PlayerController 이해하기: 플레이어의 두뇌**

---

### 1️⃣ **PlayerController란?**

**PlayerController**는 게임 세상과 플레이어를 연결하는 가장 중요한 다리입니다. 

사용자가 키보드, 마우스, 게임패드를 조작하면, 그 신호를 가장 먼저 받아 해석하고, 

현재 조종 중인 캐릭터(`Pawn`)에게 "앞으로 이동!", "점프!" 와 같은 구체적인 명령을 내리는 역할을 합니다.

> **언리얼 엔진의 핵심 철학: 입력과 동작의 분리**
>
> *   **PlayerController**: "무엇을 할지" 결정 (입력 처리)
> *   **Character/Pawn**: "어떻게 할지" 실행 (실제 동작 구현)
>
> 이 구조 덕분에, 같은 캐릭터라도 AI 컨트롤러가 붙으면 AI가 조종하고,
>
> 플레이어 컨트롤러가 붙으면 사람이 조종하는 등 유연한 설계가 가능해집니다.

### 2️⃣ **PlayerController 클래스 생성 및 적용**

1.  **C++ 클래스 생성**: 언리얼 에디터의 **Tools > New C++ Class** 메뉴에서 `PlayerController`를 부모 클래스로 선택하고,
2. `MyPlayerController`와 같은 이름으로 클래스를 생성합니다.
3.  **GameMode에 등록**: 게임이 시작될 때 우리가 만든 `MyPlayerController`를 사용하도록 **GameMode**에 알려줘야 합니다.
    *   `MyGameMode.cpp` (소스 파일)
        ```cpp
        #include "MyGameMode.h"
        #include "MyCharacter.h"
        #include "MyPlayerController.h" // 생성한 PlayerController 헤더 포함
        
        AMyGameMode::AMyGameMode()
        {
            // 이 게임모드는 MyCharacter와 MyPlayerController를 기본으로 사용합니다.
            DefaultPawnClass = AMyCharacter::StaticClass();
            PlayerControllerClass = AMyPlayerController::StaticClass();
        }
        ```
4.  **블루프린트화**: C++ 클래스를 기반으로 `BP_MyPlayerController` 블루프린트를 생성하여 에디터에서 쉽게 설정을 변경할 수 있도록 준비합니다.

이제 게임을 실행하면 **World Outliner**에서 `BP_MyPlayerController`가 활성화된 것을 확인할 수 있습니다.

<br>

---

## **2. Enhanced Input System: 모던한 입력 관리**

---

언리얼 엔진 5의 **Enhanced Input System**은 기존 방식보다 훨씬 체계적이고 유연하게 입력을 관리할 수 있는 시스템입니다. 

핵심은 **'행동'** 과 **'키 매핑'** 을 분리하는 것입니다.

### 1️⃣ **Input Action (IA): 행동의 정의**

**Input Action(IA)**은 "점프", "이동", "공격"과 같이 

플레이어가 할 수 있는 **구체적인 행동 하나하나**를 추상화한 애셋입니다.

1.  **콘텐츠 브라우저**에서 **우클릭 > Input > Input Action**을 선택하여 IA 애셋을 생성합니다. (예: `IA_Move`, `IA_Jump`, `IA_Look`, `IA_Sprint`)
2.  각 IA를 열어 **Value Type**을 설정합니다. 이는 해당 행동이 어떤 종류의 값을 전달할지 결정합니다.
    *   **`Bool`**: 점프나 스프린트처럼 단순 On/Off로 구분되는 행동에 사용.
    *   **`Axis1D`**: 앞/뒤 이동처럼 단일 축(-1 ~ 1) 값을 갖는 행동에 사용.
    *   **`Axis2D`**: WASD 이동이나 마우스 시점 전환처럼 X, Y 두 축의 값을 동시에 처리하는 행동에 사용.
    *   **`Axis3D`**: 6축 자유 이동(예: 우주선)처럼 3개 축을 모두 사용하는 행동에 사용.

### 2️⃣ **Input Mapping Context (IMC): 행동과 키의 연결**

**Input Mapping Context(IMC)**는 우리가 정의한 IA(행동)들과 실제 키보드/마우스의 키를 연결해주는 **'매핑 테이블'** 역할을 합니다.

1.  **콘텐츠 브라우저**에서 **우클릭 > Input > Input Mapping Context**를 선택하여 `IMC_Default`와 같은 이름으로 IMC 애셋을 생성합니다.
2.  IMC를 열고 **Mappings** 목록에 우리가 만든 `IA_Move`, `IA_Jump` 등을 추가한 뒤, 각 행동에 키를 할당합니다.
    *   **`IA_Move`**: `W`, `A`, `S`, `D` 키를 추가하고, 각 키에 맞는 축 방향을 **Modifier**(`Negate`, `Swizzle Input Axis Values`)를 통해 설정합니다.
    *   **`IA_Jump`**: `Space Bar` 키를 할당합니다.
    *   **`IA_Look`**: `Mouse XY` 입력을 할당하고, 카메라 상하 반전이 필요하다면 Y축에 **`Negate` Modifier**를 추가합니다.
    *   **`IA_Sprint`**: `Left Shift` 키를 할당합니다.

> 이 구조 덕분에, 만약 점프 키를 바꾸고 싶다면 코드 수정 없이 `IMC_Default` 애셋에서 `Space Bar`를 다른 키로 변경하기만 하면 됩니다.

<br>

---

## **3. PlayerController에서 입력 시스템 활성화하기**

---

이제 C++ 코드를 통해 플레이어가 게임에 진입했을 때, 우리가 만든 IMC를 활성화시켜야 합니다.

### 1️⃣ **PlayerController에 변수 추가 및 블루프린트 설정**

먼저, `MyPlayerController`가 어떤 IMC와 IA들을 사용할지 알 수 있도록 C++ 변수를 추가하고 `UPROPERTY`로 노출시킵니다.

*   **`MyPlayerController.h` (헤더 파일)**
    ```cpp
    // ... 전방 선언 ...
    UCLASS()
    class MYPROJECT_API AMyPlayerController : public APlayerController
    {
    	GENERATED_BODY()
    
    protected:
    	// 에디터에서 설정할 IMC 애셋
    	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category="Input")
    	TObjectPtr<UInputMappingContext> InputMappingContext;
    
    	// 에디터에서 설정할 IA 애셋들
    	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category="Input")
    	TObjectPtr<UInputAction> MoveAction;
    
    	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category="Input")
    	TObjectPtr<UInputAction> JumpAction;
    
        // ... (LookAction, SprintAction 등도 동일하게 추가) ...
    
    	virtual void BeginPlay() override;
    };
    ```

빌드 후, `BP_MyPlayerController` 블루프린트를 열어 **Class Defaults**에서 

방금 노출시킨 변수들에 우리가 만든 `IMC_Default`, `IA_Move` 등의 애셋을 각각 할당해줍니다.

### 2️⃣ **BeginPlay에서 IMC 활성화**

`PlayerController`의 `BeginPlay()` 함수는 컨트롤러가 월드에 생성된 직후 호출됩니다. 

이 시점에서 IMC를 활성화하는 코드를 작성합니다.

*   **`MyPlayerController.cpp` (소스 파일)**
    ```cpp
    #include "MyPlayerController.h"
    #include "EnhancedInputSubsystems.h" // Enhanced Input 사용에 필수
    #include "EnhancedInputComponent.h"
    
    void AMyPlayerController::BeginPlay()
    {
    	Super::BeginPlay();
    
    	// Enhanced Input Local Player Subsystem을 가져옵니다.
    	if (UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer()))
    	{
    		// 이전에 설정된 매핑을 모두 지우고 시작하는 것이 안전합니다.
    		Subsystem->ClearAllMappings();
    
    		// 블루프린트에서 할당한 IMC를 이 플레이어에게 적용합니다.
    		Subsystem->AddMappingContext(InputMappingContext, 0);
    	}
    }
    ```


>
> `Subsystem->AddMappingContext()` 함수는 여러 IMC를 스택처럼 쌓을 수 있게 해줍니다. 예를 들어, 평상시에는 `IMC_Default`를 사용하다가,
>
> 인벤토리 창을 열면 그 위에 `IMC_UI`를 추가(`Priority` 값을 더 높게 설정)하여 UI 조작 입력을 우선적으로 처리하게 만들 수 있습니다.

이 과정을 통해 플레이어의 입력 처리를 위한 모든 준비가 끝났습니다. 

---

#언리얼엔진 #PlayerController #EnhancedInput #내일배움캠프
