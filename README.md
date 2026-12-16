# Light Out — 게임 스크립트

**Light Out**은 9인 팀(Team_Lucy)이 2023년 3월부터 11월까지 만든 Unity 2.5D 싱글 플레이 RPG입니다.
2D 픽셀아트 캐릭터와 3D 배경을 조합했고, 저는 팀 리더이자 Unity 프로그래밍을 혼자 맡았습니다.

- 프로젝트 소개 페이지: https://frieren0205.github.io/Team_Lucy_page/
- 이 저장소에는 제가 작성한 **스크립트만** 담았습니다. 아트·사운드 등 팀원들의 결과물과 외부 에셋은 포함하지 않습니다.
- 코드는 **2023년 당시 그대로**입니다. 지금 다시 보며 아쉬운 점은 소개 페이지의 각 항목 "돌아보며"에 정리했습니다.

## 사용 기술

- Unity (URP), C#
- Input System, Cinemachine, NavMesh
- YarnSpinner (대화·컷씬 이벤트), DOTween (연출)

## 소개 페이지 항목별 코드 위치

| 소개 페이지 항목 | 주요 스크립트 |
|---|---|
| 레벨 디자이너용 카메라 화각 조절 도구 | `Scripts/Interaction_Events/CameraFOV_Interactions_Object.cs` |
| 선택지 이벤트를 통한 플레이어 강화 | `Scripts/YarnUtills/StatUpgrade.cs` |
| YarnSpinner & DOTween을 활용한 컷씬 애니메이션 | `Scripts/YarnUtills/SpriteSwitch.cs`, `Scripts/YarnUtills/ImageEnableSet.cs` |
| 몬스터 특수 공격 패턴 | `Scripts/Enemys/Enemy_Security.cs`, `Scripts/Enemys/BOSS_ENEMY.cs` |
| 계단형 맵에서의 이동 | `Scripts/Player/Player_Controll.cs` (`onSlope`, `OnSlope`) |
| 오디오 믹서 및 UI | `Scripts/Managers_Groups/SoundManager.cs` |
| 타격감 연출 | `Scripts/Player/Player_Controll.cs` (`CalculateHit`, `OnHit`), `Scripts/Enemys/Enemy_Test2.cs` (`hitroutine`), `Scripts/Enemys/BOSS_ENEMY.cs` (`ImpactShake`) |

## 폴더 구성

| 폴더 | 내용 |
|---|---|
| `Player` | 플레이어 이동·점프·전투·상호작용 |
| `Enemys` | 일반 몬스터, 중간보스(경비원), 보스의 AI와 공격 패턴 |
| `Managers_Groups` | 게임·레벨·UI·사운드 등 전역 관리 |
| `Interaction_Events` | 맵에 배치하는 상호작용·연출 오브젝트 |
| `YarnUtills` | YarnSpinner 대화에서 호출하는 커스텀 커맨드 |
| `UI_Scripts` | 체력 표시, 일시정지 등 UI |
| `InputSystem` | 플레이어 입력 설정 |
