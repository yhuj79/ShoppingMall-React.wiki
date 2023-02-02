<img width="400" alt="main" src="https://raw.githubusercontent.com/yhuj79/ShoppingMall-React/master/thumbnail/20230202/4.png">

### [Code](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Login.js)

로그인, 회원가입 페이지<br>
회원가입 버튼 클릭 시 회원가입 Modal 실행

### SignIn, Register

Firebase Method 사용

```javascript
  const signIn = (e) => {
    e.preventDefault(); // firebase method
    auth
      .signInWithEmailAndPassword(email, password)
      .then((auth) => {
        navigate("/");
      })
      .catch((error) => {
        let errorCode = error.code;
        if (errorCode === "auth/invalid-email") {
          errorCode = "메일 형식이 올바르지 않습니다.";
        } else if (errorCode === "auth/user-not-found") {
          errorCode = "이메일이 잘못 입력되었습니다.";
        } else if (errorCode === "auth/wrong-password") {
          errorCode = "비밀번호가 잘못 입력되었습니다.";
        } else if (errorCode === "auth/email-already-in-use") {
          errorCode =
            "이메일 주소가 사용 중입니다. 다른 이메일 주소를 시도하십시오.";
        } else {
          errorCode = "로그인 실패. 다시 시도해 주세요.";
        }
        setLoginError(errorCode);
      });
  };
  const register = (e) => {
    e.preventDefault(); // firebase method
    auth
      .createUserWithEmailAndPassword(email, password)
      .then((auth) => {
        if (auth) {
          navigate("/");
        }
      })
      .catch((error) => {
        let errorCode = error.code;
        if (errorCode === "auth/invalid-email") {
          errorCode = "메일 형식이 올바르지 않습니다.";
        } else if (errorCode === "auth/weak-password") {
          errorCode = "비밀번호는 6자 이상이어야 합니다.";
        } else if (errorCode === "auth/user-not-found") {
          errorCode = "이메일이 잘못 입력되었습니다.";
        } else if (errorCode === "auth/wrong-password") {
          errorCode = "비밀번호가 잘못 입력되었습니다.";
        } else if (errorCode === "auth/email-already-in-use") {
          errorCode =
            "이메일 주소가 사용 중입니다. 다른 이메일 주소를 사용하십시오.";
        } else {
          errorCode = "회원가입 실패. 다시 시도해 주세요.";
        }
        setRegiError(errorCode);
      });
  };
```