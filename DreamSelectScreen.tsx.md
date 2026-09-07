#### 사용자가 선택한 꿈의 버튼 ID를 실제 테마 이름으로 변환한 뒤, 조건을 확인하고 localStorage에 저장한 다음 해당 테마의 브리핑 화면으로 이동하는 함수.
``` TypeScript
const chooseDream = (id?: string) => {
  const themeById: Record<string, string> = {
    chooseJoseon: "joseon",
    chooseMagicSchool: "magicSchool",
    chooseSpaceStation: "spaceStation"
  };

  const theme = id ? themeById[id] : undefined;

  if (!theme) return;
  if (unplayedOnly && playedThemes.has(theme)) return;

  window.localStorage.setItem("samunmong-current-theme", theme);

  window.location.assign(`/?start=briefingScreen&theme=${theme}`);
};
```

***

### 1️⃣ `const chooseDream = (id?: string) => {`
* `const chooseDream = (...) => { ... };` : chooseDream이라는 변수에 함수를 저장한다
* `=>` : 화살표 함수(Arrow Function) 문법
* `id` : 매개변수 (함수에 전달되는 값)
* `?` : 선택적 매개변수 -> 매개변수가 없어도 된다는 뜻
* `: string` : 매개변수의 타입

### 2️⃣ `const themeById: Record<string, string> = { ... };`
* 객체(object)를 만든다
* `Record<키의 타입, 값의 타입>` : 객체의 키와 값의 타입을 정해줌

### 3️⃣ `const theme = id ? themeById[id] : undefined;`
* 삼항연산자 사용 (조건 ? 참일 때 값 : 거짓일 때 값)
* id가 있으면 themeById[id]를 사용하고, id가 없으면 undefined를 사용한다
* `themeById[id]` : 객체의 값을 가져옴 

### 4️⃣ `if (!theme) return;`
* `return` : 즉시 함수 종료

### 5️⃣ `if (unplayedOnly && playedThemes.has(theme)) return;`
* `unplayedOnly` <- 아직 플레이하지 않은 꿈만 선택 가능
* `playedThemes.has(theme)` <- playedThemes라는 set 안에 지금 선택한 theme이 있는지

### 6️⃣ `window.localStorage.setItem(...);`
* window : 브라우저에서 제공하는 전역 객체 (현재 브라우저 창을 나타냄)
* localStorage : 브라우저에 데이터를 저장하는 공간 (새로고침 해도 데이터 남아있음) 
  `localStorage.setItem("키", "값");`

### 7️⃣ `window.location.assign(...);`
* 브라우저를 해당 주소로 이동시키는 기능
