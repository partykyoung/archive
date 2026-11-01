# [Lights](https://threejs.org/docs/pages/Light.html)

- 조명이 객체의 표면에 영향을 주도록 하려면 **빛에 반응하는 Material**을 사용해야 한다.
  - `MeshLambertMaterial`, `MeshPhongMaterial`, `MeshToonMaterial`, `MeshStandardMaterial`, `MeshPhysicalMaterial` 등이 있다.
  - `MeshBasicMaterial`은 조명의 영향을 받지 않는다.
- Three.js는 다양한 종류의 조명을 제공하며, 조명 종류에 따라 빛의 방향, 범위, 거리별 감쇠 등의 특성이 다르다.
  - 모든 조명이 방향과 거리에 영향을 받는 것은 아니다.
- 조명을 추가했다고 해서 그림자가 자동으로 생성되는 것은 아니다.
  - `DirectionalLight`, `PointLight`, `SpotLight`는 그림자 생성을 지원한다.
  - `AmbientLight`, `HemisphereLight`, `RectAreaLight`는 그림자 생성을 지원하지 않는다.

## [`AmbientLight`](https://threejs.org/docs/pages/AmbientLight.html)

![AmbientLight](./images/1.png)

- `Scene`에 있는 객체에 **방향과 관계없이 균일하게 빛을 적용하는 조명**
  - 첫 번째 매개변수는 [`color`](https://threejs.org/docs/pages/Light.html#color)(색상), 두 번째 매개변수는 [`intensity`](https://threejs.org/docs/pages/Light.html#intensity)(빛의 강도)이다.
  - 기본값은 `color = 0xffffff`, `intensity = 1`이다.
  - 표면의 방향과 관계없이 동일한 조명 효과를 적용하므로 `AmbientLight`만 사용하면 물체의 입체감이 잘 드러나지 않는다.
  - 빛의 방향이 없어 그림자를 생성하지 못한다.
- Three.js의 기본 실시간 렌더링은 주변 물체에서 반사된 빛에 의한 Light Bouncing(간접광)을 자동으로 계산하지 않는다.
  - 대신 강도가 낮은 `AmbientLight`를 사용하여 Light Bouncing과 비슷한 효과를 표현할 수 있다.

```typescript
import { AmbientLight } from 'three';

// 생성자에서 속성 설정
const ambientLight = new AmbientLight(0xffffff, 1);

// 또는 생성 후 속성 설정
const ambientLight = new AmbientLight();

ambientLight.color.set(0xffffff);
ambientLight.intensity = 1;
```

## [`DirectionalLight`](https://threejs.org/docs/pages/DirectionalLight.html)

![DirectionalLight](./images/2.png)

- **태양빛처럼 빛줄기가 서로 평행하게 진행하는 효과**를 만드는 조명
  - 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
  - 기본값은 `color = 0xffffff`, `intensity = 1`이다.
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
const directionalLight = new DirectionalLight();

directionalLight.color.set(0x00fffc);
directionalLight.intensity = 0.9;
```

```typescript
// 조명 위치 변경
directionalLight.position.set(1, 0.25, 0);

// 조명이 바라보는 목표 위치 변경
directionalLight.target.position.set(0, 1, 0);

// 조명과 target을 Scene에 추가하여 변경한 목표 위치 반영
scene.add(directionalLight);
scene.add(directionalLight.target);
```

## [`HemisphereLight`](https://threejs.org/docs/pages/HemisphereLight.html)

![HemisphereLight](./images/3.png)

- `AmbientLight`와 비슷하지만, **하늘과 지면에서 오는 빛을 서로 다른 색상으로 표현하는 조명**
  - 하늘을 향하는 표면은 하늘에서 오는 빛의 색상을 적용받는다.
  - 지면을 향하는 표면은 지면에서 오는 빛의 색상을 적용받는다.
  - 표면이 향하는 방향에 따라 두 색상이 혼합된다.
- 첫 번째 매개변수는 `skyColor`(하늘에서 오는 빛의 색상), 두 번째 매개변수는 [`groundColor`](https://threejs.org/docs/pages/HemisphereLight.html#groundColor)(지면에서 오는 빛의 색상), 세 번째 매개변수는 `intensity`(빛의 강도)이다.
  - 두 색상의 기본값은 `0xffffff`이며, `intensity`의 기본값은 `1`이다.
  - 생성 후에는 하늘에서 오는 빛의 색상을 `color`, 지면에서 오는 빛의 색상을 `groundColor`로 설정한다.
- `AmbientLight`가 표면의 방향과 관계없이 동일한 색상의 빛을 적용한다면, `HemisphereLight`는 **표면의 방향에 따라 빛의 색상이 달라진다.**
- 실제 Light Bouncing을 계산하는 것은 아니며, 그림자를 생성하지 못한다.

```typescript
import { HemisphereLight } from 'three';

// 생성자에서 속성 설정
const hemisphereLight = new HemisphereLight(
  0xff0000, // skyColor: 하늘에서 오는 빛의 색상 (빨간색)
  0x0000ff, // groundColor: 지면에서 오는 빛의 색상 (파란색)
  0.9       // intensity: 빛의 강도
);

// 또는 생성 후 속성 설정
const hemisphereLight = new HemisphereLight();

hemisphereLight.color.set(0xff0000); // color: 하늘에서 오는 빛의 색상 (빨간색)
hemisphereLight.groundColor.set(0x0000ff); // groundColor: 지면에서 오는 빛의 색상 (파란색)
hemisphereLight.intensity = 0.9;
```

## [`PointLight`](https://threejs.org/docs/pages/PointLight.html)

![PointLight](./images/4.png)

- **전구나 라이터처럼 하나의 지점에서 모든 방향으로 빛을 방출하는 조명**
  - 광원의 크기는 무한히 작다고 가정한다.
  - 기본값인 `decay = 2`에서는 광원과 물체 사이의 거리의 제곱에 반비례하여 빛이 약해진다.
- 첫 번째 매개변수는 `color`(색상), 두 번째 매개변수는 `intensity`(빛의 강도)이다.
  - 기본값은 `color = 0xffffff`, `intensity = 1`이며, `intensity`의 단위는 Candela(칸델라, cd)이다.
- `position` 속성을 사용하여 조명의 위치를 이동할 수 있다.
- `intensity` 외에도 `distance`와 `decay`를 사용하여 빛의 도달 범위와 감쇠를 제어할 수 있다.

```typescript
import { PointLight } from 'three';

// 생성자에서 속성 설정
const pointLight = new PointLight(0xff9000, 5);

// 또는 생성 후 속성 설정
const pointLight = new PointLight();

pointLight.color.set(0xff9000);
pointLight.intensity = 5;
```

### [`distance`](https://threejs.org/docs/pages/PointLight.html#distance)

![PointLight](./images/4-1.png)

- **빛이 도달하는 최대 거리를 설정하는 속성**
  - 기본값은 `0`이며, 빛의 도달 거리에 제한이 없다는 의미이다.
  - `distance`를 양수로 설정하면 거리에 따른 감쇠에 더해, 최대 거리 부근에서 빛이 빠르고 부드럽게 감소하여 해당 거리부터는 영향을 주지 않는다.
- `distance = 0`이 빛의 강도가 줄어들지 않는다는 뜻은 아니다.
  - 최대 도달 거리를 별도로 제한하지 않으며, 기본값인 `decay = 2`에서는 역제곱 법칙에 따른 감쇠가 적용된다.
  - `distance`를 양수로 설정하여 빛의 도달 거리를 제한하는 것은 물리적으로 정확한 표현은 아니다.

```typescript
import { PointLight } from 'three';

// 생성자에서 속성 설정
const pointLight = new PointLight(
  0xff9000, // color: 빛의 색상
  5,        // intensity: 빛의 강도
  1         // distance: 빛의 최대 도달 거리
);

// 또는 생성 후 속성 설정
const pointLight = new PointLight(
  0xff9000, // color: 빛의 색상
  5,        // intensity: 빛의 강도
);

pointLight.distance = 1;
```

### [`decay`](https://threejs.org/docs/pages/PointLight.html#decay)

![PointLight](./images/4-2.png)

- **광원에서 멀어질수록 빛이 얼마나 빠르게 약해지는지를 결정하는 속성**
  - 기본값은 `2`이며, 이때 거리의 제곱에 반비례하는 역제곱 법칙을 따른다.
  - `decay` 값을 낮추면 거리가 증가할 때 빛이 줄어드는 비율이 더 완만해진다.
  - 사실적인 렌더링을 위해 기본값인 `2`를 유지하는 것이 권장된다.

```typescript
import { PointLight } from 'three';

// 생성자에서 속성 설정
const pointLight = new PointLight(
  0xff9000, // color: 빛의 색상
  5,        // intensity: 빛의 강도
  0,        // distance: 빛의 최대 도달 거리
  1         // decay: 거리에 따른 빛의 감쇠 정도
);

// 또는 생성 후 속성 설정
const pointLight = new PointLight(
  0xff9000, // color: 빛의 색상
  5,        // intensity: 빛의 강도
  0,        // distance: 빛의 최대 도달 거리
);

pointLight.decay = 1;
```

**`distance`와 `decay`의 차이**

- `distance`: 빛이 어디까지 도달할 수 있는지를 설정한다.
- `decay`: 광원에서 멀어질수록 빛이 얼마나 빠르게 약해지는지를 설정한다.

즉, `distance`는 **빛의 도달 범위**, `decay`는 **빛이 약해지는 방식**을 제어한다.

## [`RectAreaLight`](https://threejs.org/docs/pages/RectAreaLight.html)

![RectAreaLight](./images/5.png)

- **사진 촬영장의 소프트박스처럼 직사각형 면에서 빛을 방출하는 조명**
  - 하나의 점이 아닌 직사각형 면 전체에서 빛을 방출한다.
  - 광원의 크기와 방향, 물체와의 거리에 따라 조명 효과가 달라진다.
- 첫 번째 매개변수는 `color`(색상), 두 번째는 `intensity`(빛의 강도), 세 번째는 [`width`](https://threejs.org/docs/pages/RectAreaLight.html#width)(너비), 네 번째는 [`height`](https://threejs.org/docs/pages/RectAreaLight.html#height)(높이)이다.
  - 기본값은 `color = 0xffffff`, `intensity = 1`, `width = 10`, `height = 10`이다.
- **`MeshStandardMaterial`과 `MeshPhysicalMaterial`에서만 작동한다.**
- `position`을 사용하여 조명의 위치를 이동하고, `rotation` 또는 `lookAt()`을 사용하여 빛을 방출하는 방향을 조절할 수 있다.
  - `DirectionalLight`와 달리 `target` 속성을 사용하지 않는다.
  - `lookAt(0, 0, 0)`은 조명이 원점을 향하도록 회전시킨다.
- 그림자 생성을 지원하지 않는다.
- `WebGLRenderer`에서는 [`RectAreaLightUniformsLib.init()`](https://threejs.org/docs/pages/RectAreaLightUniformsLib.html#init)을 호출해야 한다.

```typescript
import { RectAreaLight } from 'three';
import { RectAreaLightUniformsLib } from 'three/addons/lights/RectAreaLightUniformsLib.js';

// RectAreaLight 사용을 위한 초기화 (WebGLRenderer)
RectAreaLightUniformsLib.init();

// 생성자에서 속성 설정
const rectAreaLight = new RectAreaLight(
  0x4e00ff, // color: 빛의 색상
  5,        // intensity: 빛의 강도
  1,        // width: 너비
  1         // height: 높이
);

// 또는 생성 후 속성 설정
const rectAreaLight = new RectAreaLight();

rectAreaLight.color.set(0x4e00ff);
rectAreaLight.intensity = 5;
rectAreaLight.width = 1;
rectAreaLight.height = 1;
```

## [`SpotLight`](https://threejs.org/docs/pages/SpotLight.html)

![SpotLight](./images/6.png)

- **손전등이나 무대 조명처럼 하나의 지점에서 특정 방향으로 원뿔 형태의 빛을 방출하는 조명**
  - `PointLight`와 달리 모든 방향이 아닌 특정 방향으로 빛을 비춘다.
  - 기본값인 `decay = 2`에서는 거리에 따른 역제곱 감쇠가 적용되며, 빛이 퍼지는 각도와 가장자리의 부드러움을 조절할 수 있다.
- 생성자는 총 6개의 매개변수를 받는다.
  - `color`: 빛의 색상 (기본값 `0xffffff`)
  - `intensity`: 빛의 강도 (기본값 `1`)
    - 단위는 `PointLight`와 같은 Candela(cd)이다.
  - `distance`: 빛의 최대 도달 거리 (기본값 `0`, 제한 없음)
    - `0`이면 도달 거리를 제한하지 않으며, 양수이면 설정한 최대 거리까지 빛이 도달한다.
  - `angle`: 빛이 퍼지는 원뿔의 반각 (기본값 `Math.PI / 3`)
  - `penumbra`: 빛의 가장자리가 부드럽게 감소하는 정도 (기본값 `0`)
  - `decay`: 거리에 따른 빛의 감쇠 정도 (기본값 `2`)
- 빛의 방향은 조명의 `position`에서 `target`을 향하는 방향으로 결정된다.
  - 기본적으로 `target`의 위치는 원점 `(0, 0, 0)`이다.
  - `position` 또는 `target`을 변경하여 빛이 들어오는 방향을 조절할 수 있다.
  - `target`의 위치를 변경하는 경우 `Scene`에 추가해야 한다.
- 그림자 생성을 지원하지만, 기본적으로 비활성화되어 있다.

```typescript
import { SpotLight } from 'three';

// 생성자에서 속성 설정
const spotLight = new SpotLight(
  0x78ff00,    // color: 빛의 색상
  1.5,         // intensity: 빛의 강도
  10,          // distance: 빛의 최대 도달 거리
  Math.PI / 3, // angle: 빛이 퍼지는 원뿔의 반각
  0.25         // penumbra: 가장자리가 부드럽게 감소하는 정도
);

// 또는 생성 후 속성 설정
const spotLight = new SpotLight();

spotLight.color.set(0x78ff00);
spotLight.intensity = 1.5;
spotLight.distance = 10;
spotLight.angle = Math.PI / 3;
spotLight.penumbra = 0.25;
```

### [`angle`](https://threejs.org/docs/pages/SpotLight.html#angle)

- **빛이 퍼지는 원뿔의 범위를 결정하는 속성**
  - Radian(라디안) 단위를 사용하며, 최대값은 `Math.PI / 2`(90도)이다.
  - 기본값은 `Math.PI / 3`(60도)이다.
  - 원뿔 전체의 각도가 아니라 중심축에서 가장자리까지의 각도이다.
  - 값이 커질수록 빛이 넓게 퍼진다.

```typescript
const spotLight = new SpotLight(
  0x78ff00,
  1.5,
  10,
  Math.PI * 0.1,
);

// 또는

const spotLight = new SpotLight(
  0x78ff00,
  1.5,
  10,
);

// 중심축에서 가장자리까지의 각도를 18도로 설정
spotLight.angle = Math.PI * 0.1;
```

### [`penumbra`](https://threejs.org/docs/pages/SpotLight.html#penumbra)

- **원뿔 가장자리에서 빛이 부드럽게 감소하는 영역의 비율을 설정하는 속성**
  - `0`부터 `1` 사이의 값을 사용하며, 기본값은 `0`이다.
  - `0`: 가장자리가 선명하다.
  - `1`: 중심부터 가장자리까지 빛이 점진적으로 감소한다.
  - 값이 커질수록 빛이 감소하는 영역이 넓어진다.

```typescript
const spotLight = new SpotLight(
  0x78ff00,
  1.5,
  10,
  Math.PI / 3,
  0.25,
);

// 또는

const spotLight = new SpotLight(
  0x78ff00,
  1.5,
  10,
  Math.PI / 3,
);

// 가장자리가 부드럽게 감소하는 정도 설정
spotLight.penumbra = 0.25;
```

### [`target`](https://threejs.org/docs/pages/SpotLight.html#target)

- **조명이 빛을 비추는 방향을 결정하는 `Object3D` 객체**
  - `SpotLight`는 조명과 `target`의 월드 위치를 기준으로 `target`을 향해 빛을 방출한다.
  - 기본적으로 `target`은 원점 `(0, 0, 0)`에 위치한다.
  - `target.position`을 변경하려면 `target`을 `Scene`에 추가해야 한다.

Three.js는 기본 자동 갱신 설정에서 렌더링할 때 `Scene`에 포함된 객체의 Transform Matrix(변환 행렬)를 갱신한다. `target`이 `Scene`에 포함되지 않으면 위치를 변경하더라도 월드 변환 행렬이 자동으로 갱신되지 않아 조명 방향에 반영되지 않을 수 있다.

```typescript
// 조명이 바라보는 목표 위치 변경
spotLight.target.position.x = -0.75;

// target을 Scene에 추가하여 변경한 목표 위치 반영
scene.add(spotLight.target);
```

**`angle`과 `penumbra`의 차이**

- `angle`: 빛이 얼마나 넓게 퍼지는지를 결정한다.
- `penumbra`: 빛의 가장자리가 얼마나 부드럽게 흐려지는지를 결정한다.

즉, `angle`은 **빛의 범위**, `penumbra`는 **빛의 경계가 부드러워지는 정도**를 제어한다.

## Performance

- **조명은 GPU에서 추가적인 계산을 수행하므로, 조명의 종류와 개수에 따라 렌더링 성능에 영향을 준다.**
  - 광원과 물체 사이의 거리, 빛이 들어오는 방향, 표면의 방향 등을 계산한다.
  - `SpotLight`는 물체가 빛의 원뿔 범위 안에 있는지도 계산한다.
  - [공식 매뉴얼](https://threejs.org/manual/pages/lights.html)에서도 조명이 추가될수록 렌더링 비용이 증가하므로 필요한 조명만 사용하는 것이 권장된다.
- 성능 최적화를 위해 **필요한 조명만 사용하고, 가능한 한 계산 비용이 낮은 조명을 선택하는 것이 좋다.**

**조명별 일반적인 성능 비용 (그림자 제외)**

- 낮은 비용
  - `AmbientLight`
  - `HemisphereLight`
- 중간 비용
  - `DirectionalLight`
  - `PointLight`
- 높은 비용
  - `SpotLight`
  - `RectAreaLight`

위 분류는 학습용 참고이며, 공식 문서가 보장하는 성능 순위는 아니다. 실제 성능 비용은 Material, 조명 개수, 렌더러, 그림자 설정 등에 따라 달라질 수 있다.

- 특히 **그림자를 활성화하면 추가적인 렌더링 작업이 발생하여 성능 비용이 크게 증가할 수 있다.**
  - [공식 매뉴얼](https://threejs.org/manual/pages/shadows.html)에 따르면 Shadow Map을 생성하기 위해 조명의 시점에서 물체를 추가로 렌더링한다.
  - `PointLight`의 Shadow Map은 여섯 방향을 렌더링해야 하므로, 그림자를 제외한 조명 계산 비용과 구분해야 한다.

---

## Baking

- **조명에 의해 만들어진 밝기와 그림자 등의 효과를 미리 계산하여 텍스처에 저장하는 기법**
  - Blender와 같은 3D 소프트웨어에서 조명 효과를 미리 계산할 수 있다.
  - 렌더링할 때마다 조명 효과를 실시간으로 계산하는 대신, 저장된 텍스처를 사용한다.
  - `MeshStandardMaterial`에서는 [`lightMap`](https://threejs.org/docs/pages/MeshStandardMaterial.html#lightMap)으로 미리 계산한 조명 데이터를 적용할 수 있다.
  - 실시간 조명 계산을 줄여 렌더링 성능을 개선할 수 있다.
- **베이킹된 조명 효과는 텍스처에 고정되므로 조명의 위치나 강도를 변경해도 자동으로 갱신되지 않는다.**
  - 조명이나 물체의 배치가 변경되면 베이킹을 다시 해야 할 수 있다.
  - 추가적인 텍스처가 필요하므로 메모리 사용량이 증가할 수 있다.
- 정적인 환경에 적합하며, 필요한 경우 실시간 조명과 함께 사용할 수도 있다.

---

## Helpers

- **조명의 위치, 방향, 범위 등을 시각적으로 확인할 수 있도록 도와주는 디버깅 도구**
  - 조명의 배치와 방향을 쉽게 확인하고 조절할 수 있다.
  - 조명마다 전용 Helper가 제공되며, 시각화하는 형태가 다르다.
- 주요 조명 Helper는 다음과 같다.
  - [`HemisphereLightHelper`](https://threejs.org/docs/pages/HemisphereLightHelper.html): 하늘과 지면의 색상 및 조명 방향을 구 형태로 표시한다.
  - [`DirectionalLightHelper`](https://threejs.org/docs/pages/DirectionalLightHelper.html): 조명의 위치와 빛의 방향을 표시한다.
  - [`PointLightHelper`](https://threejs.org/docs/pages/PointLightHelper.html): 조명의 위치를 구 형태로 표시한다.
  - [`SpotLightHelper`](https://threejs.org/docs/pages/SpotLightHelper.html): 빛이 퍼지는 원뿔 형태를 표시한다.
  - [`RectAreaLightHelper`](https://threejs.org/docs/pages/RectAreaLightHelper.html): 빛을 방출하는 직사각형 면을 표시한다.
- **Helper는 해당 조명 객체를 첫 번째 매개변수로 전달하여 생성한다.**
  - `HemisphereLightHelper`, `DirectionalLightHelper`의 두 번째 매개변수는 Helper의 크기(`size`)이다.
  - `PointLightHelper`의 두 번째 매개변수는 구 형태 Helper의 크기(`sphereSize`)이다.
  - `SpotLightHelper`, `RectAreaLightHelper`의 두 번째 매개변수는 Helper의 색상(`color`)이다.
- 일반적인 Helper는 `scene.add()`로 `Scene`에 추가한다.
  - 단, `RectAreaLightHelper`는 조명의 자식 객체로 추가해야 한다.

```typescript
import {
  HemisphereLightHelper,
  DirectionalLightHelper,
  PointLightHelper,
  SpotLightHelper,
} from 'three';

// HemisphereLight Helper 생성
const hemisphereLightHelper = new HemisphereLightHelper(
  hemisphereLight,
  0.2
);
scene.add(hemisphereLightHelper);

// DirectionalLight Helper 생성
const directionalLightHelper = new DirectionalLightHelper(
  directionalLight,
  0.2
);
scene.add(directionalLightHelper);

// PointLight Helper 생성
const pointLightHelper = new PointLightHelper(
  pointLight,
  0.2
);
scene.add(pointLightHelper);

// SpotLight Helper 생성
const spotLightHelper = new SpotLightHelper(spotLight);
scene.add(spotLightHelper);
```

### `RectAreaLightHelper`

- **`RectAreaLight`의 직사각형 광원 형태를 시각화하는 Helper**
  - Three.js의 기본 `three` 모듈에서 직접 가져오는 것이 아니라 별도의 Addon으로 제공된다.
  - `three/addons/helpers/RectAreaLightHelper.js`에서 가져와야 한다.
  - 다른 Helper와 달리 `scene.add()`가 아닌 `rectAreaLight.add()`로 조명의 자식 객체로 추가한다.

```typescript
import { RectAreaLightHelper } from 'three/addons/helpers/RectAreaLightHelper.js';

const rectAreaLightHelper = new RectAreaLightHelper(
  rectAreaLight
);

// RectAreaLight의 자식 객체로 추가
rectAreaLight.add(rectAreaLightHelper);
```

### [`update()`](https://threejs.org/docs/pages/SpotLightHelper.html#update)

- **조명의 위치, 방향 또는 속성이 변경되었을 때 Helper의 표시 상태를 갱신하는 메서드**
  - `HemisphereLightHelper`, `DirectionalLightHelper`, `PointLightHelper`, `SpotLightHelper`에서 사용할 수 있다.
  - `DirectionalLightHelper`, `SpotLightHelper`는 조명 또는 `target`의 위치나 조명 속성을 변경한 뒤 `update()`를 호출해야 한다.
  - `RectAreaLightHelper`는 별도의 `update()` 메서드를 제공하지 않으며, 조명의 자식 객체로 추가하여 사용한다.
  - 애니메이션으로 조명이 계속 움직인다면 렌더링 루프에서 `update()`를 호출할 수 있다.

```typescript
// 조명이 바라보는 목표 위치 변경
spotLight.target.position.set(-0.75, 0, 0);

// 월드 변환 행렬 갱신
scene.updateMatrixWorld(true);

// Helper 갱신
spotLightHelper.update();
```

---

## 조명별 특징 비교

| 조명               | 빛의 형태                                | 거리 감쇠 | 그림자 생성 | 주요 조절 속성                            |
| ------------------ | ---------------------------------------- | --------- | ----------- | ----------------------------------------- |
| `AmbientLight`     | 방향 없는 균일한 조명                    | 없음      | 불가        | `color`, `intensity`                      |
| `HemisphereLight`  | 하늘·지면 방향에 따라 색상이 변하는 조명 | 없음      | 불가        | `color`, `groundColor`, `intensity`       |
| `DirectionalLight` | 평행하게 진행하는 방향성 조명            | 없음      | 가능        | `position`, `target`, `intensity`         |
| `PointLight`       | 한 점에서 모든 방향으로 퍼지는 조명      | 있음      | 가능        | `position`, `distance`, `decay`           |
| `RectAreaLight`    | 직사각형 면에서 방출되는 조명            | 있음      | 불가        | `width`, `height`, `rotation`             |
| `SpotLight`        | 한 점에서 원뿔 형태로 퍼지는 조명        | 있음      | 가능        | `target`, `angle`, `penumbra`, `distance` |

> 그림자 생성 가능 여부는 해당 조명이 기능을 지원하는지를 나타낸다. 실제 그림자를 보이려면 렌더러, 조명, 물체에 그림자 관련 속성을 별도로 설정해야 한다.
