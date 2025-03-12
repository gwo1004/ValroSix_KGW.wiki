<html>
<body>
<!--StartFragment-->

## Commit 규칙
타입 이름 | 내용
-- | --
Update| 해당 파일의 새로운 기능에 대한 커밋
Add| 없던 파일을 생성 또는 초기 세팅에 대한 커밋
Bugfix | 버그 수정에 대한 커밋
Refactor | 해당 파일의 코드 리팩토링에 대한 커밋
Fix | 코드 수정에 대한 커밋
Move | 파일 디렉토리 변경/정리에 대한 커밋
Del| 파일 또는 기능 삭제에 대한 커밋
Test | 테스트 코드 작성/수정에 대한 커밋
Gitfix | gitignore,gitattribute 수정에 대한 커밋
Comment | 해당 파일의 주석 추가시 커밋
Init | 프로젝트 생성시 커밋

## Code Convention
### [Epic Games Code Convention](https://dev.epicgames.com/documentation/ko-kr/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)
### [언리얼 컨벤션 정리](https://fkdl0048.github.io/unreal/unreal_Conventions/)
ID | 규칙
-- | --
저작권 | // Copyright Epic Games, Inc. All Rights Reserved.
C++ | PascalCase
BluePrint | Snake_Case

블루프린트 컨벤션 | 규칙
--|--
<b>#Common|--</b>
Level/Map | Map/Level
Level(Type) | Level_Type
Blueprint | BP_Name
Particle System | PS_
Widget Blueprint | WBP_
Skeletal Mesh | SK_Name
Static Mesh|SM_Name_00
Material | M_Name
Material Instance | MI_Name_Type
Texture(Diffuse/Albedo) | T_Name_D
Texture(Normal) | T_Name_N
Texture(Evil Diffuse) | T_Name_Evil_D
<b>#Animation|--</b>
Aim Offset | AO_Name
Animation Blueprint | ABP_Name
Animation Composite | AC_Name
Animation Montage | AM_Name
Blend Space | BS_Name
IK Rig | IK_Name
Control Rig | CR_Name
Skeleton | SK_Name
Physic Asset | PA_Name
Physic Material | PM_
<b>#AI|--</b>
AI Controller | AIC_Name
Behavior Tree | BT_Name
Blackboard | BB_Name
Decorator | BTDecorator_Name
Service | BTService_Name
Task | BTTask_Name
Environment Query | EQS_Name
EnvQueryContext | EQS_Name_Context
<b>#Blueprints|--</b>
Blueprint | BP_Name
Blueprint Component | BP_NameComponent
Blueprint Interface | BPI_Name
Enum | E
Structure | F
<b>#Miscellaneous|--</b>
Camera Anim | CA_Name
Data Asset | DA_Name
Data Table | DT_Name
Landscape Grass Type | LG_Name
Landscape Layer | LL_Name
MediaPlayer | MP_Name
<b>#Sounds|--</b>
Sound Attenuation | ATT_Name
Sound Concurrency | Name_SC
Sound Cue | A_Name_Cue
Sound Mix | Mix_Name
Sound Wave | A_Name
<b>#User Interface|--</b>
Font | Font_Name
Slate Brush | Brush_Name
Slate Widget Type | Style_Name
<b>#Effects|--</b>
Particle System | PS_Name
Material(PostProcess) | PP_

## Content Directory
예시 디렉토리 구조

	|-- Content
		|-- GenericShooter
			|-- Art
			|   |-- Industrial
			|   |   |-- Ambient
			|   |   |-- Machinery
			|   |   |-- Pipes
			|   |-- Nature
			|   |   |-- Ambient
			|   |   |-- Foliage
			|   |   |-- Rocks
			|   |   |-- Trees
			|   |-- Office
			|-- Characters
			|   |-- Bob
			|   |-- Common
			|   |   |-- Animations
			|   |   |-- Audio
			|   |-- Jack
			|   |-- Steve
			|   |-- Zoe
			|-- Core
			|   |-- Characters
			|   |-- Engine
			|   |-- GameModes
			|   |-- Interactables
			|   |-- Pickups
			|   |-- Weapons
			|-- Effects
			|   |-- Electrical
			|   |-- Fire
			|   |-- Weather
			|-- Maps
			|   |-- Campaign1
			|   |-- Campaign2
			|-- MaterialLibrary
			|   |-- Debug
			|   |-- Metal
			|   |-- Paint
			|   |-- Utility
			|   |-- Weathering
			|-- Placeables
			|   |-- Pickups
			|-- Weapons
				|-- Common
				|-- Pistols
				|   |-- DesertEagle
				|   |-- RocketPistol
				|-- Rifles


<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
































































































































