<img width="600" alt="main" src="https://raw.githubusercontent.com/yhuj79/ShoppingMall-React/master/thumnail/20230202/5.PNG">

### [Page_Checkout](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Page_Checkout.js)

장바구니, 합산 금액을 알려주는 페이지

### [Checkout](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Checkout.js)

Context Basket에 담긴 상품을 [CheckoutProduct](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/CheckoutProduct.js) 컴포넌트 반복으로 표시(map)<br>
user의 email을 받아와 상단에 ~~~'s Shopping Cart로 출력됨

### [SubTotal](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/SubTotal.js)

상품 금액을 합산하여 표시

```javascript
// Reducer.js
export const getBasketTotal = (basket) =>
  basket?.reduce((amount, item) => item.price + amount, 0);
```

```javascript
      <CurrencyFormat
        renderText={(value) => (
          <>
            <h3>
              Item ( {basket.length} )&emsp;&emsp;<span>{value} 원</span>
            </h3>
            <CheckBox>
              <input
                type="checkbox"
                id="check"
                onChange={(e) => {
                  changeHandler(e.currentTarget.checked, "check");
                }}
                checked={checkedInputs.includes("check") ? true : false}
              />
              &nbsp;주문 내용을 확인하였습니다.
            </CheckBox>
          </>
        )}
        decimalScale={2}
        value={getBasketTotal(basket)}
        displayType={"text"}
        thousandSeparator={true}
      />
```

basket에 상품이 존재하지 않을 경우, 결제 창 이동 버튼 비활성화