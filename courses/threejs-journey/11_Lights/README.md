# Lights

- 조명을 사용하려면 **빛에 반응하는 Material**을 사용해야 한다.
  - `MeshLambertMaterial`, `MeshPhongMaterial`, `MeshToonMaterial`, `MeshStandardMaterial` 등이 있다.
  - `MeshBasicMaterial`은 조명의 영향을 받지 않는다.
- Three.js에서는 다양한 종류의 조명을 제공하며, 조명마다 빛이 비치는 방향과 거리에 따른 특성이 다르다.

## AmbientLight

- Scene에 있는 물체에 **모든 방향에서 균일하게 빛을 적용하는 조명**
  - 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
  - 모든 면에 동일한 밝기를 적용하므로 `AmbientLight`만 사용하면 물체의 입체감이 잘 드러나지 않는다.
- Three.js의 기본 조명은 주변 물체에 반사되는 간접광(Light Bouncing)을 자동으로 계산하지 않는다.
  - 대신 밝기가 낮은 `AmbientLight`를 사용하여 간접광과 비슷한 효과를 표현할 수 있다.

```typescript
import { AmbientLight, Color } from 'three';

// 생성자에서 속성 설정
const ambientLight = new AmbientLight(0xffffff, 1);

// 또는 생성 후 속성 설정
const ambientLight2 = new AmbientLight();
ambientLight2.color = new Color(0xffffff);
ambientLight2.intensity = 1;
```

## DirectionalLight

- **태양빛처럼 빛줄기가 서로 평행하게 이동하는 효과**를 만드는 조명
  - 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
- 빛의 방향은 조명의 `position`과 `target`의 위치 관계에 따라 결정된다.
  - 기본적으로 `target`은 원점 `(0, 0, 0)`을 가리킨다.
  - `position` 또는 `target`을 변경하여 빛이 들어오는 방향을 조절할 수 있다.
- **광원까지의 거리는 밝기에 영향을 주지 않고, 빛이 들어오는 방향에 따라 물체의 밝기가 달라진다.**

```typescript
import { DirectionalLight, Color } from 'three';

// 생성자에서 속성 설정
const directionalLight = new DirectionalLight(0x00fffc, 0.9);

// 또는 생성 후 속성 설정
const directionalLight2 = new DirectionalLight();
directionalLight2.color = new Color(0x00fffc);
directionalLight2.intensity = 0.9;

// 조명의 위치 변경
directionalLight.position.set(1, 0.25, 0);

// 조명이 바라보는 목표 위치 변경
directionalLight.target.position.set(0, 1, 0);

// target 위치를 변경하는 경우 씬에 추가해야 함
scene.add(directionalLight);
scene.add(directionalLight.target);
```

## HemisphereLight

- `AmbientLight`와 비슷하지만, **하늘에서 오는 빛과 지면에서 오는 빛에 서로 다른 색상을 적용할 수 있다.**
  - 하늘을 향하는 면은 하늘색에 해당하는 빛을 받는다.
  - 지면을 향하는 면은 지면색에 해당하는 빛을 받는다.
  - 면이 향하는 방향에 따라 두 색상이 혼합된다.
- 첫 번째 매개변수는 `color`(하늘색), 두 번째 매개변수는 `groundColor`(지면색), 세 번째 매개변수는 `intensity`(빛의 강도)이다.
- `AmbientLight`가 모든 면에 동일한 색상의 빛을 적용한다면, `HemisphereLight`는 면이 향하는 방향에 따라 빛의 색상이 달라진다.

```typescript
import { HemisphereLight } from 'three';

const hemisphereLight = new HemisphereLight(
  0xff0000, // 하늘색 (빨간색)
  0x0000ff, // 지면색 (파란색)
  0.9      // 빛의 강도
);
```

## PointLight

- **전구나 라이터처럼 하나의 지점에서 모든 방향으로 빛을 방출하는 조명**
  - 광원의 크기는 무한히 작다고 가정한다.
  - 광원에서 멀어질수록 빛의 강도가 감소한다.
- 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
- 다른 Three.js 객체들과 마찬가지로 `position` 속성을 사용하여 조명의 위치를 이동할 수 있다.
- `intensity` 외에도 `distance`와 `decay`를 사용하여 빛의 도달 범위와 감쇠를 제어할 수 있다.

```typescript
import { PointLight } from 'three';

const pointLight = new PointLight(0xff9000, 1.5);

// 조명 위치 변경
pointLight.position.set(1, -0.5, 1);
```

### distance

- **빛이 도달하는 최대 거리를 설정하는 속성**
  - 기본값은 `0`이며, 빛의 도달 거리에 제한이 없다는 의미이다.
  - `distance`를 `0.5`로 설정하면 해당 거리에 가까워질수록 빛의 강도가 급격히 감소하여 0이 된다.
- `distance = 0`이 빛의 강도가 줄어들지 않는다는 뜻은 아니다.
  - 거리에 따라 빛이 약해지지만, 최대 도달 거리를 별도로 제한하지 않는다는 의미이다.

```typescript
import { PointLight } from 'three';

const pointLight = new PointLight(
  0xff9000, // color
  1.5,      // intensity
  0.5       // distance
);
```

### decay

- **광원에서 멀어질수록 빛의 강도가 얼마나 빠르게 감소하는지를 결정하는 속성**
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

---

## 조명별 특징 비교

| 조명               | 빛의 방향            | 거리에 따른 감쇠 | 특징                            |
| ------------------ | -------------------- | ---------------- | ------------------------------- |
| `AmbientLight`     | 방향 구분 없음       | 없음             | 물체 전체에 균일한 밝기 적용     |
| `DirectionalLight` | 일정한 방향의 평행광 | 없음             | 태양빛 표현                     |
| `HemisphereLight`  | 위쪽과 아래쪽 구분   | 없음             | 하늘과 지면의 색상 표현         |
| `PointLight`       | 한 점에서 모든 방향  | 있음             | 전구, 촛불 등 국소적인 광원 표현 |
