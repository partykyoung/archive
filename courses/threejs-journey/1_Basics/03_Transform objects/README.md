# Transform objects

- Three.js에서는 [`Object3D`](https://threejs.org/docs/pages/Object3D.html)의 속성을 통해 객체의 위치, 크기, 회전을 변경할 수 있다.
  - **[`position`](https://threejs.org/docs/pages/Object3D.html#position)**: 객체의 위치를 설정한다.
  - **[`scale`](https://threejs.org/docs/pages/Object3D.html#scale)**: 객체의 크기를 설정한다.
  - **[`rotation`](https://threejs.org/docs/pages/Object3D.html#rotation)**: Euler Angle(오일러 각)을 사용하여 객체의 회전을 설정한다.
  - **[`quaternion`](https://threejs.org/docs/pages/Object3D.html#quaternion)**: Quaternion(사원수)을 사용하여 객체의 회전을 설정한다.
    - `rotation`과 `quaternion`은 동일한 회전을 서로 다른 방식으로 표현하며, 값이 서로 동기화된다.
  - [`Mesh`](https://threejs.org/docs/pages/Mesh.html), [`PerspectiveCamera`](https://threejs.org/docs/pages/PerspectiveCamera.html) 등 `Object3D`를 상속받는 모든 객체는 이러한 속성을 가진다.
- Three.js는 `position`, `rotation`(또는 `quaternion`), `scale`을 기반으로 Matrix(행렬)를 자동으로 생성하고 갱신한다.
  - Matrix는 Three.js의 좌표 변환 및 GPU의 렌더링 과정에서 사용되므로, 일반적으로 개발자가 직접 계산하거나 조작할 필요가 없다.
  - `position`, `rotation`(또는 `quaternion`), `scale`은 값을 설정하는 순서와 관계없이 동일한 결과를 얻을 수 있다.
    - Three.js가 내부적으로 정해진 순서에 따라 변환 행렬을 구성하기 때문이다.

## [position](https://threejs.org/docs/pages/Object3D.html#position)

![position](./images/1.svg)

- 객체의 위치를 나타내는 속성으로, `x`, `y`, `z` 세 축의 좌표를 사용한다.
  - **`x`**: 가로 축(좌우)
  - **`y`**: 세로 축(상하)
  - **`z`**: 깊이 축(앞뒤)
- Three.js는 기본적으로 Y축이 위쪽을 향하는 오른손 좌표계를 사용한다.
  - 화면에서 각 축이 보이는 방향은 Camera의 위치와 방향에 따라 달라질 수 있다.
- 좌표의 단위(Unit)는 개발자가 자유롭게 정의할 수 있다.
  - EX) 1유닛을 1cm, 1m, 1km 등으로 간주할 수 있다.
  - 만들고자 하는 대상에 맞게 적절한 단위를 설정하는 것이 좋다.
    - EX) 집을 모델링한다면 1유닛을 1m로 설정할 수 있다.
- `position`은 일반 객체가 아니라 [`Vector3`](https://threejs.org/docs/pages/Vector3.html) 클래스의 인스턴스이다.
  - `Vector3`는 `x`, `y`, `z` 속성과 좌표 및 벡터를 다루기 위한 다양한 메서드를 제공한다.
  - 각 축의 값을 개별적으로 변경하거나 [`set()`](https://threejs.org/docs/pages/Vector3.html#set) 메서드를 통해 한 번에 설정할 수 있다.

```typescript
mesh.position.x = 0.8;
mesh.position.y = -0.5;
mesh.position.z = -1;

// set() 메서드로 세 축의 좌표를 한 번에 설정할 수 있다.
mesh.position.set(0.8, -0.5, -1);
```

## [AxesHelper](https://threejs.org/docs/pages/AxesHelper.html)

- 3D 공간에서 X, Y, Z축의 방향을 시각적으로 확인할 수 있도록 도와주는 Helper
  - **X축**: 빨간색
  - **Y축**: 초록색
  - **Z축**: 파란색
- 각 축은 `AxesHelper`의 원점에서 양의 방향으로 뻗어 있다.
- 생성자의 매개변수로 각 축을 나타내는 선의 길이를 설정할 수 있다.

```typescript
import { AxesHelper } from "three";

// 각 축의 길이가 3인 AxesHelper 생성
const axesHelper = new AxesHelper(3);

scene.add(axesHelper);
```

## [scale](https://threejs.org/docs/pages/Object3D.html#scale)

- 객체의 크기를 X, Y, Z축을 기준으로 확대하거나 축소하는 속성
- `scale`은 `Vector3` 클래스의 인스턴스로, `x`, `y`, `z` 속성을 가지며 기본값은 모두 1이다.
  - `Vector3`에서 제공하는 메서드를 사용할 수 있다.
  - 각 축의 값을 개별적으로 변경하거나 `set()` 메서드로 한 번에 설정할 수 있다.
- 각 축의 `scale` 값에 따라 객체의 크기가 변경된다.
  - **1**: 원래 크기를 유지한다.
  - **0.5**: 해당 축의 크기를 절반으로 줄인다.
  - **2**: 해당 축의 크기를 두 배로 늘린다.
  - **0**: 해당 축의 크기를 0으로 만들어 납작하게 만든다.
- 음수 값을 사용하면 해당 축을 기준으로 객체가 반전된다.
  - 반전된 객체는 면의 방향이나 렌더링 처리에 영향을 줄 수 있으므로 주의해야 한다.

```typescript
mesh.scale.x = 1;
mesh.scale.y = 1;
mesh.scale.z = 1;

// set() 메서드로 세 축의 크기를 한 번에 설정할 수 있다.
mesh.scale.set(2, 0.5, 0.5);
```

## Rotate objects

- Three.js에서는 객체의 회전을 `rotation`과 `quaternion` 두 가지 속성으로 설정할 수 있다.
  - **[`rotation`](https://threejs.org/docs/pages/Object3D.html#rotation)**: Euler Angle을 사용하는 직관적인 방식
  - **[`quaternion`](https://threejs.org/docs/pages/Object3D.html#quaternion)**: Quaternion을 사용하는 방식으로, 회전 보간이나 복잡한 회전 처리에 유리하다.
  - 두 속성은 서로 동기화되므로 하나를 변경하면 다른 하나도 자동으로 업데이트된다.

### [rotation](https://threejs.org/docs/pages/Object3D.html#rotation)

- `rotation`은 `Vector3`가 아니라 [`Euler`](https://threejs.org/docs/pages/Euler.html) 클래스의 인스턴스이다.
  - **`x`**: X축을 중심으로 회전
  - **`y`**: Y축을 중심으로 회전
  - **`z`**: Z축을 중심으로 회전
- 각 축의 회전 각도는 Radian(라디안) 단위를 사용한다.
  - JavaScript에서는 `Math.PI`를 통해 π(파이) 값을 사용할 수 있다.
    - `Math.PI`: 180°
    - `Math.PI / 2`: 90°
    - `Math.PI * 2`: 360°
- Euler는 회전 순서에 따라 최종 회전 결과가 달라질 수 있다.
  - Three.js에서는 기본적으로 `XYZ` 순서를 사용하며, [`rotation.order`](https://threejs.org/docs/pages/Euler.html#order)로 변경할 수 있다.
  - 특정 회전 상태에서는 두 회전축이 겹쳐 하나의 회전 자유도를 잃는 Gimbal Lock(짐벌 락) 현상이 발생할 수 있다.
    - EX) 기본 `XYZ` 회전 순서에서 Y축을 90도 회전하면 X축과 Z축의 회전 방향이 겹치게 된다.
      이로 인해 각 축의 회전을 독립적으로 제어하기 어려워진다.
    - 이러한 문제를 피하기 위해 Quaternion 방식을 사용할 수 있다.

```typescript
// X축을 중심으로 45도 회전
mesh.rotation.x = Math.PI * 0.25;

// Y축을 중심으로 45도 회전
mesh.rotation.y = Math.PI * 0.25;
```

### [quaternion](https://threejs.org/docs/pages/Object3D.html#quaternion)

- Quaternion은 3D 공간에서 객체의 회전을 표현하는 수학적 방법이다.
- `quaternion`은 [`Quaternion`](https://threejs.org/docs/pages/Quaternion.html) 클래스의 인스턴스로, `x`, `y`, `z`, `w` 네 개의 값을 가진다.
  - Euler와 달리 각 값이 특정 축의 회전 각도를 직접 의미하지 않는다.
  - 네 개의 값을 조합하여 객체의 회전 상태를 표현한다.
- Euler 방식의 한계를 보완하며, 다음과 같은 장점이 있다.
  - **Gimbal Lock 방지**: Quaternion을 이용해 회전을 처리하면 Euler 방식에서 발생하는 Gimbal Lock을 피할 수 있다.
  - **부드러운 회전 보간**: 두 회전 상태 사이를 자연스럽게 연결하는 데 유리하다.
- 일반적인 회전 설정에는 직관적인 `rotation`을 사용하고, 복잡한 회전이나 회전 보간이 필요한 경우 `quaternion`을 활용할 수 있다.

```typescript
import { Vector3 } from "three";

// Y축을 중심으로 90도 회전
mesh.quaternion.setFromAxisAngle(
  new Vector3(0, 1, 0), // 회전축
  Math.PI / 2           // 회전 각도 (90도)
);
```

## [lookAt](https://threejs.org/docs/pages/Object3D.html#lookAt)

- `Object3D`에서 제공하는 메서드로, 객체가 특정 지점을 바라보도록 회전시킨다.
  - 객체의 위치는 변경하지 않고, 지정한 타겟을 향하도록 회전한다.
  - 객체 종류에 따라 타겟을 향하는 축이 다르다.
    - [`Camera`](https://threejs.org/docs/pages/Camera.html), [`Light`](https://threejs.org/docs/pages/Light.html): 로컬 -Z축
    - 일반 `Object3D`, `Mesh`: 로컬 +Z축
- 카메라가 특정 객체를 바라보거나, 대포가 적을 향하도록 회전하거나, 캐릭터의 시선을 특정 물체로 향하게 할 때 사용할 수 있다.
- 파라미터: 바라볼 대상의 월드 좌표
  - `Vector3` 객체 또는 `x`, `y`, `z` 좌표를 직접 전달할 수 있다.

```typescript
import { Vector3 } from "three";

// Camera가 Mesh의 위치를 바라보도록 회전
camera.lookAt(mesh.position);

// Camera가 원점(0, 0, 0)을 바라보도록 회전
camera.lookAt(new Vector3(0, 0, 0));

// 또는 x, y, z 좌표를 직접 전달할 수 있다.
camera.lookAt(0, 0, 0);
```

## [Scene graph](https://threejs.org/manual/pages/scenegraph.html)

- 객체들이 부모-자식 관계로 연결된 계층 구조를 의미한다.
  - [`Group`](https://threejs.org/docs/pages/Group.html) 클래스를 사용하면 여러 객체를 하나의 그룹으로 묶어 관리할 수 있다.
  - 그룹의 위치(`position`), 회전(`rotation`), 크기(`scale`)를 변경하면 그룹에 속한 모든 자식 객체에도 영향을 준다.
  - `Group`은 `Object3D`를 상속하므로 `Object3D`의 속성과 메서드를 사용할 수 있다.

### Group 사용 방법

1. `Group`을 인스턴스화하여 `scene`에 추가한다.
2. 객체를 생성한 후 `scene`에 직접 추가하는 대신 [`group.add()`](https://threejs.org/docs/pages/Object3D.html#add)를 사용해 그룹에 추가한다.

### 부모-자식 관계

- 자식 객체의 위치는 부모 객체의 로컬 좌표계를 기준으로 한다.
- 부모 객체의 변환은 자식 객체에도 함께 적용된다.

```typescript
import { BoxGeometry, Mesh, MeshBasicMaterial, Group } from "three";

const group = new Group();

group.position.y = 1;
group.scale.y = 2;

scene.add(group);

const cube1 = new Mesh(
  new BoxGeometry(1, 1, 1),
  new MeshBasicMaterial({ color: 0xff0000 })
);

const cube2 = new Mesh(
  new BoxGeometry(1, 1, 1),
  new MeshBasicMaterial({ color: 0x00ff00 })
);

const cube3 = new Mesh(
  new BoxGeometry(1, 1, 1),
  new MeshBasicMaterial({ color: 0x0000ff })
);

cube2.position.x = -2;
cube3.position.x = 2;

group.add(cube1);
group.add(cube2);
group.add(cube3);
```
