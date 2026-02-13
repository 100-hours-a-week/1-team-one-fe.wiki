useLayoutEffect -> 브라우저가 화면 페인팅 하기 전에 실행되는 useEffect 임. 


useLayoutEffect vs useEffect 
useEffect - 브라우저 렌더링 이후에 진행 
useLayoutEffect - 렌더링 이전에 진행 
주로 레이아웃 계산을 위해서 사용한다. 

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/1d677761-c5a2-4c89-a223-9c5823474f27" />

공식문서에 의하면 성능이 저하될 수 있다고 하니 꼭 필요할 때 제외하고는 사용하지 말자. 