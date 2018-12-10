```jsx
import React from 'react'
import store, { withStore, StringStore } from '@francoisv/react-store'

const { array, string } = store

const todos = array<string>('Buy milk')

const TodosView = withStore(todos)(() => (
  <ul>
    { store.get(todos).map(todo => (
      <li key={ todo }>
        <Todo todo={ todo } />
      </li> )
    ) }
  </ul>
))

interface AddTodoProps {
  todo: StringStore
}

const AddTodo = withStore(() => ({ todo: string() }))((props: AddTodoProps) => (
  <form>
    <input
      value={ store.get(props.todo) }
      onChange={ event => store.set(props.todo, event.target.value) }
    />
    <button onClick={ () => store.push(todos, store.get(props.todo)) }>
      Add
    </button>
  </form>
))

interface TodoOwnProps { todo: string }
interface TodoStoreProps { nextTodo: StringStore }
type TodoProps = TodoOwnProps & TodoStoreProps

const state = (props: TodoOwnProps) => ({ nextTodo: store.string() })

const Todo = withStore(state)((props: TodoProps) => {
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