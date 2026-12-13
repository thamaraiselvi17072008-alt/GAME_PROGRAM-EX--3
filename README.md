# GAME_PROGRAM-EX--3
EXP:2 - Change the third person character mesh and add animations
```
Name : THAMARAISELVI V
Reg no : 212225040467
Date :  29-10-2026
```
## AIM:
To replace the default third person character mesh with a custom skeletal mesh and apply new animations using an animation blueprint.

## PROCEDURE:
1. **Import New Character Mesh and Animations:**
   - In the **Content Browser**, import a new **Skeletal Mesh** along with its **Animations** (FBX files).
   - Ensure the mesh is rigged correctly (ideally to the UE4 Mannequin Skeleton or compatible with it).

2. **Replace Character Mesh:**
   - Open the **ThirdPersonCharacter Blueprint** (usually found in `ThirdPersonBP/Blueprints`).
   - Select the **Mesh** component.
   - In the **Details Panel**, change the **Skeletal Mesh** to the newly imported mesh.

3. **Set Animation Blueprint:**
   - If available, assign a matching **Animation Blueprint** in the **Details Panel** under the **Animation** section.
   - If not available, create one:
     - Right-click in the Content Browser → **Animation → Animation Blueprint**.
     - Choose the correct skeleton.
     - In the AnimGraph, set up state machines or direct animation nodes.
     - Compile and save.

4. **Preview and Test:**
   - Place the character in the level.
   - Press **Play** to test idle, walk, and run animations based on character movement.
  
## OUTPUT:

<img width="843" height="577" alt="image" src="https://github.com/user-attachments/assets/92dec2a5-1d4d-4b4f-8d67-90e5852e7ae2" />


<img width="476" height="420" alt="image" src="https://github.com/user-attachments/assets/3cd0536a-a0c6-461a-bde0-d74888062f09" />


<img width="1541" height="912" alt="image" src="https://github.com/user-attachments/assets/5633898d-b411-409b-b7b9-7f47c73295e2" />


## RESULT:

Therefore, the default Third Person is C.



