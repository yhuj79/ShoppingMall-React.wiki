<img width="600" alt="header" src="https://user-images.githubusercontent.com/96750543/216281670-d12823f6-ac87-4376-9fbf-b11c9884e2cb.png">

### Code

[Header.js](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Header.js)

### 로그인, 로그아웃 버튼

비로그인 상태일 경우 "/login" 이동<br>
로그인 상태일 경우 로그아웃 실행

```javascript
<div className="header_option">
    <span className="header_optionLineOne">
        {!user ? "Hello, Sign in" : user.email}
    </span>
    <Link to={!user && "/login"} className="homelogin">
    <span
        onClick={handleAuthentication}
        className="header_optionLineTwo"
    >
        {user ? "로그아웃" : "로그인"}
    </span>
    </Link>
</div>
```

```javascript
const handleAuthentication = () => {
    if (user) {
      auth.signOut(); // firebase method
    }
};
```

### 장바구니 버튼

Context로 저장된 상품을 실시간 표기<br>
클릭 시 "/checkout"으로 이동

```javascript
<div className="header_optionBasket">
    <ShoppingBasket />
    <span className="header_BasketCount">
        {basket?.length}
    </span>
</div>
```

```javascript
import { useStateValue } from "./StateProvider";

const [{ basket, user }, dispatch] = useStateValue();
```