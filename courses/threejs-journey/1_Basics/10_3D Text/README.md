# 3D Text

- Three.js에서는 [`TextGeometry`](https://threejs.org/docs/pages/TextGeometry.html) 클래스를 사용하여 입체적인 3D 텍스트를 생성할 수 있다.
  - `TextGeometry`는 텍스트의 3D 형태를 나타내는 지오메트리를 생성하며, [`Material`](https://threejs.org/docs/pages/Material.html)과 결합하여 [`Mesh`](https://threejs.org/docs/pages/Mesh.html)로 사용할 수 있다.
- `TextGeometry`를 사용하려면 [`Font`](https://threejs.org/docs/pages/Font.html) 객체가 필요하다.
  - 일반적으로 Typeface JSON 형식의 폰트 데이터를 `FontLoader`로 불러와 사용한다.

## How to get a typeface font

- `TextGeometry`에서 사용할 Typeface JSON 형식의 폰트 데이터를 가져오는 방법은 여러 가지가 있다.

### 폰트 변환하기

- [Facetype.js](https://gero3.github.io/facetype.js)와 같은 변환 도구를 사용하면 기존 폰트 파일을 Typeface JSON 형식으로 변환할 수 있다.

### Three.js에서 제공하는 폰트 사용하기

- Three.js는 `TextGeometry`에서 사용할 수 있는 Typeface JSON 형식의 폰트 파일을 예제 리소스로 제공한다.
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

- Typeface JSON 형식의 폰트 파일을 불러오려면 [`FontLoader`](https://threejs.org/docs/pages/FontLoader.html) 클래스를 사용한다.
  - [`load()`](https://threejs.org/docs/pages/FontLoader.html#load) 메서드를 통해 Typeface JSON 형식의 폰트 파일을 비동기적으로 불러올 수 있다.
    - **첫 번째 인자(`url`)**: 폰트 파일의 URL
    - **두 번째 인자(`onLoad`)**: 폰트 로딩이 완료되면 실행되는 `onLoad` 콜백 함수
      - 로딩이 완료되면 `onLoad` 콜백의 `font` 인자로 `Font` 객체가 전달된다.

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

- `FontLoader`는 이전에 사용한 [`TextureLoader`](https://threejs.org/docs/pages/TextureLoader.html)와 비슷한 방식으로 동작한다.
  - 두 로더 모두 파일을 비동기적으로 불러오지만, `load()`의 반환값에는 차이가 있다.
- [`TextureLoader.load()`](https://threejs.org/docs/pages/TextureLoader.html#load)는 [`Texture`](https://threejs.org/docs/pages/Texture.html) 객체를 즉시 반환하므로, 이미지 로딩이 완료되기 전에도 머티리얼에 전달할 수 있다.
- 반면 [`FontLoader.load()`](https://threejs.org/docs/pages/FontLoader.html#load)는 `undefined`를 반환한다.
  - 로딩이 완료되면 `onLoad` 콜백의 인자로 전달되는 `Font` 객체를 사용해야 한다.

### [`loadAsync()`](https://threejs.org/docs/pages/Loader.html#loadAsync)

- 부모 클래스인 [`Loader`](https://threejs.org/docs/pages/Loader.html)에서 제공하는 메서드
  - `TextureLoader`와 `FontLoader` 모두 사용할 수 있다.
- 비동기 로딩이 완료되면 로드된 객체로 이행되는 `Promise`를 반환한다.
  - `FontLoader`에서는 `Font` 객체를, `TextureLoader`에서는 `Texture` 객체를 반환한다.
- `await`로 로딩 완료를 기다리면, 콜백을 직접 작성하지 않고도 객체를 받아 사용할 수 있다.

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

- 3D 텍스트를 생성하려면 [`TextGeometry`](https://threejs.org/docs/?q=TextGeometry#TextGeometry)를 사용해야 한다.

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

- 텍스트가 길거나 세그먼트 수가 많을수록 `TextGeometry` 생성 비용이 커질 수 있다.
  - 불필요한 재생성을 피하고, 원하는 모양을 유지하는 범위에서 `curveSegments`와 `bevelSegments` 값을 조절하는 것이 좋다.
  - 세그먼트 수를 줄이면 폴리곤 수가 줄어드는 대신 곡선과 베벨이 각져 보일 수 있다.
    - **로우 폴리(Low Poly)**: 적은 수의 폴리곤(주로 삼각형)으로 3D 모델을 구성하는 방식

> **베벨(bevel)**은 물체의 날카로운 모서리를 비스듬하게 깎아내는 처리이다.
>
> - 책상 모서리를 살짝 깎아 날카롭지 않게 만드는 것을 떠올리면 이해하기 쉽다.
> - 3D 텍스트에서는 글자의 앞·뒷면과 옆면이 만나는 테두리에 적용한다.
>   - 이 부분에 빛이 반사되면서 글자의 입체감이 더 잘 드러난다.

## Center the text

### Bounding

- **Bounding**: Geometry가 공간에서 얼마나 많은 영역을 차지하고 있는지 알려주는 정보
  - 박스(Box) 또는 구(Sphere) 형태로 표현할 수 있다.

#### 1. 바운딩 박스 계산하기

- Three.js는 필요할 때 물체를 감싸는 구를 자동으로 계산한다. 이를 **[바운딩 구(Bounding Sphere)](https://threejs.org/docs/pages/BufferGeometry.html#boundingSphere)**라고 한다.
- 여기서는 각 축의 최소·최대 좌표를 이용해 텍스트의 중심을 구하기 위해 **[바운딩 박스(Bounding Box)](https://threejs.org/docs/pages/BufferGeometry.html#boundingBox)**를 직접 계산한다.

```typescript
// 생략

textGeometry.computeBoundingBox();

// Geometry의 boundingBox 속성을 통해 계산된 바운딩 박스를 확인할 수 있다.
console.log(textGeometry.boundingBox);
```

- [`computeBoundingBox()`](https://threejs.org/docs/pages/BufferGeometry.html#computeBoundingBox)는 계산 결과를 반환하는 대신, Geometry의 [`boundingBox`](https://threejs.org/docs/pages/BufferGeometry.html#boundingBox) 속성을 [`Box3`](https://threejs.org/docs/pages/Box3.html) 객체로 갱신한다. 이 객체에는 다음 두 가지 속성이 있다.
  - [`max`](https://threejs.org/docs/pages/Box3.html#max): 바운딩 박스의 최대 좌표
  - [`min`](https://threejs.org/docs/pages/Box3.html#min): 바운딩 박스의 최소 좌표
    - `bevelThickness`와 `bevelSize`의 영향 때문에 `min` 속성의 값은 0이 아니다.

#### 2. Geometry의 위치 이동하기

- 이제 Geometry의 크기를 알게 되었으므로 객체의 위치를 이동할 수 있다.
  - `Mesh`를 이동하는 대신 Geometry 자체를 이동한다.
    - 이렇게 하면 `Mesh`의 위치를 바꾸지 않고, `Mesh`의 로컬 원점을 기준으로 텍스트 Geometry를 이동할 수 있다.
    - `computeBoundingBox()`를 호출한 직후, Geometry의 [`translate()`](https://threejs.org/docs/pages/BufferGeometry.html#translate) 메서드를 사용할 수 있다.

```typescript
// 각 축의 최대 좌표에 0.5를 곱한 값을 빼서, 텍스트를 중앙 방향으로 이동시킨다.

textGeometry.translate(
  -textGeometry.boundingBox.max.x * 0.5,
  -textGeometry.boundingBox.max.y * 0.5,
  -textGeometry.boundingBox.max.z * 0.5,
);
```

#### 3. 베벨 값을 고려해 더 정확하게 중앙 정렬하기

```typescript
// 더욱 정확하게 중앙에 배치하고 싶다면, bevelSize 값인 0.02도 빼주어야 한다.
textGeometry.translate(
  -(textGeometry.boundingBox.max.x - 0.02) * 0.5, // bevelSize 빼기
  -(textGeometry.boundingBox.max.y - 0.02) * 0.5, // bevelSize 빼기
  -(textGeometry.boundingBox.max.z - 0.03) * 0.5, // bevelThickness 빼기
);
```

### [`center()`](https://threejs.org/docs/pages/BufferGeometry.html#center)

- `center()`는 내부에서 바운딩 박스를 계산하고, 그 중심이 Geometry의 로컬 원점 `(0, 0, 0)`에 오도록 Geometry를 이동한다.
  - `Mesh`의 위치는 변경하지 않는다.
- 앞에서 직접 `translate()`로 중앙 정렬하는 방식 대신 사용할 수 있다.

```typescript
// 생략

textGeometry.center();
```

## Add a matcap material

## Add objects

## Optimize
