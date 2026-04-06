# MUI Stack `divider` prop resolves to `undefined` in React Server Components

## Bug description

MUI's `<Divider>` component works fine as a direct JSX child inside a React Server Component, but resolves to `undefined` when passed as a prop value to `Stack`'s `divider` prop.

Next.js automatically handles the `"use client"` boundary for MUI components when they are rendered as JSX children — the framework sees the client component reference and serializes it correctly across the RSC boundary. However, this mechanism does not work when a client component is passed as a **prop value**. The client component reference is lost during serialization, and the prop value arrives as `undefined` on the server.

With a single child this goes unnoticed because `Stack` never inserts a divider. With 2 or more children, `Stack` injects the `undefined` component between them, causing the crash.

## Steps to reproduce

1. Clone this repository
2. `npm install`
3. `npm run dev`
4. Navigate to http://localhost:3000
5. See the error

## Expected behavior

`Stack` should render with `<Divider>` elements between its children, the same as when using `<Divider>` as a direct JSX child.

## Actual behavior

The page crashes with the following error:

```
Error: Element type is invalid: expected a string (for built-in components) or a class/function (for composite components) but got: undefined.
```

The error gives no indication that this is an RSC serialization boundary issue.

## Environment

- `@mui/material`: 7.3.9
- `next`: 16.2.2
- `react`: 19.2.4
- `node`: 24.12.0
- OS: Linux (Ubuntu)

## Workarounds

1. **Add `"use client"` to the component** that uses the `divider` prop — this moves the entire component to the client, avoiding the RSC serialization boundary.

2. **Replace the `divider` prop with explicit `<Divider>` elements** between children:
   ```tsx
   <Stack>
     <div>Item 1</div>
     <Divider />
     <div>Item 2</div>
   </Stack>
   ```

## Notes

- `app/page.tsx` is a React Server Component (it has no `"use client"` directive). This is intentional — the bug only occurs in server components.
- This affects **any** client component passed as a prop value in a server component, not just `<Divider>`. The error message is extremely unhelpful for debugging since it doesn't mention RSC boundaries at all — it simply says the element type is `undefined`.
