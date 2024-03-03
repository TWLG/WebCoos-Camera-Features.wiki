# Image Classification Labels
> [!CAUTION]
> CRITICAL PARTS OF THE IMAGES ARE NOT VISIBLE WITHOUT OPENING ORIGINAL

> [!TIP]
> **OPEN IMAGES IN NEW TAB FOR BEST RESULTS/ORIGINAL PHOTO**

## **List of Labels**

* [Lens_Obstruction_1](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-1---dropletssmudgesblur-lightly-obstructing-vision)
* [Lens_Obstruction_2](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-2----excessive-waterblur-obstructing-vision)
* [Lens_Obstruction_3](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-3-intensecomplete-obstruction-of-vision)
* [Visibility_Restricted](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#visibility_restricted)
* [Fog_Low](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#fog_low)
* [Fog_High](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#fog_low)
* [Light_Reflection_Low](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#light_reflection_low)
* [Light_Reflection_High](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#light_reflection_high)
* [Sea_Roughness_1](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-1---clear)
* [Sea_Roughness_2](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-2---choppy)
* [Sea_Roughness_3](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-3---rough)
* [Sea_Roughness_4](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-4---intense)

***
###  **Lens_Obstruction_1-3** 

#### Level 1 - Droplets/smudges/blur lightly obstructing vision

> [!NOTE]
> Vision slightly impeded (water characteristics such as a clear outline on white water should be still visible)

> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/1251d880-d3e1-4551-a856-017362623613)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/2bd70588-ecba-4d60-8f93-989639fcf9ca)

#### Level 2  - Excessive Water/blur obstructing vision

> [!NOTE]
> Portions of visible water is obstructed or difficult to analyze
Moderate blur but borders on groupings of white should be still achievable and recognizable.

> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/552fb813-06aa-49df-a9e4-69a487148e18)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/411a851a-a252-48f0-a8f0-0ea4979af3a2)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/62a288a8-7249-42a8-a24b-4e65584991f6)


#### Level 3 Intense/Complete obstruction of vision

> [!NOTE]
>Should also be labeled as heavy fog when applicable. 

| Bad | Very bad | 
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/259ea9fe-c504-48d1-ae34-d0ece1e64f0c) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4a574abc-c6cf-4995-bc15-3d4de8f5d5d0) |

### Visibility_Restricted
> [!NOTE]
> Camera errors are included here
> Is used if unable to determine accurate results. 
>Can share and is similar to data with [Lens_Obstruction_3](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-3-intensecomplete-obstruction-of-vision)

| Can't See | Can't See | Camera Error | 
| --- | --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4a574abc-c6cf-4995-bc15-3d4de8f5d5d0) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/ea7a47ca-fdf8-482f-8558-00bc9357a6ce)| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c58bac5b-605a-4fab-beb6-a92556942b50) |

###  **Fog**

#### Fog_Low
> [!NOTE]
>Horizon Line Obscured/Light fog over water

> [!TIP]
><details>
> <summary>Low VS High</summary>
> 
> | This and below is Low | This and above is High |
> | --- | --- |
> |![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/1185180a-48da-4e51-8ffa-3813d933b58a)|![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/3996f5fa-8cea-4b86-9ed2-07b9f009f24e)|

></details>


>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/306a4727-96c4-4c89-9351-3b51f49b4b14)

![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/af7eee7a-d75b-4be8-ac70-1f498084aae2)
![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/0db1b269-0131-475c-bc78-bce103982d74)


![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/1185180a-48da-4e51-8ffa-3813d933b58a)

![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/3996f5fa-8cea-4b86-9ed2-07b9f009f24e)

#### Fog_High

> [!NOTE]
> Fog high appears frequently in very rough weather conditions, and is also mostly visible when the webcam lens is heavily obstructed. Because of the difficulty in detecting the difference between fog directly obstructing the lens and moisture obstructing the lens, there are frequent cases of level 3 additionally being tagged with heavy fog.

| Fog_High | Fog_High + Obstructed Lens |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/7faa0aca-0540-411d-9007-ae90dc83e138) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/137bddc1-69ce-4db5-853c-72978437db6e) |

### Light Reflection
> [!TIP]
><details>
> <summary>Low VS High</summary>
> 
> | This and below is Low | This and above is High |
> | --- | --- |
> |![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c79805b5-caa2-42c2-9a84-7ae0fd53731f)|![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/05d08622-e8b6-438e-9000-7088da6caac1)|

> </details>

#### Light_Reflection_Low

> [!NOTE]
> For when water reflection levels cover <= 1/3 of the screen. Most cases will appear on the sides. 

|||
| --- | --- |
|![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/13aa1ff9-d465-4464-bc52-ea6783bf13d8)|![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c79805b5-caa2-42c2-9a84-7ae0fd53731f)|

> [!TIP]
>In cases like this, the reflection on the right is much more destructive to the camera quality (visible in enlarged image). Should be relatively sensitive when labeling for light levels on these areas with cases like this.

| This and below is Low | Above this amount is High |
| --- | --- |
|![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/bf245d8d-5d65-4e38-a717-60de2bfd0e94)|![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/d9fc2814-d78c-4927-8f26-f517c282ff61)|

#### Light_Reflection_High

> [!IMPORTANT]
> In most situations like this don't even bother labeling sea conditions (seriously don't).
Label sea conditions when an acceptable amount of water is visible, preferably when known common areas of action are visible.

| Label sea conditions ✅ | Label Sea conditions ❌ |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/604202d5-e39c-4087-ae90-fb666688bf74) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/0465bd54-6e45-4442-84c3-d8db64a4ef39) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/db145c90-9f7c-4d37-b466-cf3ad48136a3) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/691e93ee-37da-4481-8591-ad5b9918e11c) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4a6d64eb-c8c1-4958-b734-9a015a9448f0) | ` |

###  **Sea_Roughness_1-4** 

#### Level 1 - Clear

> [!IMPORTANT]
>For the accuracy of models and to reduce false flags, incredibly light white capping should be labeled as this

>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/3c6d16d3-1082-4cdc-86cf-1e4352c9449f)
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/8ab758dd-aa70-418b-8fdb-791d641dc7b4)
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/1d923494-6f64-4fd5-9314-79b619a84a7c)

#### Level 2 - Choppy

> [!NOTE]
> | Label Requirement Conditions | Distinct wave seperation | White capping | ` | Use Label |
> | --- | --- | --- | --- | --- |
> | Visible? | ❌ | ✅ | ` | ❌ |
> | Visible? | ✅ | ✅ | ` | ✅ |

> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/87366e8b-4658-4fec-bfbe-c87422668d77)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/fb39ab52-2149-4343-bab4-c5f951a0b0a3)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/ada3d4a0-b323-4996-a55c-5dc554781c0c)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/330263d5-1245-41a0-9281-19e02ebe0bff)

#### Level 3 - Rough

> [!NOTE]
>* Wave-length white capping
* Closely grouped collections of whitecaps
* Light Wave Soap

| | |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/f6ded8a6-2ecf-4e4f-b5f5-28b118af9156) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/07469654-a690-4767-a257-939daffdc40c) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/fcae4ec4-00e8-45b3-b156-5c2c671b4e6e) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/57afc472-d5b8-4df0-b92b-2e928a222fd9) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/ee0c7b32-8a51-492a-9171-ee30994d257e) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/73eca3e2-aac9-4de5-a9e0-432276c8aac5) |

#### Level 4 - Intense

> [!NOTE]
>* Very long/thick and frequent wave white capping 
> * Big Waves
> * Wave Soap 

| | |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c7812c17-526b-4667-865f-e00f00e58d22) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/07df8f48-879d-407c-b30f-5d9b226ef5ed) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/660e0946-2b66-43a4-98f6-dfa66f264b27) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4e9d8700-a487-40f5-a773-2f03623e3c8b) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/b65300f1-1ccd-4709-ada1-5d329df18fca) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/eff977cf-9675-4a3c-8949-1812a776196a) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/f9e59847-12e7-496b-b8ee-42e1ef461c1f) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/a3201f83-5fab-4548-8e64-4c0a0c1655a7) |