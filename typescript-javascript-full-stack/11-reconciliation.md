# Question 11 — React reconciliation, Virtual DOM and keys

**React / Rendering — From fundamentals to senior interview questions**

## 1. What is the DOM?

The Document Object Model (DOM) is the browser's tree of actual document nodes. JavaScript can create, remove and update these nodes.

```js
const paragraph = document.createElement("p");
paragraph.textContent = "Hello";
document.body.appendChild(paragraph);
```

React lets us describe the desired UI instead of manually coordinating these operations.

```tsx
function Greeting({ name }: { name: string }) {
  return <p>Hello, {name}</p>;
}
```

As we learned in [Chapter 10](10-jsx.md), JSX creates React elements, not browser DOM nodes.

## 2. What is the Virtual DOM?

Virtual DOM is an informal name for an in-memory representation of the desired UI. A React element describes a type, props and children. React also maintains internal Fiber structures to track component identity, state and rendering work. These are not the same thing as React elements or DOM nodes.

```mermaid
flowchart TD
  A[Component functions] --> B[React elements]
  B --> C[Reconciliation with existing tree]
  C --> D[Commit necessary DOM changes]
  D --> E[Browser layout and paint]
```

Suppose a component returns:

```tsx
<p>Count: {count}</p>
```

When count changes from 0 to 1, React can reuse the paragraph and update its text rather than replacing the entire DOM subtree.

Virtual DOM is not inherently faster than every direct DOM operation. Its benefit is that React manages UI consistency and updates declaratively.

## 3. What is reconciliation?

Reconciliation is the process of determining how the newly returned elements correspond to the existing component tree. React uses element types, positions and keys to decide which identities to preserve.

| Previous element | New element | Typical result |
| --- | --- | --- |
| `<Counter />` | `<Counter />` at same position | Preserve state |
| `<Counter />` | `<Profile />` | Replace subtree |
| `<div />` | `<section />` | Replace DOM subtree |
| `<Counter key="a" />` | `<Counter key="b" />` | Reset component state |

This assumes the same parent identity. Keys are local to siblings, not global identifiers.

React uses heuristics rather than searching for a globally minimal tree edit. It can match keyed siblings across reorderings. Without explicit keys, sibling position is important.

## 4. Where is state stored?

A function component is not a long-lived JavaScript object instance. React calls its function again on subsequent renders. React associates hook state with the component's identity in the tree, using its internal Fiber structures.

```tsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>
    {count}
  </button>;
}
```

useState(0) does not reset count on every render. React uses the initial value when mounting the component, then retrieves its stored state on later renders.

Java analogy: imagine a framework maintaining a registry of stateful UI instances identified by their parent, type and key or position. The render function describes each instance's current output. This is a conceptual analogy, not React's actual implementation.

<!-- pagebreak -->

## 5. Interview question — switching roles

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count}
    </button>
  );
}

function App() {
  const [isAdmin, setIsAdmin] = useState(false);

  return (
    <div>
      {isAdmin
        ? <Counter key="admin" />
        : <Counter key="user" />
      }

      <button onClick={() => setIsAdmin(v => !v)}>
        Switch role
      </button>
    </div>
  );
}
```

Imagine we increment the counter to 5 and then click Switch role. What will the counter display?

<p><label><input type="radio" name="q11-role" value="a"> A. 5 — because the component type is unchanged.</label></p>
<p><label><input type="radio" name="q11-role" value="b"> B. 0 — because the key changes.</label></p>
<p><label><input type="radio" name="q11-role" value="c"> C. 5 — because React preserves all component state.</label></p>
<p><label><input type="radio" name="q11-role" value="d"> D. It depends on whether Counter is memoized.</label></p>

<!-- pagebreak -->

## Correct answer

**B. 0 — because the key changes.**

React treats Counter with key user and Counter with key admin as different component identities. The old counter is unmounted and the new counter is mounted with its initial state of 0.

```mermaid
flowchart LR
 A[Counter user: 5] --> B[Switch role]
 B --> C[Unmount user]
 C --> D[Mount admin: 0]
```

Switching back to user also creates a fresh counter. React does not automatically cache state for previously removed keys.

Without the keys, both branches return the same component type at the same position, so React would normally preserve count.

## 6. Re-render versus remount

| | Re-render | Remount |
| --- | --- | --- |
| Component function called | Yes, when rendered | Yes |
| Hook state | Preserved | Initialized again |
| DOM nodes | Can be reused | Old subtree removed; new subtree mounted |
| Effects | Re-run when dependencies require it | Old cleanup and new setup |

Changing a key is useful when you intentionally want to reset a form or editor:

```tsx
<Editor key={documentId} documentId={documentId} />
```

Changing documentId resets Editor's local state. If drafts must survive switching documents, store them outside the keyed Editor instead.

memo and useCallback do not prevent remounting when identity changes.

<!-- pagebreak -->

## 7. Interview question — list keys

```tsx
function Row({ name }: { name: string }) {
  const [draft, setDraft] = useState(name);
  return (
    <label>
      {name}
      <input
        value={draft}
        onChange={e => setDraft(e.target.value)}
      />
    </label>
  );
}

function List() {
  const [users, setUsers] = useState([
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" }
  ]);

  return (
    <>
      {users.map((user, index) => (
        <Row key={index} name={user.name} />
      ))}
      <button onClick={() =>
        setUsers(previous => [...previous].reverse())
      }>
        Reverse
      </button>
    </>
  );
}
```

The user edits Alice's input to "Alice edited", then reverses the list.

1. Which row will contain "Alice edited" after reversing?

<textarea name="q11-list-1" rows="3" placeholder="Your answer"></textarea>

2. Why does this happen, and how would you fix it?

<textarea name="q11-list-2" rows="3" placeholder="Your answer"></textarea>

<!-- pagebreak -->

## Correct answer

The first row, now labelled Bob, contains "Alice edited". The second row, now labelled Alice, contains "Bob".

React matches rows by their keys. Index 0 remains index 0 even though the user occupying that position changes. The Row instance receives a new name prop but keeps its previous draft state.

| Key | Before reverse | After reverse |
| --- | --- | --- |
| 0 | Alice / Alice edited | Bob / Alice edited |
| 1 | Bob / Bob | Alice / Bob |

Use the stable identity of the underlying data:

```tsx
{users.map(user => (
  <Row key={user.id} name={user.name} />
))}
```

Now the state follows each user when rows move.

Keys must be stable and unique among siblings. Array indices may be acceptable for genuinely static lists that never reorder, insert or delete items. Random keys generated during rendering cause unnecessary remounts.

The key is a special React attribute, not an ordinary prop. Pass id separately if Row needs to access it.

<!-- pagebreak -->

## 8. Follow-up quiz — component identity

```tsx
function App() {
  const [count, setCount] = useState(0);

  function Editor() {
    const [text, setText] = useState("");
    return <input value={text}
      onChange={e => setText(e.target.value)} />;
  }

  return (
    <>
      <Editor />
      <button onClick={() => setCount(c => c + 1)}>
        {count}
      </button>
    </>
  );
}
```

After typing into Editor, what happens when the counter button is clicked?

<p><label><input type="radio" name="q11-nested" value="a"> A. Editor preserves its text because its position is unchanged.</label></p>
<p><label><input type="radio" name="q11-nested" value="b"> B. Editor resets because App creates a new component function type.</label></p>
<p><label><input type="radio" name="q11-nested" value="c"> C. App does not re-render.</label></p>

<!-- pagebreak -->

## Correct answer

**B. Editor resets because App creates a new component function type.**

Every execution of App creates a new Editor function. React sees a different element type at the same position and replaces the subtree.

Define Editor at module scope instead. This preserves its type identity between App renders. This is related to the function reference equality we studied in [Chapter 9](09-react-memo.md).

## References

- [React: Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React: Rendering Lists](https://react.dev/learn/rendering-lists)
- [React: Render and Commit](https://react.dev/learn/render-and-commit)
