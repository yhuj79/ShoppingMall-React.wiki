<img width="400" alt="main" src="https://raw.githubusercontent.com/yhuj79/ShoppingMall-React/master/thumbnail/20230202/6.png">

### [Page_Payment](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Page_Payment.js)

최종 결제 페이지

### [Payment](https://github.com/yhuj79/ShoppingMall-React/blob/master/shoppingmall-react/src/Payment.js)

세 개의 섹션

#### 배송지 정보

- 연락처 : [material-ui-phone-number](https://www.npmjs.com/package/material-ui-phone-number) 라이브러리
- 수령인, 주소 [styled-components](https://styled-components.com/)로 스타일링 재사용

```javascript
const AddressRecipient = styled.input`
  width: 100px;
  height: 25px;
  background-color: #d5d5d5;
  margin-left: 4px;
  margin-right: 5px;
  border: 1px solid #9f9f9f;
  border-radius: 5px;
`;
const AddressRoadName = styled(AddressRecipient)`
  width: 247px;
  margin-bottom: 5px;
`;
```

#### 상품 목록

basket의 상품을 map으로 반복 출력

```javascript
{basket.map((item, uniqueID) => (
   <PaymentCheckout
      id={item.id}
      image={item.image}
      category={item.category}
      title={item.title}
      price={item.price}
      key={uniqueID}
   />
))}
```

#### 결제

- CardElement : [react-stripe-js](https://stripe.com/docs/stripe-js/react) 라이브러리 사용
- 약관 동의 체크 시 결제하기 버튼 활성화
- 결제하기 클릭 시 웹페이지 전체 초기화