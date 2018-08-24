# React
### Default props
With TypeScript 3.0 we got default props, so now we don't need to add fallbacks anymore.

:x: BAD
```jsx
interface Props {
  size?: 'big' | 'small'
}

export default class Test extends React.PureComponent<Props, {}> {
  render () {
    const size = this.props.size || 'small'
    return (
      <StyledWrapper size={size}>
        Text
      </StyledWrapper>
    )
  }
}
```
:heavy_check_mark: GOOD
```jsx
interface Props {
  size?: 'big' | 'small'
}

export default class Test extends React.PureComponent<Props, {}> {
  static defaultProps = {
    size: 'small'
  }
  
  render () {
    const { size } = this.props
    
    return (
      <StyledWrapper size={size}>
        Text
      </StyledWrapper>
    )
  }
}
```

### Use data attr vs id
Because component could use more then one test id, we should be always using data-test-id vs id via prop.

:x: BAD
```jsx
interface Props {
  id?: string
}

export default class Test extends React.PureComponent<Props, {}> {
  render () {
    const { id } = this.props
    
    return (
      <StyledWrapper id={id}>
        Text
      </StyledWrapper>
    )
  }
}
```

:heavy_check_mark: GOOD
```jsx
export default class Test extends React.PureComponent<Props, {}> {
  render () {
    return (
      <StyledWrapper data-test-id={'test-component'}>
        Text
      </StyledWrapper>
    )
  }
}
```

### Bindings
Sometimes we need to bind a function to the current scope so that we have access to props, state, etc. To simplify things we can use arrow function and we get component scope for free.

:x: BAD
```jsx
interface Props {
  onClick: (event: React.MouseEvent<HTMLDivElement>) => void
  disabled?: boolean
}

export default class Test extends React.PureComponent<Props, {}> {
  constructor(props: Props) {
    super(props)
    this.onClick = this.onClick.bind(this)
  }

  onClick(e: React.MouseEvent<HTMLDivElement>) {
    if (this.props.disabled) {
      return
    }
    
    this.props.onClick(e);
  }
  
  render () {
    return <div onClick={this.onClick}>
      Click me
    </div>
  }
}
```
:heavy_check_mark: GOOD
```jsx
interface Props {
  onClick: (event: React.MouseEvent<HTMLDivElement>) => void
  disabled?: boolean
}

export default class Test extends React.PureComponent<Props, {}> {
  onClick = (e: React.MouseEvent<HTMLDivElement>) => {
    if (this.props.disabled) {
      return
    }
    
    this.props.onClick(e);
  }
  
  render () {
    return <div onClick={this.onClick}>
      Click me
    </div>
  }
}
```

### Exporting
Sometimes we need to export a lot of things in the component. We should be inline exports and not just exporting everything at the end.

:x: BAD
```jsx
interface ButtonTheme {
  ...
}

interface ButtonProps {
  ...
}

interface Props {
  ...
}

class Test extends React.PureComponent<Props, {}> {
  ...
}

export {
  ButtonTheme,
  ButtonProps
}
export default Text
```
:heavy_check_mark: GOOD
```jsx
export interface ButtonTheme {
  ...
}

export interface ButtonProps {
  ...
}

interface Props {
  ...
}

export default class Test extends React.PureComponent<Props, {}> {
  ...
}
```


### Use docs to reference types and props
Useful as a quick-reference of component capabilities and code editors such as VSCode also add them as hints when you hover over a component.

:x: BAD
```jsx
export interface SomeComponentProps {
  testId?: string
  children?: React.ReactNode
}

// what does this thing do??
export default class SomeComponent extends React.PureComponent<SomeComponentProps, {}> {
`
```

:heavy_check_mark: GOOD
```jsx
export interface SomeComponentProps {
  testId?: string
  children?: React.ReactNode
}

/**
 * Some Component
 * Quick summary of what this component do
 * @prop {string} testId - the test id to be used for testing
 * @prop {React.ReactNode} children - the child components/elements to be included
 */
export default class SomeComponent extends React.PureComponent<SomeComponentProps, {}> {
`
```

# Style files

### Styled component definition
When you create simple html element you should define type and props, so that we have TS power.

:x: BAD
```jsx
export const StyledDescription = styled.div`
  width: 100%;
` as any

export const StyledSettingsIcon = styled.button`
  width: 20px;
  height: ${(p: Props) => p.full ? '100%' : 'auto'};
` as any
```
:heavy_check_mark: GOOD
```jsx
export const StyledDescription = styled<{}, 'div'>('div')`
  width: 100%;
`

export const StyledSettingsIcon = styled<Props, 'button'>('button')`
  width: 20px;
  height: ${p => p.full ? '100%' : 'auto'};
`
``` 

### Conditional css values
We want to have more readable/clear code, less code

:x: BAD
```jsx
export const StyledText = styled<Props, 'span'>('span')`
  ${(p: Props) => {
    if (p.big) {
      return css`
        padding-top: 2px;
      `
    }
    return css`
      padding-top: 1px;
    `
  }};
`
```
:heavy_check_mark: GOOD
```jsx
export const StyledText = styled<Props, 'span'>('span')`
  padding-top: ${(p:Props) => p.size === 'big' ? '2px' : '1px'};
`
```

:x: BAD
```jsx
export const StyledBox = styled<Props, 'span'>('span')`
  display: flex;
  flex-basis: ${(p: Props) => p.size === 'big' ? '24px' : '18px'};
  width: ${(p: Props) => p.size === 'big' ? '24px' : '18px'};
  height: ${(p: Props) => p.size === 'big' ? '24px' : '18px'};
  border: 1px solid #D1D1DB;
  color: ${(p: Props) => p.type === 'dark' ? '#A1A8F2' : '696FDC'};
  margin-right: ${(p: Props) => p.size === 'big' ? '17px' : '12px'};
  
  ${(p: Props) => {
    if (p.selected) {
      if (p.type === 'dark') {
        return css`
            border: 1px solid #696FDC;
          `
      }
      return css`
          border: 1px solid #A1A8F2;
        `
    }
  
    if (p.disabled) {
      if (p.type === 'dark') {
        return css`
            border: 1px solid #686978;
          `
      }
      return css`
          border: 1px solid #EBECF0;
        `
    }
  }}
`
```
:heavy_check_mark: GOOD
```jsx
const getBox = (p: Props) => {
  let size = 18
  let borderColor = '#D1D1DB'
  let color = '#696FDC'
  let spacing = 12
  if (p.size === 'big') {
    size = 24
    spacing = 17
  }

  if (p.type === 'dark') {
    color = '#A1A8F2'
  }

  if (p.selected) {
    borderColor = p.type === 'dark' ? '#696FDC' : '#A1A8F2'
  }

  if (p.disabled) {
    borderColor = p.type === 'dark' ? '#686978' : '#EBECF0'
  }

  return css`
    flex-basis: ${size}px;
    width: ${size}px;
    height: ${size}px;
    border: 1px solid ${borderColor};
    color: ${color};
    margin-right: ${spacing}px;
  `
}

export const StyledBox = styled<Props, 'div'>('div')`
  display: flex;
  ${getBox};
`
```

### Less code is better
We need to remove as much redundant code as possible. Result of this will be a smaller bundle.

:x: BAD
```jsx
export const StyledBox = styled<Props, 'div'>('div')`
  padding: 5px 0 0 0;
  padding: 5px 0px;
  padding: 10px 5px 10px 5px;
  border-width: 1px;
  border-color: #fff;
  border-style: solid;
`
```

:heavy_check_mark: GOOD
```jsx
export const StyledBox = styled<Props, 'div'>('div')`
  padding: 5px 0 0; // we can remove the last 0 because it's the same as right
  padding: 5px 0; // we don't need to write px for 0
  padding: 10px 5px; // we don't need to write bottom and left if they are the same as top and right
  border: 1px solid #fff; // group same property group together
`
```