### 상황 공유

ai 파트가 개발한 eye-stretch-page 를 브랜치 바꿔서 pnpm i -> pnpm run dev 후부터 시작된 module can not found 오류   
그 전까지 1인 개발이었어서 이런 상황이 발생하지 않았었었다 ... 이런 에러를 마주할 수 있게 되어 운이 좋았다.   

이참에 pnpm 도 정리해보자!   


<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/b01ad71d-730d-43d9-afa1-0dfc789967dc" />
이렇게 다음과 같이 갑자기 의존성 관련한 오류가 발생함 (cannot find module)

### 해결 방안 
⇒ 어떻게 해결했는가?? : 범위를 `^19.2.0` → `19.2.3` 으로 고정 뒤 재설치

npm : 패키지를 프로젝트의 `node_modules/` 아래에 실제로 복사해 둠.

pnpm

- 실제 패키지는 전역 스토어에 저장되고,
- 프로젝트의 `node_modules`는 스토어로 가는 링크 중심이다. 

현재 모노레포 기준으로 확인해봤을 때, package 가 여러개 있는 프로젝트 상황에서 pnpm i 시 루트의 node_modules/.pnpm 에 원본 모듈이 저장되어 있는 것을 확인할 수 있다.   

<img width="670" height="820" alt="image" src="https://github.com/user-attachments/assets/936d2622-4478-492b-be7e-06a7b35eef36" />


문제 원인 : 링크가 가리키는 스토어 엔트리가 깨지면 모듈 전체가 없는 것처럼 보인다.


사실 범위 고정은 근본적인 해결 방법은 아니다.  
해당 오류 발생 원인은 스토어 링크가 불일치하기 때문에 발생한 것이기 때문에, 고정 후 재설치하여 스토어 / 링크가 동기화 되어 문제를 해결한 것이다.   

하지만 범위 고정 시 여러 명이 pnpm i 후 pnpm-lock.yaml 의 스냅샷까지 올리는 상황에서 범위 고정 시 모두가 같은 node_modules 를 미리 install 하고 cache 도 맞지 않을 가능성이 낮아지기 때문에 이런 문제를 예방할 수 있어서 유용하다.   
