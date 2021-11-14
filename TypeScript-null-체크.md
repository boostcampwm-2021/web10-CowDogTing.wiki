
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