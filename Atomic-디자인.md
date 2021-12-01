### 참고 링크
[리액트 어플리케이션 구조 - 아토믹 디자인](https://ui.toast.com/weekly-pick/ko_20200213)
[Atomic Design Pattern이 뭐지?](https://zoomkoding.github.io/%EB%94%94%EC%9E%90%EC%9D%B8%ED%8C%A8%ED%84%B4/%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC%EC%BA%A0%ED%94%84/2020/07/09/atomic-design-pattern.html)
[Atomic Design으로 todo 만들기](https://velog.io/@thsoon/%EC%93%B8%EB%95%8C%EC%97%86%EC%9D%B4-%EA%B3%A0%ED%80%84%EC%9D%B8-%ED%88%AC%EB%91%90%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%A7%8C%EB%93%A4%EA%B8%B0-FE-2.-%EB%B7%B0-%EC%84%A4%EA%B3%84)


### 장점
- 재사용성이 높다.
- 컴포넌트 하나 하나에 책임을 실을 수 있다.
    
### 단점
    
- 파일이 많아진다.
    
Container-Presentational Components Pattern이 존재하지만, Hook의 발달로 지양하게 되었다.
그렇다고 아무런 구분 없이 하나의 폴더에 모든 컴포넌트를 담는 것은 난잡해보이고 정리가 안돼보인다.
    
때문에 Atomic 패턴을 학습하기로 하였다.

### 학습 중 고민사항
storybook을 사용하다 보니 데이터를 props로 넘겨주지 않으면 제대로 사용할 수가 없는 상황이 발생했다. 내부에서 recoil을 사용하는데 해당하는 상태값은 앱을 실행할 때 db에서 받아오기 때문에 데이터를 사용할 수 없는 상황이 생겼다. 
그렇게 해서 학습을 하다보니 atom, molecule, organism, template에서는 데이터를 직접 받아와서 가공하여 사용하는 것이 아니라 실제로 보여지는 view만 담당해야 하고 props로 데이터가 넘어오면 해당하는 데이터에 대한 것만 렌더링 해주는 방식이 맞는 것 같다는 생각이 들었다. page에서 데이터를 받아와 가공하여 넘겨주고 아래로 내려가면서 template는 organism과 molecule, atom의 레이아웃을 잡아주고 organism은 molecule,atom의 레이아웃을 잡아주는 방식으로 데이터를 전달하며 내려가는 것이라는 생각이 들었다. 
또한 구현 후 atom,molecule와 같은 것들은 각각이 직접 위치값이나 마진값을 잡아주지 않고 위에서 잡아줘야 하는데 직접 수정해 준 것 또한 잘못된 점이라고 생각이 들었다.


### Atoms
- 해당 설계의 최소 단위
- form, input ,button 같은 HTML의 태그나 최소의 기능을 가진 기능의 커스텀 태그 컴포넌트
- 설계에 따라 속성에 따른 스타일 주입이 들어갈 수 있습니다.
- Card System에서 제목, 내용, footer 들이 각각 이에 해당됩니다.
### Molecules
- Atom들을 최소의 역할을 수행할 수 있게 합한 그룹
- 입력을 받기 위한 form + label + input이 해당 됩니다.
- Card System에서 제목 + 내용 + footer들이 합쳐진 하나의 Card가 이에 해당됩니다.
### Organisms
- 배치를 위한 layout 단위로 하나의 인터페스를 형성하는 그룹
- header, navigation 등이 이에 해당됩니다.
- Card System에서 Card들이 Grid layout으로 형성된 집합이 이에 해당됩니다.
### Templates
- 실제 Organisms들을 레이아웃이나 데이터 흐름을 연결합니다.
- 클래스 시스템의 클래스로, 객체의 설계도, 페이지의 설계도입니다.
### Pages
- 정의된 Template에 데이터를 넣어 뷰를 완성시키는 단계입니다.
- 클래스 시스템의 인스턴스, 객체의 구현체, 페이지 설계도로 그린 페이지 그 자체입니다.