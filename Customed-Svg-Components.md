The customed sag components should comply to the following rule to accurately rendered by styled-components:
* change `width` and `height` to `1em` &rarr; to be adjusted by `font-size` in css
* include `props` typed by `React.ComponentProps<'svg'>` and apply to `<svg>` tag. &rarr; to apply `className` in component
* change the hardcoded hex color into `currentColor` &rarr; to be adjusted by `color` in css
```js
export default function FilterIcon({ style, ...rest }: React.ComponentProps<'svg'>) {
  return (
    <svg
      width="1em"
      height="1em"
      viewBox="0 0 439 400"
      fill="none"
      xmlns="http://www.w3.org/2000/svg"
      style={style}
      {...rest}
    >
      <path
        d="M0 53.381C328.824 53.381 429.299 53.381 438.433 53.381"
        stroke="currentColor"
        strokeWidth="40"
      />
      ...
    </svg>
  );
}
```
**Usage**
```js
const StyledIcon = styled(<YourIcon>)`
  color: <your font color>;
  font-size: <your font size>;
`
```