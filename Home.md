<img width="600" alt="main" src="https://raw.githubusercontent.com/yhuj79/ShoppingMall-React/master/thumnail/20230202/1.PNG">

### [Page_Main](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Page_Main.js)

쇼핑몰 홈페이지

### [Slide](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/MainSlide.js)

- 캐러셀 구현 : [react-slick](https://react-slick.neostack.com/) 라이브러리

### [Product List](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/ProductList.js)

여러 개의 MainProduct 컴포넌트로 구성

### [Main Product](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/MainProduct.js)

상품 정보를 나타내는 컴포넌트<br>
클릭 시 상품의 상세 정보가 담긴 Modal 실행 ([react-modal](https://www.npmjs.com/package/react-modal))<br>
Add To Cart 클릭 시 신발 사이즈를 선택할 수 있는 Modal 실행

선택이 완료되면 dispatch하여 장바구니에 추가됨

```javascript
  const [{ basket }, dispatch] = useStateValue();
  const addNextID = useRef(headID);
  let size = 0;
  headID += 1000;
 
  const addToBasket = () => {
    dispatch({
      type: "ADD_TO_BASKET",
      item: {
        id: (addNextID.current += 1),
        image: image,
        category: category,
        title: title + " [ " + size + " ]",
        price: price,
      },
    });
    setInfoModalIsOpen(false);
    setCartModalIsOpen(false);
  };
```