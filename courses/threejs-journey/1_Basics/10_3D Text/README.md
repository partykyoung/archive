# 3D Text

- Three.js에서는 `TextGeometry` 클래스를 사용하여 입체적인 3D Text를 생성할 수 있다.
  - `TextGeometry`는 Text를 `Geometry`로 생성하므로, `Material`과 결합하여 `Mesh`로 사용할 수 있다.
- `TextGeometry`를 사용하려면 `Font` 객체가 필요하다.
  - 일반적으로 Typeface JSON 형식의 Font 데이터를 `FontLoader`로 불러와 사용한다.

## How to get a typeface font

- `TextGeometry`에서 사용할 Typeface JSON 형식의 Font 데이터를 가져오는 방법은 여러 가지가 있다.

### Font 변환하기

- [Facetype.js](https://gero3.github.io/facetype.js)와 같은 변환 도구를 사용하면 기존 Font 파일을 Typeface JSON 형식으로 변환할 수 있다.

### Three.js에서 제공하는 Font 사용하기

- Three.js는 `TextGeometry`에서 사용할 수 있는 Typeface JSON 형식의 Font 파일을 예제 리소스로 제공한다.
  - `FontLoader`를 사용하여 해당 파일을 불러올 수 있다.

```typescript
import { FontLoader } from "three/addons/loaders/FontLoader.js";

const fontLoader = new FontLoader();

fontLoader.load(
  "https://threejs.org/examples/fonts/helvetiker_regular.typeface.json",
  (font) => {
    // Font 로드 완료
    // TextGeometry 생성 시 font 옵션에 전달
  }
);
```

## Load the font

- Typeface JSON 형식의 Font 파일을 불러오려면 [`FontLoader`](https://threejs.org/docs/pages/FontLoader.html) 클래스를 사용한다.
- `load()` 메서드를 통해 Typeface JSON 형식의 Font 파일을 비동기적으로 불러올 수 있다.
  - **첫 번째 인자(`url`)**: Font 파일의 URL
  - **두 번째 인자(`onLoad`)**: Font 로딩이 완료되면 실행되는 Callback 함수
- 로딩이 완료되면 `onLoad` Callback의 `font` 인자로 `Font` 객체가 전달된다.

```typescript
import { FontLoader } from "three/addons/loaders/FontLoader.js";

const fontLoader = new FontLoader();

fontLoader.load(
  "./static/fonts/helvetiker_regular.typeface.json",
  (font) => {
    console.log("loaded");
    console.log(font);
  }
);
```

### TextureLoader와의 차이

- FontLoader는 이전에 사용한 TextureLoader와 비슷한 방식으로 동작한다.
- TextureLoader.load()는 Texture 객체를 즉시 반환하므로, 이미지 로딩이 완료되기 전에도 Material에 전달할 수 있다.
- 반면 FontLoader.load()는 Font 객체를 즉시 반환하지 않는다.
  - 따라서 Font를 사용하는 코드는 로딩이 완료된 후 실행되는 onLoad Callback 내부에 작성해야 한다.

### loadAsync()

- loadAsync()를 사용하여 await를 사용하면 Callback 내부에 코드를 작성하지 않고도 Font 객체를 전달받을 수 있다.

```typescript
import { FontLoader } from 'three/addons/loaders/FontLoader.js';

const fontLoader = new FontLoader();

const font = fontLoader.loadAsync(
  './static/fonts/helvetiker_regular.typeface.json'
);

console.log('loaded');
console.log(font);
```

## Create the geometry

## Center the text

## Add a matcap material

## Add objects

## Optimize
