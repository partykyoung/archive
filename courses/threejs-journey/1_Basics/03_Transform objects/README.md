# Transform objects

- Three.js에서는 `Object3D`의 속성을 통해 객체의 위치, 크기, 회전을 변경할 수 있다.
  - **`position`**: 객체의 위치를 설정한다.
  - **`scale`**: 객체의 크기를 설정한다.
  - **`rotation`**: Euler Angle(오일러 각)을 사용하여 객체의 회전을 설정한다.
  - **`quaternion`**: Quaternion(사원수)을 사용하여 객체의 회전을 설정한다.
    - `rotation`과 `quaternion`은 동일한 회전을 서로 다른 방식으로 표현하며, 값이 서로 동기화된다.
  - `Mesh`, `PerspectiveCamera` 등 `Object3D`를 상속받는 모든 객체는 이러한 속성을 가진다.
- Three.js는 객체의 위치, 회전, 크기 정보를 Matrix(행렬)로 변환하여 렌더링에 사용한다.
  - Matrix는 Three.js의 좌표 변환 및 GPU의 렌더링 과정에서 사용된다.
  - 이러한 속성을 제공하므로 일반적인 경우 개발자가 Matrix를 직접 계산하거나 조작할 필요가 없다.

## position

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
- `position`은 일반 객체가 아니라 `Vector3` 클래스의 인스턴스이다.
  - `Vector3`는 `x`, `y`, `z` 속성과 좌표 및 벡터를 다루기 위한 다양한 메서드를 제공한다.
  - 각 축의 값을 개별적으로 변경하거나 `set()` 메서드를 통해 한 번에 설정할 수 있다.

```typescript
mesh.position.x = 0.8;
mesh.position.y = -0.5;
mesh.position.z = -1;

// set() 메서드로 세 축의 좌표를 한 번에 설정할 수 있다.
mesh.position.set(0.8, -0.5, -1);
```

## AxesHelper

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

## scale

- 객체의 크기를 X, Y, Z축을 기준으로 확대하거나 축소하는 속성
- `scale`은 `Vector3` 클래스의 인스턴스로, `x`, `y`, `z` 속성을 가지며 기본값은 모두 1이다.
  - `Vector3`에서 제공하는 메서드를 사용할 수 있다.
  - 각 축의 값을 개별적으로 변경하거나 `set()` 메서드로 한 번에 설정할 수 있다.
- 각 축의 `scale` 값에 따라 객체의 크기가 변경된다.
  - **1** : 원래 크기를 유지한다.
  - **0.5** : 해당 축의 크기를 절반으로 줄인다.
  - **2** : 해당 축의 크기를 두 배로 늘린다.
  - **0** : 해당 축의 크기를 0으로 만들어 납작하게 만든다.
- 음수 값을 사용하면 해당 축을 기준으로 객체가 반전된다.
  - 반전된 객체는 면의 방향이나 렌더링 처리에 영향을 줄 수 있으므로 주의해야 한다.

```typescript
mesh.scale.x = 1;
mesh.scale.y = 1;
mesh.scale.z = 1;

// set() 메서드로 세 축의 크기를 한 번에 설정할 수 있다.
mesh.scale.set(2, 0.5, 0.5);
```

## **Rotate objects**

- Three.js에서는 객체의 회전을 rotation과 quaternion 두 가지 속성으로 설정할 수 있다.
  - **`rotation`** : Euler Angle(오일러 각)을 사용하는 직관적인 방식
  - **`quaternion`** : Quaternion(사원수)을 사용하는 방식으로, 회전 보간이나 복잡한 회전 처리에 유리하다.
  - 두 속성은 서로 동기화되므로 하나를 변경하면 다른 하나도 자동으로 업데이트된다.

### rotation

### 