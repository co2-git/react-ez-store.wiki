```jsx
const createStore = () => ({
  user: null,
  newUser: store.string(),
  logginIn: store.boolean(false)
})

const stores = createStore()

const login = async (name) => {
  const user = await loginOperation(name)
  await store.set(store.user, user
}

const { user, newUser, logginIn } = stores

const onSubmit = async () => {
  await store.set(logginIn, true)
  await store.set(user, store.get(newUser))
  await store.set(newUser, '')
  await store.set(logginIn, false)
}

const Login = withStore(user, newUser)(() => (
  <div>
    { user !== null && <div>Welcome back { user.name }</div> }
    { user === null && (
      <form onSubmit={ onSubmit } disabled={ store.isTrue(logginIn) }>
        <input
          value={ store.get(newUser) }
          onChange={ event => store.set(newUser, event.target.value) }
        />
      </form>
    ) }
  </div>
))

```