```javascript
import { createContext, useReducer, useContext } from "react";
export const StateContext = createContext();
// 래핑, 데이터 제공
export const StateProvider = ({ reducer, initialState, children }) => (
  <StateContext.Provider value={useReducer(reducer, initialState)}>
    {children}
  </StateContext.Provider>
);
// 각 컴포넌트에 전달
export const useStateValue = () => useContext(StateContext);
```

컴포넌트 간 장바구니 데이터를 주고받기 위한 context api

index.js를 감싸서 사용

```javascript
// index.js
ReactDOM.render(
  <React.StrictMode>
    <StateProvider initialState={initialState} reducer={reducer}>
      <App />
    </StateProvider>
  </React.StrictMode>,
  document.getElementById("root")
);
```
