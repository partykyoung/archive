# First Three.js Project

![Three.js 핵심 객체 관계](./images/1.png)

## [Scene](https://threejs.org/docs/pages/Scene.html)

- 3D 공간에 배치되는 객체들을 관리하는 최상위 컨테이너
- [`Mesh`](https://threejs.org/docs/pages/Mesh.html), [`Light`](https://threejs.org/docs/pages/Light.html), [`Group`](https://threejs.org/docs/pages/Group.html) 등 다양한 객체를 추가할 수 있다.
- 객체들을 부모-자식 관계의 트리 구조([Scene Graph](https://threejs.org/manual/pages/scenegraph.html))로 관리한다.
  - 자식 객체의 위치, 회전, 크기 등은 부모 객체의 변환을 기준으로 적용된다.
- [`Renderer`](https://threejs.org/manual/pages/fundamentals.html)는 `Scene`과 `Camera`를 전달받아 카메라에 보이는 장면을 렌더링한다.

```typescript
import { Scene } from "three";

const scene = new Scene();
```

## Objects

- `Scene`에 추가되는 3D 요소들은 [`Object3D`](https://threejs.org/docs/pages/Object3D.html)를 기반으로 하는 객체로 관리된다.
  - `Mesh`(3D 모델), [`Points`](https://threejs.org/docs/pages/Points.html)(입자), [`Line`](https://threejs.org/docs/pages/Line.html)(선), `Light`(조명), `Group`(그룹) 등 다양한 종류가 있다.
- 객체는 Position(위치), Rotation(회전), Scale(크기) 등의 속성을 가지며, 이를 통해 3D 공간에서 배치하고 변형할 수 있다.

### [`Mesh`](https://threejs.org/docs/#Mesh)

- Geometry와 Material을 결합하여 생성하는 3D 객체
  - **[`Geometry`](https://threejs.org/manual/pages/fundamentals.html)**: 객체의 형태를 정의하는 정점 및 관련 데이터
  - **[`Material`](https://threejs.org/docs/pages/Material.html)**: 객체 표면의 시각적 속성을 정의
    - 색상, 질감, 투명도 등을 설정할 수 있다.
- 생성한 `Mesh`를 `Scene`에 추가하면 렌더링 대상이 된다.

```typescript
import { BoxGeometry, Mesh, MeshBasicMaterial } from "three";

const geometry = new BoxGeometry(1, 1, 1);
const material = new MeshBasicMaterial({
  color: 0x00ff00,
  wireframe: true,
});

const mesh = new Mesh(geometry, material);

scene.add(mesh);
```

- [`BoxGeometry`](https://threejs.org/docs/pages/BoxGeometry.html): `width`(너비), `height`(높이), `depth`(깊이)를 지정하여 직육면체 형태를 생성하는 Geometry
- [`MeshBasicMaterial`](https://threejs.org/docs/pages/MeshBasicMaterial.html): 조명의 영향을 받지 않는 기본 Material
  - 단색이나 Wireframe 형태로 표현할 수 있다.

## [Camera](https://threejs.org/docs/pages/Camera.html)

- 3D `Scene`을 바라보는 시점과 화면에 보이는 영역을 정의하는 객체
- `Camera` 자체는 일반적인 렌더링 결과에 표시되지 않는다.
- `Renderer`는 `Camera`의 위치와 방향을 기준으로 `Scene`을 렌더링한다.
- 여러 개의 `Camera`를 생성할 수 있으며, 렌더링에 사용할 `Camera`를 전환할 수 있다.
  - 보통 한 대의 `Camera`만 사용한다.
- `Camera`는 `Renderer`에 직접 전달하므로 `Scene`에 추가하지 않아도 사용할 수 있다.
  - 다만 다른 객체와 부모-자식 관계를 구성하여 위치나 회전 등의 변환을 함께 적용하려면 Scene Graph에 포함할 수 있다.

```typescript
import { PerspectiveCamera } from "three";

const size = {
  width: 800,
  height: 600,
};

const camera = new PerspectiveCamera(
  75,                       // FOV
  size.width / size.height, // Aspect Ratio
  0.1,                      // Near
  1000                      // Far
);

// Camera를 Z축 양의 방향으로 3만큼 이동시킨다.
camera.position.z = 3;

// 선택 사항: Camera를 Scene Graph에 포함한다.
scene.add(camera);
```

- [`PerspectiveCamera`](https://threejs.org/docs/#PerspectiveCamera)
  - 원근법을 적용하여 가까운 물체는 크게, 먼 물체는 작게 표현하는 `Camera`
  - 다음 4개의 매개변수를 사용하여 카메라의 시야 범위를 설정한다.
    - **[FOV(Field of View)](https://threejs.org/docs/pages/PerspectiveCamera.html#fov)**: 카메라의 수직 시야각을 Degree(도) 단위로 설정한다.
    - **[Aspect Ratio](https://threejs.org/docs/pages/PerspectiveCamera.html#aspect)**: 렌더링 영역의 너비를 높이로 나눈 비율
    - **[Near](https://threejs.org/docs/pages/PerspectiveCamera.html#near)**: 카메라에서 렌더링할 수 있는 가장 가까운 거리
    - **[Far](https://threejs.org/docs/pages/PerspectiveCamera.html#far)**: 카메라에서 렌더링할 수 있는 가장 먼 거리
  - Near보다 가깝거나 Far보다 먼 영역은 렌더링되지 않는다.
