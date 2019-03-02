## Default props

With TypeScript 3.0 we now have default props and don't need to add fallbacks anymore.

#### :x: Bad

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

#### :heavy_check_mark: Good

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

Because components can use more than one `test-id`, we should be always using data-test-id vs id via `prop`.

#### :x: Bad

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

#### :heavy_check_mark: Good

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

#### :x: Bad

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
#### :heavy_check_mark: Good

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

### Export Components Inline

#### :x: Bad

```jsx
const Button = {
  ...
}

export { Button }
```

#### :heavy_check_mark: Good

```jsx
export const Button {
...
}
```

### Use Docs to Reference Type and Props

Useful as a quick-reference of component capabilities and code editors such as VSCode also add them as hints when you hover over a component.

#### :x: Bad

```jsx
export interface SomeComponentProps {
  testId?: string
  children?: React.ReactNode
}

// what does this thing do??
export default class SomeComponent extends React.PureComponent<SomeComponentProps, {}> {
`
```

#### :heavy_check_mark: Good

```jsx
export interface SomeComponentProps {
  testId?: string
  children?: React.ReactNode
}

/**
 * Some Component
 * Quick summary of what this component does
 * @prop {string} testId - the test id to be used for testing
 * @prop {React.ReactNode} children - the child components/elements to be included
 */
export default class SomeComponent extends React.PureComponent<SomeComponentProps, {}> {
`
```

# Style files

### Styled component definition
When you create simple html element you should define type and props, so that we have TS power.

#### :x: Bad

```jsx
export const StyledDescription = styled.div`
  width: 100%;
` as any

export const StyledSettingsIcon = styled.button`
  width: 20px;
  height: ${(p: Props) => p.full ? '100%' : 'auto'};
` as any
```

#### :heavy_check_mark: Good

```jsx
export const StyledDescription = styled<{}, 'div'>('div')`
  width: 100%;
`

export const StyledSettingsIcon = styled<Props, 'button'>('button')`
  width: 20px;
  height: ${p => p.full ? '100%' : 'auto'};
`
``` 

### Conditional CSS Values

#### :x: Bad

```jsx
export const StyledText = styled<Props, 'span'>('span')`
  ${(p: Props) => {
    if (p.big) {
      return css`
        padding-top: 2px;
      `
    }
}
`
```

#### :heavy_check_mark: Good

```jsx
export const StyledText = styled<Props, 'span'>('span')`
  padding-top: ${(p:Props) => p.size === 'big' ? '2px' : '1px'};
`
```


### Less code is better

We need to remove as much redundant code as possible. Result of this will be a smaller bundle.

#### :heavy_check_mark: Good

```
export const StyledBox = styled.div`
  padding: 5px 0 0; // we can remove the last 0 because it's the same as right
  padding: 5px 0; // we don't need to write px for 0
  padding: 10px 5px; // we don't need to write bottom and left if they are the same as top and right
  border: 1px solid #fff; // group same property group together
`
```