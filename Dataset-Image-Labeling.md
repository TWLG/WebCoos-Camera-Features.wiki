# Image Classification Labels
**OPEN IMAGES IN NEW TAB FOR BEST RESULTS/ORIGINAL PHOTO**

## **List of Labels**

* [Lens_Obstruction_1](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-1---dropletssmudgesblur-lightly-obstructing-vision)
* [Lens_Obstruction_2](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-2----excessive-waterblur-obstructing-vision)
* [Lens_Obstruction_3](https://github.com/TWLG/WebCoos-Camera-Features/wiki/Dataset-Image-Labeling#level-3-intensecomplete-obstruction-of-vision)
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
Whenever obscurities are found blocking vision of the camera or likewise on the lens.  

#### Level 1 - Droplets/smudges/blur lightly obstructing vision
<details>
<summary>Show Summary</summary>

> Vision slightly impeded (water characteristics such as a clear outline on white water still visible)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/1251d880-d3e1-4551-a856-017362623613)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/2bd70588-ecba-4d60-8f93-989639fcf9ca)
</details>

#### Level 2  - Excessive Water/blur obstructing vision
<details>
<summary>Show Summary</summary>

> Portions of visible water is obstructed or difficult to analyze
> Moderate blur but outlines on groupings of white is still achievable and recognizable.
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/552fb813-06aa-49df-a9e4-69a487148e18)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/411a851a-a252-48f0-a8f0-0ea4979af3a2)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/62a288a8-7249-42a8-a24b-4e65584991f6)
</details>

#### Level 3 Intense/Complete obstruction of vision
<details>
<summary>Show Summary</summary>

Most cases should also be labeled as heavy fog when applicable. 
Camera errors are included here
| Bad | Very bad | Camera Error |
| --- | --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/259ea9fe-c504-48d1-ae34-d0ece1e64f0c) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4a574abc-c6cf-4995-bc15-3d4de8f5d5d0) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c58bac5b-605a-4fab-beb6-a92556942b50) |

</details>




###  **Fog**

#### Fog_Low
<details>
<summary>Show Summary</summary>

>Horizon Line Obscured/Light fog over water
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/306a4727-96c4-4c89-9351-3b51f49b4b14)
</details>

#### Fog_High
<details>
<summary>Show Summary</summary>

Fog high appears frequently in very rough weather conditions, and is also mostly visible when the webcam lens is heavily obstructed. Because of the difficulty in detecting the difference between fog directly obstructing the lens and moisture obstructing the lens, there are frequent cases of Lens Obstruction levels 2 and 3 also being tagged with heavy fog.

| Fog_High | Fog_High + Obstructed Lens |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/7faa0aca-0540-411d-9007-ae90dc83e138) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/137bddc1-69ce-4db5-853c-72978437db6e) |
</details>


### Light Reflection

#### Light_Reflection_Low
<details>
<summary>Show Summary</summary>

When water reflection levels cover <= 1/3 of the screen usually on the sides. 

In cases like this, the reflection on the right is much more volatile to the camera quality. Therefore is more sensitive when labeling for light levels.
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/bf245d8d-5d65-4e38-a717-60de2bfd0e94)
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/d9fc2814-d78c-4927-8f26-f517c282ff61)

Minimum for left
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/13aa1ff9-d465-4464-bc52-ea6783bf13d8)

Average
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/a499f1d4-f7c4-4a7d-9a3a-e3c8e8ecd763)
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c531483c-9187-4c37-baf5-1f6ace191c0f)
</details>

#### Light_Reflection_High
<details>
<summary>Show Summary</summary>

In situations like this don't even bother labeling sea conditions (seriously don't).
Label sea conditions when an acceptable amount of water is visible, preferably around known common areas of action.

| Label  Sea conditions ✅ | Label Sea conditions ❌ |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/604202d5-e39c-4087-ae90-fb666688bf74) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/0465bd54-6e45-4442-84c3-d8db64a4ef39) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/db145c90-9f7c-4d37-b466-cf3ad48136a3) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/691e93ee-37da-4481-8591-ad5b9918e11c) |
| >![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4a6d64eb-c8c1-4958-b734-9a015a9448f0) | Empty |

</details>

###  **Sea_Roughness_1-4** 

#### Level 1 - Clear
<details>
<summary>Show Summary</summary>

For the accuracy of the model and to reduce false flags, incredibly light white capping is fine
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/3c6d16d3-1082-4cdc-86cf-1e4352c9449f)
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/8ab758dd-aa70-418b-8fdb-791d641dc7b4)
>![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/1d923494-6f64-4fd5-9314-79b619a84a7c)
</details>

#### Level 2 - Choppy
<details>
<summary>Show Summary</summary>

Distinct wave seperation and/or white capping
Don't label for only Waves without white capping
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/87366e8b-4658-4fec-bfbe-c87422668d77)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/fb39ab52-2149-4343-bab4-c5f951a0b0a3)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/ada3d4a0-b323-4996-a55c-5dc554781c0c)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/330263d5-1245-41a0-9281-19e02ebe0bff)
</details>

#### Level 3 - Rough
<details>
<summary>Show Summary</summary>

Wave-length white capping
Closely grouped collections of whitecaps
Light Wave Soap

| Command | Description |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/f6ded8a6-2ecf-4e4f-b5f5-28b118af9156) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/07469654-a690-4767-a257-939daffdc40c) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/fcae4ec4-00e8-45b3-b156-5c2c671b4e6e) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/57afc472-d5b8-4df0-b92b-2e928a222fd9) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/ee0c7b32-8a51-492a-9171-ee30994d257e) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/73eca3e2-aac9-4de5-a9e0-432276c8aac5) |

> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/f6ded8a6-2ecf-4e4f-b5f5-28b118af9156)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/07469654-a690-4767-a257-939daffdc40c)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/fcae4ec4-00e8-45b3-b156-5c2c671b4e6e)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/57afc472-d5b8-4df0-b92b-2e928a222fd9)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/ee0c7b32-8a51-492a-9171-ee30994d257e)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/73eca3e2-aac9-4de5-a9e0-432276c8aac5)
</details>

#### Level 4 - Intense
<details>
<summary>Show Summary</summary>

Very long/thick and frequent wave white capping 
Big Waves
Wave Soap 

| Command | Description |
| --- | --- |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c7812c17-526b-4667-865f-e00f00e58d22) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/07df8f48-879d-407c-b30f-5d9b226ef5ed) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/660e0946-2b66-43a4-98f6-dfa66f264b27) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4e9d8700-a487-40f5-a773-2f03623e3c8b) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/b65300f1-1ccd-4709-ada1-5d329df18fca) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/eff977cf-9675-4a3c-8949-1812a776196a) |
| ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/f9e59847-12e7-496b-b8ee-42e1ef461c1f) | ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/a3201f83-5fab-4548-8e64-4c0a0c1655a7) |


> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/c7812c17-526b-4667-865f-e00f00e58d22)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/07df8f48-879d-407c-b30f-5d9b226ef5ed)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/660e0946-2b66-43a4-98f6-dfa66f264b27)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/4e9d8700-a487-40f5-a773-2f03623e3c8b)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/b65300f1-1ccd-4709-ada1-5d329df18fca)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/eff977cf-9675-4a3c-8949-1812a776196a)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/f9e59847-12e7-496b-b8ee-42e1ef461c1f)
> ![image](https://github.com/TWLG/WebCoos-Camera-Features/assets/26467775/a3201f83-5fab-4548-8e64-4c0a0c1655a7)
</details>
