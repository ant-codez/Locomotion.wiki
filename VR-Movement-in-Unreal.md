# Implementing Movement with C++

1. Create a new **Charcater** class

The **Character** parent class is restricted to walking on the ground

![image](https://user-images.githubusercontent.com/36461851/166168711-73f76081-174f-43cb-8fe5-6ed52d6128c8.png)

2. Create a new **GameMode**:
 
![image](https://user-images.githubusercontent.com/36461851/166168893-915893b4-6e89-477e-a9fc-ddb3dcaa1159.png)

3. Set new Character as default pawn in the new GameMode.

4. Attach a camera to the Character
> Including CameraComponent
```cpp
#include "Camera/CameraComponent.h"
```
> Creating a camera variable
```cpp
UPROPERTY(VisibleAnywhere)
class UCameraComponent* Camera;
```
> Attaching the camera
```cpp
Camera = CreateDefaultSubobject<UCameraComponent>(TEXT("Camera"));
Camera->SetupAttachment(GetRootComponent());
```

## How do you know which direction you are looking?

You can use `GetForwardVector()` on a component