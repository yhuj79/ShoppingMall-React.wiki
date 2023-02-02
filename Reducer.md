### [Code](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Reducer.js)

Basket의 여러가지 상태 관리를 담당

- Basket의 초기 상태 설정

```javascript
export const initialState = {
  basket: [],
  user: null,
};
```

- getBasketTotal : 상품의 가격을 합산하는 함수

- ADD_TO_BASKET : 기존 Basket에 있던 상품을 유지하며 새로운 상품을 추가하는 action

- REMOVE_FROM_BASKET : 선택한 상품의 id를 검색하여 해당 상품을 제거

- EMPTY_BASKET : 최종 결제 시 Basket을 초기화하기 위한 action

- SET_USER : initialState의 user를 설정 (이 프로젝트에서 사용하지는 않았음)