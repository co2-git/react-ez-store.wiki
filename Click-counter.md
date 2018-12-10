```jsx
import React from 'react'
import store, { withStore } from '@francoisv/react-store'

const counter = store.number(0)

const ClickCounter = withStore(counter)(() => (
  <div>
    <div>Clicked { store.get(counter) }</div>
    <button onClick={ () => store.increment(counter) }>Click</button>
  </div>
))
```