- Atomic 디자인   //   김영진
    
    [리액트 어플리케이션 구조 - 아토믹 디자인](https://ui.toast.com/weekly-pick/ko_20200213)
    
    ### 장점
    
    - 재사용성이 높다.
    - 컴포넌트 하나 하나에 책임을 실을 수 있다.
    
    ### 단점
    
    - 파일이 많아진다.
    
    Container-Presentational Components Pattern이 존재하지만, Hook의 발달로 지양하게 되었다.
    그렇다고 아무런 구분 없이 하나의 폴더에 모든 컴포넌트를 담는 것은 난잡해보이고 정리가 안돼보인다.
    
    때문에 Atomic 패턴을 학습하기로 하였다.
    
- Docker
    
    [https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)
    
    - 기존 가상 머신 (vmware, virtual box  등)은 Guest OS (우분투, 래드햇...) 위에 lib, 프로세스를 올리는 구조 → 각 배포 서버마다 호스트 OS 가 매번 존재 → 쉽지만 상당히 무겁고 느림
    - 기존 가상화 기술의 단점을 개선하기 위해 컨테이너 개념 등장 (도커 등장 이전)
    - 컨테이너는 프로세스들을 독립적인 환경 (=이미지, 프로세스를 실행하는데에 필요한 환경, os 중 일부 기능만 사용)에 분리 ⇒ 컨테이너 하나가 기존 가장머신 보다 가볍기 떄문에 만드는데에 몇초 걸리지 않음
    - 이미지 : 컨테이너 실행에 필요한 설정값, 파일을 포함  (ex: 우분투 이미지, MySql 이미지)
    - 컨테이너를
-