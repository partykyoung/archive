# First Three.js Project

## Scene

- 3D 공간에 배치되는 객체들을 관리하는 최상위 컨테이너.
- Mesh, Light, Group 등 다양한 객체를 추가할 수 있다.
- 객체들을 부모-자식 관계의 트리 구조(Scene Graph)로 관리한다.
  - 자식 객체의 위치, 회전, 크기 등은 부모 객체의 변환을 기준으로 적용된다.
- Renderer는 Scene과 Camera를 전달받아 카메라에 보이는 장면을 렌더링한다.

```
import { Scene } from "three";

const scene = new Scene();
```

