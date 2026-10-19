# 3D Text

- Three.js에서는 `TextGeometry` 클래스를 사용하여 입체적인 3D 텍스트를 생성할 수 있다.
  - `TextGeometry`는 텍스트를 `Geometry`로 생성하므로, `Material`과 결합하여 `Mesh`로 사용할 수 있다.
- `TextGeometry`를 사용하려면 `Font` 객체가 필요하다.
  - 일반적으로 Typeface JSON 형식의 폰트 데이터를 `FontLoader`로 불러와 사용한다.

## How to get a typeface font

- `TextGeometry`에서 사용할 Typeface JSON 형식의 폰트 데이터를 가져오는 방법은 여러 가지가 있다.

### 폰트 변환하기

- [Facetype.js](https://gero3.github.io/facetype.js)와 같은 변환 도구를 사용하면 기존 폰트 파일을 Typeface JSON 형식으로 변환할 수 있다.

### Three.js에서 제공하는 폰트 사용하기

- Three.js는 `TextGeometry`에서 사용할 수 있는 Typeface JSON 형식의 폰트 파일을 예제 리소스로 제공한다.
  - `FontLoader`를 사용하여 해당 파일을 불러올 수 있다.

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
- `load()` 메서드를 통해 Typeface JSON 형식의 폰트 파일을 비동기적으로 불러올 수 있다.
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

### `TextureLoader`와의 차이

- `FontLoader`는 이전에 사용한 `TextureLoader`와 비슷한 방식으로 동작한다.
  - 두 로더 모두 파일을 비동기적으로 불러오지만, `load()`의 반환값에는 차이가 있다.
- `TextureLoader.load()`는 `Texture` 객체를 즉시 반환하므로, 이미지 로딩이 완료되기 전에도 머티리얼에 전달할 수 있다.
- 반면 `FontLoader.load()`는 `Font` 객체를 반환하지 않는다.
  - 로딩이 완료되면 `onLoad` 콜백의 인자로 `Font` 객체를 전달받아 사용한다.

### `loadAsync()`

- `loadAsync()`는 `Promise`를 반환한다.
  - `await`로 로딩 완료를 기다리면, 콜백을 직접 작성하지 않고도 `Font` 객체를 받아 사용할 수 있다.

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

- 3D Text를 생성하려면 **[`TextGeometry`](https://threejs.org/docs/?q=TextGeometry#TextGeometry)**를 사용해야한다.

```typescript
import { TextGeometry } from 'three/addons/geometries/TextGeometry.js';

const fontLoader = new FontLoader();

const font = await fontLoader.loadAsync(
  'https://threejs.org/examples/fonts/helvetiker_regular.typeface.json',
);

const textGeometry = new TextGeometry('Kyoungah', {
  font,
  size: 0.5, // font 크기
  depth: 0.2, // font 두꼐
  curveSegments: 12, // font 곡선을 얼마나 부드럽게 표현할지 결정하는 값
  bevelEnabled: true, // font 모서리를 둥글게 다듬는 기능을 활성화할지 결정
  bevelThickness: 0.03, // 모서리를 둥글게 처리하는 부분의 깊이
  bevelSize: 0.02, // 모서리를 둥글게 처리하는 부분의 크기
  bevelOffset: 0, // 글자의 윤곽에서 베벨이 시작되는 위치를 조정하는 값
  bevelSegments: 5, // 둥글게 처리한 모서리를 얼마나 부드럽게 표현할지 결정
});

```

- **Text Geometry**를 생성하는 작업은 컴퓨터 입장에서 시간도 오래 걸리고 처리도 까다로운 작업이다.
  - 따라서 **Text Geometry**를 너무 자주 생성하지 않도록 주의하고, `curveSegments`와 `bevelSegments` 속성 값을 줄여 가능한 Low Poly 상태를 유지 하는 것이 좋다.
    - **Low Poly** : 적은 수의 폴리곤(주로 삼각형)으로 3D 모델을 구성하는 방식

## Center the text

## Add a matcap material

## Add objects

## Optimize
