---
title: "바이브코딩 게임 개발: Three.js vs Blockbench 비교"
excerpt: "AI에게 코드로 3D 게임을 만들게 할 때, 캐릭터·오브젝트를 Three.js 코드로 직접 생성하는 방식과 Blockbench로 모델링한 glTF 에셋을 불러오는 방식을 개발 흐름과 성능 관점에서 비교합니다."
categories:
    - AI
    - Development
tags:
    - threejs
    - blockbench
    - vibe-coding
    - game-dev
    - webgl
    - gltf
    - performance
last_modified_at: 2026-12-09T12:00:00+09:00
toc: true
toc_sticky: true
---

Claude Code나 Antigravity 같은 AI 에이전트로 **바이브코딩(Vibe Coding)** 을 하면서 웹 3D 게임을 만들다 보면 곧 이런 고민이 생깁니다.

> "캐릭터를 AI한테 Three.js 코드로 그려 달라고 할까, 아니면 Blockbench로 모델을 만들어서 불러올까?"

이 글에서는 두 방식을 **개발 흐름**과 **성능 관점**에서 비교합니다.

---

## 1. 먼저 짚고 갈 점: 둘은 같은 층위의 도구가 아니다

| | **Three.js** | **Blockbench** |
|---|---|---|
| 정체 | WebGL 기반 3D **렌더링 라이브러리** (JavaScript) | 로우폴리·복셀 스타일 **3D 모델 에디터** (데스크톱/웹 앱) |
| 하는 일 | 씬·카메라·조명·렌더링·게임 루프 실행 | 큐브(Cuboid) 기반 모델링, 픽셀 텍스처 페인팅, 애니메이션 제작 |
| 결과물 | 브라우저에서 실행되는 게임 자체 | `.bbmodel`, `.gltf/.glb`, `.obj` 같은 **에셋 파일** |
| 게임 실행 | 가능 | 불가능 (게임 엔진이 아님) |

Blockbench는 게임을 **실행**하지 못합니다. 그래서 "Blockbench로 게임을 만든다"는 말은 결국 **Blockbench로 만든 모델을 glTF로 내보내고, Three.js(또는 Babylon.js·Godot 같은 엔진)에서 불러와 실행한다**는 뜻입니다.

이 글에서 비교하는 두 방식은 다음과 같습니다.

- **A. Three.js 코드 생성 방식**: AI가 `BoxGeometry`, `MeshStandardMaterial` 같은 코드를 직접 작성해 캐릭터를 조립
- **B. Blockbench 에셋 방식**: Blockbench에서 모델링한 뒤 `.glb`로 내보내고, Three.js `GLTFLoader`로 불러와 사용

---

## 2. 바이브코딩 관점에서 비교

### A. Three.js 코드 생성 방식

AI에게 "블록 캐릭터 만들어 줘"라고 하면 보통 아래와 같은 코드가 나옵니다.

```javascript
function createCharacter() {
  const group = new THREE.Group();
  const head = new THREE.Mesh(
    new THREE.BoxGeometry(0.5, 0.5, 0.5),
    new THREE.MeshStandardMaterial({ color: 0xf2c19b })
  );
  head.position.y = 1.75;
  group.add(head);
  // 몸통, 팔, 다리도 같은 방식으로 반복...
  return group;
}
```

**장점**
- 모든 것이 텍스트(코드)이므로 **AI가 처음부터 끝까지 혼자 만들고 고칠 수 있습니다.** 프롬프트 한 줄로 "팔을 더 길게", "모자 추가"가 바로 반영됩니다.
- 별도 툴 설치, 파일 내보내기, 에셋 경로 관리가 필요 없습니다.
- 프로토타입 속도가 가장 빠릅니다.

**단점**
- 박스·원기둥 조합 이상의 **디테일(픽셀 텍스처, 얼굴 표정 등)** 을 코드로 표현하기 어렵고, 결과물이 "프로그래머 아트"에 머물기 쉽습니다.
- 위 코드처럼 **캐릭터를 만들 때마다 지오메트리와 머티리얼을 새로 생성**하는 패턴이 자주 나옵니다. 캐릭터 수가 적을 땐 문제없지만, 많아지면 성능이 떨어질 수 있습니다.
- 모양을 눈으로 보며 다듬는 작업은 매번 "수정 요청 → 새로고침 → 확인"을 반복해야 합니다.

### B. Blockbench 에셋 방식

```javascript
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('/models/hero.glb');
for (let i = 0; i < 100; i++) {
  const hero = gltf.scene.clone(); // 지오메트리·머티리얼은 원본과 공유
  scene.add(hero);
}
```

**장점**
- 큐브를 직접 배치하고 **픽셀 텍스처를 그려 가며** 모델링하므로, 마인크래프트풍의 완성도 있는 아트를 빠르게 만들 수 있습니다.
- Blockbench 안에서 키프레임 애니메이션까지 만들어 glTF에 함께 내보낼 수 있습니다.
- `gltf.scene.clone()`으로 복제하면 **지오메트리와 머티리얼이 자동으로 공유**되어, 따로 신경 쓰지 않아도 성능에 유리한 구조가 됩니다.
- 아트(모델)와 로직(코드)이 분리되어, AI에게는 게임 로직만 맡기기 좋습니다.

**단점**
- 모델링은 **사람이 GUI에서 직접** 해야 합니다. `.bbmodel`이 JSON이라 AI가 읽고 고칠 수는 있지만, 결과를 확인하고 다듬는 일은 결국 Blockbench 화면에서 해야 합니다.
- 내보내기 → 프로젝트에 복사 → 로딩 코드 연결이라는 **에셋 파이프라인**이 생깁니다.
- AI는 모델 내부 구조(노드 이름, 피벗 위치)를 모르므로, 애니메이션할 파츠 이름(`armL`, `legR` 등)을 프롬프트로 알려 줘야 합니다.

---

## 3. 결론: 언제 무엇을 쓸까

| 상황 | 추천 |
|---|---|
| 하루 만에 끝내는 프로토타입, 게임 잼, 아트보다 메커니즘 검증이 중요할 때 | **Three.js 코드 생성** |
| 캐릭터·아이템의 **외형 완성도**가 중요할 때 | **Blockbench 에셋** |
| 같은 캐릭터·몹이 **수백 개 이상** 등장할 때 | Blockbench 에셋 + 공유 구조, 반복 오브젝트는 **InstancedMesh** |
| AI에게 거의 모든 것을 맡기고 싶을 때 | Three.js 코드 생성으로 시작하되, **지오메트리·머티리얼 공유**를 처음부터 요청 |

현실적인 조합은 다음과 같습니다.

1. **초기**: AI에게 Three.js 코드로 박스 캐릭터를 만들게 해서 게임 루프와 재미를 먼저 검증합니다.
2. **중기**: 확정된 캐릭터·아이템은 Blockbench로 모델링해 `.glb`로 교체합니다. 파츠 이름만 코드와 맞춰 두면 애니메이션 코드는 그대로 씁니다.
3. **최적화**: 많이 반복되는 오브젝트는 InstancedMesh로 바꿉니다.

바이브코딩에서 AI는 **코드**는 잘 만들지만 **성능에 좋은 구조**까지 알아서 챙기지는 않습니다. 프롬프트에 "지오메트리와 머티리얼은 공유해 줘", "같은 오브젝트가 많으면 InstancedMesh를 써 줘" 한 줄을 넣어 두면 불필요한 객체 생성과 드로우콜을 줄이는 데 도움이 됩니다.
