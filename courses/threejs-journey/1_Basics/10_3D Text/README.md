# 3D Text

- Three.js에서는 [`TextGeometry`](https://threejs.org/docs/pages/TextGeometry.html) 클래스를 사용하여 입체적인 3D 텍스트를 생성할 수 있다.
  - `TextGeometry`는 텍스트의 3D 형태를 나타내는 Geometry를 생성하며, `Material`과 결합하여 `Mesh`로 사용할 수 있다.
- `TextGeometry`를 사용하려면 [`Font`](https://threejs.org/docs/pages/Font.html) 객체가 필요하다.
  - 일반적으로 Typeface JSON 형식의 Font 데이터를 `FontLoader`로 불러와 사용한다.

## How to get a typeface font

- `TextGeometry`에서 사용할 Typeface JSON 형식의 Font 데이터를 가져오는 방법은 여러 가지가 있다.

### 폰트 변환하기

- [Facetype.js](https://gero3.github.io/facetype.js)와 같은 변환 도구를 사용하면 기존 Font 파일을 Typeface JSON 형식으로 변환할 수 있다.

### Three.js에서 제공하는 폰트 사용하기

- Three.js는 `TextGeometry`에서 사용할 수 있는 Typeface JSON 형식의 Font 파일을 예제 리소스로 제공한다.
  - [`FontLoader`](https://threejs.org/docs/pages/FontLoader.html) 클래스를 사용하여 해당 파일을 불러올 수 있다.

```typescript
import { FontLoader } from 'three/addons/loaders/FontLoader.js';

const fontLoader = new FontLoader();

fontLoader.load(
  'https://threejs.org/examples/fonts/helvetiker_regular.typeface.json',
  (font) => {
    // 폰트 로드 완료
    // TextGeometry 생성 시 font 옵션에 전달
  }
);
```

## Load the font

- Typeface JSON 형식의 Font 파일을 불러오려면 [`FontLoader`](https://threejs.org/docs/pages/FontLoader.html) 클래스를 사용한다.
  - [`load()`](https://threejs.org/docs/pages/FontLoader.html#load) 메서드를 통해 Typeface JSON 형식의 Font 파일을 비동기적으로 불러올 수 있다.
    - **첫 번째 인자(`url`)**: Font 파일의 URL
    - **두 번째 인자(`onLoad`)**: Font 로딩이 완료되면 실행되는 `onLoad` Callback 함수
      - 로딩이 완료되면 `onLoad` Callback의 `font` 인자로 `Font` 객체가 전달된다.

```typescript
import { FontLoader } from 'three/addons/loaders/FontLoader.js';

const fontLoader = new FontLoader();

fontLoader.load(
  './static/fonts/helvetiker_regular.typeface.json',
  (font) => {
    console.log('loaded');
    console.log(font);
  }
);
```

### `FontLoader`와 `TextureLoader`의 차이

- `FontLoader`는 이전에 사용한 `TextureLoader`와 비슷한 방식으로 동작한다.
  - 두 Loader 모두 파일을 비동기적으로 불러오지만, `load()`의 반환값에는 차이가 있다.
- `TextureLoader.load()`는 `Texture` 객체를 즉시 반환하므로, 이미지 로딩이 완료되기 전에도 Material에 전달할 수 있다.
- 반면 `FontLoader.load()`는 `undefined`를 반환한다.
  - 로딩이 완료되면 `onLoad` Callback의 인자로 전달되는 `Font` 객체를 사용해야 한다.

### [`loadAsync()`](https://threejs.org/docs/pages/Loader.html#loadAsync)

- 부모 클래스인 [`Loader`](https://threejs.org/docs/pages/Loader.html)에서 제공하는 메서드
  - `TextureLoader`와 `FontLoader` 모두 사용할 수 있다.
- 비동기 로딩이 완료되면 로드된 객체로 이행되는 `Promise`를 반환한다.
  - `FontLoader`에서는 `Font` 객체를, `TextureLoader`에서는 `Texture` 객체를 반환한다.
- `await`로 로딩 완료를 기다리면, Callback을 직접 작성하지 않고도 객체를 받아 사용할 수 있다.

```typescript
import { FontLoader } from 'three/addons/loaders/FontLoader.js';

const fontLoader = new FontLoader();

const font = await fontLoader.loadAsync(
  'https://threejs.org/examples/fonts/helvetiker_regular.typeface.json',
);

console.log('loaded');
console.log(font);
```

## Create the geometry

- 3D 텍스트를 생성하려면 [`TextGeometry`](https://threejs.org/docs/pages/TextGeometry.html) 클래스를 사용한다.
  - 텍스트 문자열과 옵션 객체를 전달하여 3D Geometry를 생성한다.

```typescript
import { TextGeometry } from 'three/addons/geometries/TextGeometry.js';
import { FontLoader } from 'three/addons/loaders/FontLoader.js';

const fontLoader = new FontLoader();

const font = await fontLoader.loadAsync(
  'https://threejs.org/examples/fonts/helvetiker_regular.typeface.json',
);

const textGeometry = new TextGeometry('Kyoungah', {
  font,
  size: 0.5, // 텍스트 크기
  depth: 0.2, // 텍스트 두께
  curveSegments: 12, // 텍스트 곡선을 얼마나 부드럽게 표현할지 결정하는 값
  bevelEnabled: true, // 베벨 적용 여부
  bevelThickness: 0.03, // 텍스트 두께 방향의 베벨 깊이
  bevelSize: 0.02, // 텍스트 윤곽선에서 베벨이 확장되는 거리
  bevelOffset: 0, // 텍스트 윤곽선에서 베벨이 시작되는 위치를 조정하는 거리
  bevelSegments: 5, // 베벨을 구성하는 세그먼트 수
});
```

- **Bevel(베벨)**: 물체의 날카로운 모서리를 비스듬하게 깎거나 둥글게 처리하는 방식
  - 3D 텍스트에서는 글자의 앞·뒷면과 옆면이 만나는 테두리에 적용한다.
  - 조명과 Material에 따라 Bevel 부분에 빛이 반사되어 글자의 입체감이 더 잘 드러날 수 있다.
- `TextGeometry`는 많은 삼각형(Polygon)으로 구성되므로, 텍스트가 길거나 Segment 수가 많을수록 생성 비용이 커질 수 있다.
  - 불필요한 재생성을 피하고, `curveSegments`와 `bevelSegments` 값을 조절하여 Polygon 수를 줄이는 것이 좋다.
    - **Low Poly(로우 폴리)**: 적은 수의 Polygon으로 3D 모델을 구성하는 방식
  - 다만 Segment 수를 줄이면 곡선과 Bevel이 각져 보일 수 있으므로, 원하는 디테일을 유지하는 범위에서 조절해야 한다.

## Center the text

### Bounding

![bounding](./images/1.png)

- **Bounding**: Geometry가 3D 공간에서 차지하는 범위를 나타내는 정보
  - Box(박스) 또는 Sphere(구) 형태로 표현할 수 있다.
  - **Bounding Box(바운딩 박스)**: 각 축의 최소·최대 좌표를 기준으로 Geometry를 감싸는 Box
  - **Bounding Sphere(바운딩 구)**: Geometry를 감싸는 Sphere

#### 1. 바운딩 박스 계산하기

- Three.js는 필요한 경우 Geometry를 감싸는 [Bounding Sphere](https://threejs.org/docs/pages/BufferGeometry.html#boundingSphere)를 자동으로 계산한다.
- 반면 [Bounding Box](https://threejs.org/docs/pages/BufferGeometry.html#boundingBox)는 자동으로 계산되지 않으므로, 필요한 경우 직접 계산해야 한다.
  - 여기서는 텍스트의 중심을 구하기 위해 `computeBoundingBox()`를 사용한다.

```typescript
// 생략

textGeometry.computeBoundingBox();

// 계산된 Bounding Box 확인
console.log(textGeometry.boundingBox);
```

- `computeBoundingBox()`는 계산 결과를 반환하는 대신, Geometry의 `boundingBox` 속성을 `Box3` 객체로 갱신한다.
  - `Box3` 객체에는 다음 두 가지 속성이 있다.
    - `min`: Bounding Box의 최소 좌표
    - `max`: Bounding Box의 최대 좌표
  - Bevel 등의 영향으로 `min`의 각 축 좌표가 0이 아닐 수 있다.

#### 2. Geometry의 위치 이동하기

- Bounding Box의 최소·최대 좌표를 이용하면 Geometry의 중심을 계산할 수 있다.
  - 각 축의 중심 좌표는 `(min + max) / 2`로 계산한다.
  - `Mesh`를 이동하는 대신 Geometry 자체를 이동하여 중심을 로컬 원점 `(0, 0, 0)`에 맞춘다.
    - 이렇게 하면 `Mesh`의 위치를 변경하지 않고 텍스트를 중앙 정렬할 수 있다.
  - `translate()` 메서드를 사용하여 Geometry를 이동한다.

```typescript
// 생략

textGeometry.computeBoundingBox();

const boundingBox = textGeometry.boundingBox;

if (boundingBox) {
  const { min, max } = boundingBox;

  textGeometry.translate(
    -(min.x + max.x) * 0.5,
    -(min.y + max.y) * 0.5,
    -(min.z + max.z) * 0.5,
  );
}
```

### [`center()`](https://threejs.org/docs/pages/BufferGeometry.html#center)

- 내부에서 Bounding Box를 계산하고, 그 중심이 Geometry의 로컬 원점 `(0, 0, 0)`에 오도록 이동시키는 메서드
  - `Mesh`의 위치는 변경하지 않는다.
  - Bevel을 포함한 Geometry의 전체 범위를 기준으로 중앙 정렬하므로, Bevel 값을 별도로 보정할 필요가 없다.
- 앞에서 직접 `translate()`로 중앙 정렬하는 방식 대신 사용할 수 있다.

```typescript
// 생략

textGeometry.center();
```

## Add a matcap material

- 이전에 배운 MeshMatcapMaterial을 사용하여 3D 텍스트에 Matcap 텍스처를 적용한다.
  - Matcap 텍스처는 [Matcaps 저장소](https://github.com/nidorx/matcaps) 등에서 구할 수 있다.

```typescript
import {
  TextureLoader,
  MeshMatcapMaterial,
  SRGBColorSpace,
} from 'three';

const textureLoader = new TextureLoader();

const matcapTexture = textureLoader.load('/textures/matcaps/1.png');
matcapTexture.colorSpace = SRGBColorSpace;

const material = new MeshMatcapMaterial({
  matcap: matcapTexture,
});
```

## Add objects

- 3D 텍스트 주변에 여러 개의 도넛 모양 객체를 배치한다.
  - TorusGeometry를 사용하여 도넛 모양의 Geometry를 생성한다.

```typescript
import { Mesh, MeshMatcapMaterial, TorusGeometry } from 'three';

for (let i = 0; i < 100; i++) {
  const donutGeometry = new TorusGeometry(0.3, 0.2, 20, 45);
  const donutMaterial = new MeshMatcapMaterial({ matcap: matcapTexture });
  const donut = new Mesh(donutGeometry, donutMaterial);

  // 위치: 약 -5 ~ 5
  donut.position.x = (Math.random() - 0.5) * 10;
  donut.position.y = (Math.random() - 0.5) * 10;
  donut.position.z = (Math.random() - 0.5) * 10;

  // 회전: 0 ~ π (180도)
  donut.rotation.x = Math.random() * Math.PI;
  donut.rotation.y = Math.random() * Math.PI;

  // 크기: 0 ~ 1
  // 크기를 설정할 때는 X, Y, Z축에 동일한 값을 적용하여 도넛의 비율을 유지한다.
  const scale = Math.random();
  donut.scale.set(scale, scale, scale);

  scene.add(donut);
}
```

## Optimize

- 반복문 안에서 매번 새로운 Geometry와 Material을 생성하면 불필요한 메모리 사용과 생성 비용이 발생할 수 있다.
  - 동일한 형태의 객체는 하나의 Geometry를 여러 Mesh에서 재사용할 수 있다.
  - 동일한 재질을 사용하는 객체는 하나의 Material을 여러 Mesh에서 재사용할 수 있다.
- 따라서 Geometry와 Material을 반복문 밖에서 한 번만 생성하고 재사용하는 것이 좋다.
  - 모든 도넛은 동일한 형태이므로 하나의 TorusGeometry를 공유한다.
  - 텍스트와 도넛은 동일한 재질을 사용하므로 하나의 MeshMatcapMaterial을 공유한다.
  - Geometry와 Material을 공유하더라도 각 Mesh의 위치, 회전, 크기는 개별적으로 설정할 수 있다.


```typescript
import { Mesh, TorusGeometry } from 'three';

// 앞에서 생성한 textGeometry와 material 재사용

// 텍스트 생성
const text = new Mesh(textGeometry, material);
scene.add(text);

// 도넛 Geometry는 한 번만 생성
const donutGeometry = new TorusGeometry(0.3, 0.2, 20, 45);

for (let i = 0; i < 100; i++) {
  // Geometry와 Material 재사용
  const donut = new Mesh(donutGeometry, material);

  // 위치
  donut.position.x = (Math.random() - 0.5) * 10;
  donut.position.y = (Math.random() - 0.5) * 10;
  donut.position.z = (Math.random() - 0.5) * 10;

  // 회전
  donut.rotation.x = Math.random() * Math.PI;
  donut.rotation.y = Math.random() * Math.PI;

  // 크기
  const scale = Math.random();
  donut.scale.set(scale, scale, scale);

  scene.add(donut);
}
```

- Geometry와 Material을 재사용하면 중복 생성을 방지하여 메모리 사용과 초기 생성 비용을 줄일 수 있다.
  - 다만 각각의 Mesh는 별도로 렌더링되므로, Geometry와 Material을 공유한다고 해서 Draw Call 수가 자동으로 줄어드는 것은 아니다.
  - **Draw Call**: 객체를 화면에 그리도록 요청하는 명령
