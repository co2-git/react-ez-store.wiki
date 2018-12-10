```jsx
import React from 'react'
import store, { withStore } from '@francoisv/react-store'

const todos = store.Array('Buy milk')

const TodosView = withStore(todos)(() => (
  <ul>
    { store.get(todos).map(todo => (
      <li key={ todo }>
        <Todo todo={ todo } />
      </li> )
    ) }
  </ul>
))

const AddTodo = withStore(() => ({ todo: store.string() }))(() => (
  <form>
    <input
      value={ store.get(todo) }
      onChange={ event => store.set(todo, event.target.value) }
    />
    <button onClick={ () => store.push(todos, store.get(todo)) }>
      Add
    </button>
  </form>
))

const Todo = withStore(props => ({ nextTodo: store.string() }))(props => {
  const onSave = () => store.map(
    todos,
    todo => {
      // if this current todo, change it with new value
      if (todo === props.todo) {
        return store.get(props.nextTodo)
      }
      return todo
    }
  )
  
  return (
    <div>
      <input
        type="checkbox"
        onChange={ () => store.filter(todos, todo => todo !== props.todo) }
      />
      <input
        value={ store.get(props.nextTodo) }
        onChange={ event => store.set(props.nextTodo, event.target.value) }
      />
      <button onClick={ onSave }>
        Change
      </button>
    </div>
  )
})

return (
  <div>
    <AddTodo />
    <Todos>
  </div>
)

```