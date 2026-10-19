# 3D Text

- Three.js에서는 **`TextGeometry`** 클래스를 사용하여 3D Text를 생성할 수 있다.
  - **`TextGeometry`** 를 사용하려면 Font를 지정해야 한다.
  - Font는 **Typeface**라는 특정 JSON 형식으로 제공되어야 한다.

## How to get a typeface font

- **`TextGeometry`** 에서 사용할 Typeface 형식의 Font를 가져오는 방법은 여러 가지가 있다.

### Font 변환하기

- [Facetype.js](https://gero3.github.io/facetype.js)와 같은 변환 도구를 사용하면 기존 Font 파일을 Typeface 형식으로 변환할 수 있다.

### Three.js에서 제공하는 Font 사용하기

- Three.js는 **`TextGeometry`** 에서 사용할 수 있는 Typeface 형식의 Font를 공식적으로 제공한다.

```typescript
import { FontLoader } from 'three';

const fontLoader = new FontLoader();

fontLoader.load(
  "https://threejs.org/examples/fonts/helvetiker_regular.typeface.json",
  (font) => {
    // 폰트 사용
  }
);
```

## Load the font

- Typeface Font를 불러오려면 **[`FontLoader`](https://threejs.org/doc)** 클래스를 사용해야 한다.
- `load()` 메서드를 사용하여 Typeface Font 파일을 비동기적으로 불러올 수 있다.
  - 첫 번째 인자: Font 파일의 URL.
  - 두 번째 인자: Font 로딩이 완료되면 실행할 onLoad Callback.
- Font 로딩이 완료되면 onLoad Callback의 font 인자로 로드된 Font 객체를 전달받는다.

```typescript
import { FontLoader } from 'three/addons/loaders/FontLoader.js';

const fontLoader = new FontLoader();

fontLoader.load(
  './static/fonts/helvetiker_regular.typeface.json',
  (font) => {
    console.log('loaded');
    console.log(font);
  },
);

```

## Create the geometry

## Center the text

## Add a matcap material

## Add objects

## Optimize
