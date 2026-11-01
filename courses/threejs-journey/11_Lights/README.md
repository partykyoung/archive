# Lights

- 조명이 객체의 표면에 영향을 주도록 하려면 **빛에 반응하는 Material**을 사용해야 한다.
  - `MeshLambertMaterial`, `MeshPhongMaterial`, `MeshToonMaterial`, `MeshStandardMaterial`, `MeshPhysicalMaterial` 등이 있다.
  - `MeshBasicMaterial`은 조명의 영향을 받지 않는다.
- Three.js는 다양한 종류의 조명을 제공하며, 조명 종류에 따라 빛의 방향, 범위, 거리별 감쇠 등의 특성이 다르다.
  - 모든 조명이 방향과 거리에 영향을 받는 것은 아니다.

## AmbientLight

- `Scene`에 있는 객체에 **방향과 관계없이 균일하게 빛을 적용하는 조명**
  - 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
  - 표면의 방향과 관계없이 동일한 조명 효과를 적용하므로 `AmbientLight`만 사용하면 물체의 입체감이 잘 드러나지 않는다.
  - 빛의 방향이 없어 그림자를 생성하지 못한다.
- Three.js의 기본 실시간 렌더링은 주변 물체에 반사되는 Light Bouncing(간접광)을 자동으로 계산하지 않는다.
  - 대신 강도가 낮은 `AmbientLight`를 사용하여 Light Bouncing과 비슷한 효과를 표현할 수 있다.

```typescript
import { AmbientLight } from 'three';

// 생성자에서 속성 설정
const ambientLight = new AmbientLight(0xffffff, 1);

// 또는 생성 후 속성 설정
const ambientLight2 = new AmbientLight();
ambientLight2.color.set(0xffffff);
ambientLight2.intensity = 1;
```

## DirectionalLight

- **태양빛처럼 빛줄기가 서로 평행하게 진행하는 효과**를 만드는 조명
  - 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
- 빛의 방향은 조명의 `position`에서 `target`을 향하는 방향으로 결정된다.
  - 기본적으로 `target`의 위치는 원점 `(0, 0, 0)`이다.
  - `position` 또는 `target`을 변경하여 빛이 들어오는 방향을 조절할 수 있다.
  - `rotation`을 변경해도 빛의 방향은 바뀌지 않는다.
- **광원까지의 거리에 따른 빛의 감쇠가 없으며, 빛의 방향과 물체 표면의 방향에 따라 밝기가 달라진다.**

```typescript
import { DirectionalLight } from 'three';

// 생성자에서 속성 설정
const directionalLight = new DirectionalLight(0x00fffc, 0.9);

// 또는 생성 후 속성 설정
const directionalLight2 = new DirectionalLight();
directionalLight2.color.set(0x00fffc);
directionalLight2.intensity = 0.9;

// 조명의 위치 변경
directionalLight.position.set(1, 0.25, 0);

// 조명이 바라보는 목표 위치 변경
directionalLight.target.position.set(0, 1, 0);

// target의 위치를 변경하는 경우 Scene에 추가해야 함
scene.add(directionalLight);
scene.add(directionalLight.target);
```

## HemisphereLight

- `AmbientLight`와 비슷하지만, **하늘과 지면에서 오는 빛을 서로 다른 색상으로 표현하는 조명**
  - 하늘을 향하는 표면은 하늘에서 오는 빛의 색상을 적용받는다.
  - 지면을 향하는 표면은 지면에서 오는 빛의 색상을 적용받는다.
  - 표면이 향하는 방향에 따라 두 색상이 혼합된다.
- 첫 번째 매개변수는 `color`(하늘에서 오는 빛의 색상), 두 번째 매개변수는 `groundColor`(지면에서 오는 빛의 색상), 세 번째 매개변수는 `intensity`(빛의 강도)이다.
- `AmbientLight`가 표면의 방향과 관계없이 동일한 색상의 빛을 적용한다면, `HemisphereLight`는 **표면의 방향에 따라 빛의 색상이 달라진다.**
- 실제 Light Bouncing을 계산하는 것은 아니며, 그림자를 생성하지 못한다.

```typescript
import { HemisphereLight } from 'three';

const hemisphereLight = new HemisphereLight(
  0xff0000, // 하늘에서 오는 빛의 색상 (빨간색)
  0x0000ff, // 지면에서 오는 빛의 색상 (파란색)
  0.9       // 빛의 강도
);
```

## PointLight

- **전구나 라이터처럼 하나의 지점에서 모든 방향으로 빛을 방출하는 조명**
  - 광원의 크기는 무한히 작다고 가정한다.
  - 광원에서 멀어질수록 물체가 받는 빛이 약해진다.
- 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
- `position` 속성을 사용하여 조명의 위치를 이동할 수 있다.
- `intensity` 외에도 `distance`와 `decay`를 사용하여 빛의 도달 범위와 감쇠를 제어할 수 있다.

```typescript
import { PointLight } from 'three';

const pointLight = new PointLight(0xff9000, 1.5);

// 조명 위치 변경
pointLight.position.set(1, -0.5, 1);
```

### `distance`

- **빛이 도달하는 최대 거리를 설정하는 속성**
  - 기본값은 `0`이며, 빛의 도달 거리에 제한이 없다는 의미이다.
  - `distance`를 `0.5`로 설정하면 최대 거리에 가까워질수록 빛이 부드럽게 감소하여 `0`이 된다.
- `distance = 0`이 빛의 강도가 줄어들지 않는다는 뜻은 아니다.
  - 거리에 따른 감쇠는 적용되지만, 최대 도달 거리를 별도로 제한하지 않는다는 의미이다.

```typescript
import { PointLight } from 'three';

const pointLight = new PointLight(
  0xff9000, // color
  1.5,      // intensity
  0.5       // distance
);
```

### `decay`

- **광원에서 멀어질수록 빛이 얼마나 빠르게 약해지는지를 결정하는 속성**
  - 기본값은 `2`이며, 물리적으로 사실적인 역제곱 법칙을 따른다.
  - `decay` 값을 낮추면 일반적으로 거리에 따른 빛의 감쇠가 더 완만해진다.
  - 사실적인 렌더링을 위해 기본값인 `2`를 유지하는 것이 권장된다.

```typescript
import { PointLight } from 'three';

const pointLight = new PointLight(
  0xff9000, // color
  1.5,      // intensity
  0,        // distance
  2         // decay
);
```

**`distance`와 `decay`의 차이**

- `distance`: 빛이 어디까지 도달할 수 있는지를 설정한다.
- `decay`: 광원에서 멀어질수록 빛이 얼마나 빠르게 약해지는지를 설정한다.

즉, `distance`는 **빛의 도달 범위**, `decay`는 **빛이 약해지는 방식**을 제어한다.
