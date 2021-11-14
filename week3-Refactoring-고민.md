api url 같은 경우
process.env.REACT_APP_SERVER_URL:process.env.REACT_APP_SERVER_PORT/api/user/info 와 같은 경우

/api/user/info 부분을 process.env.REACT_APP_USER_INFO 이런식으로 .env 에 저장을 하였는데

코드에서

```jsx
const url = `${process.env.REACT_APP_SERVER_URL}:${process.env.REACT_APP_SERVER_PORT}`;
const { data } = await axios.post(`${url}${process.env.REACT_APP_TEAM_UPDATE_API_URL}`)
```

와 같이 url이 너무 길어진다.
process.env.REACT_APP_TEAM_UPDATE_API_URL와 같은 부분도
상수로 빼두어야할지에 대해서 고민

내 생각대로 하게 된다면


```jsx
const url = `${process.env.REACT_APP_SERVER_URL}:${process.env.REACT_APP_SERVER_PORT}`;
const teamUpdateUrl = `${process.env.REACT_APP_TEAM_UPDATE_API_URL}`;
const { data } = await axios.post(`${url}${teampUpdateUrl}`)
```
와 같이 사용할 수 있지 않을까??

---

## 하드 코딩 없애기 - 담당자 : 김영진

### 함수 중복 수정
- [ ] Template/RequestList.tsx => handleModalClick 함수 중복일거 같음
- [ ] Template/ProfileList.tsx => handleModalClick 함수 중복일거 같음
- [ ] Template/ChatListTemplate.tsx => changeOpenModal 함수 중복일거 같음
- [ ] Page/CowDogTing.tsx => 무한 스크롤 이벤트 성능 처리
- [ ] Hook 내부 파일 과연 이게 훅인가??? util 로 넘겨도 될거 같음

### 함수 생성
- [x] Null check 및 value 체크 함수 만들기

#### 문제점
```jsx
if( ref.current === null ) return;

const data = ref.current.value;
```
위 코드를

```jsx
function checkNull(target) {
    if(target === null) return true;
    return false;
}

if ( checkNull(ref.current) ) return;

const data = ref.current.value;
```
이렇게 바꾸었으나, const data = ref.current.value 부분에서 개체가 Null인것 같다는 에러가 발생.

- value init 상태 변경 해주는 함수 만들기

 => 둘다 ! 사용해서 처리함
---

## Atomic 디자인에 맞게 컴포넌트 수정 - 담당자 : 민태홍

- [ ] Template/TeamSettingTemplate.tsx dropdown 컴포넌트로 만들기
- [ ] Organism/TeamInfoContainer => InfoContainer로 변경하고 InfoContainer를 불러서 Children에 고정값 넣어서 만든 USERInfoContainer / TeamInfoContainer만들어서 재사용하기
- [ ] Organism/TeamButtonContainer => ButtonContainer로 변경하고 children에 고정값 넣어서 만든 TeamCreateButton / TeamSettingButton 으로 만들어서 재사용하기
- [ ] Page/RequestPage => 나에게 온 요청 / 내가 보낸 요청 Template으로 만들어서 정리하기
- [ ] Page/RegisterPage.tsx => 코드 보면 알거임
- [ ] Page/Page 에서 userInfo에 따라서 분기해주는거 넣으면 될듯?
- [ ] Page/LogInPage => 컴포넌트 분리
- [ ] Organism/NavBar => 지역 / 나이 / 성별 배열로 불가능?

---

## useRef  => 담당자 : 홍한솔

- [x] useRef 여러개 사용 하는 경우 ( ex : input값 여러개 ) 
=> 일단은 어느정도 완료 
---

## - [ ] 데이터 요청 실패 성공 이벤트 처리 => 담당자 : 홍한솔


## - [ ] 로그인 안했을 경우 페이지 URl 이동했을 경우 처리 하기 => 담당자 : 홍한솔

---

## - [ ] useState 여러개 => useReducer 변경


---

## import 순서
- 외부 라이브러리
- Component
- Function