# border-radius Mixin
To make a cross-browser `border-radius`, use this mixin.

## How to use border-radius

### Parameters
| Param | Usage | Optional | Default Value |
| --- | --- | --- | --- |
| $val | The value of `border-radius` properties. | YES | `0.2rem` |
| :---: | --- | :---: | :---: |

### Code
For example:
###### SASS
```sass
#myDiv
  +border-radius(3px)
```
###### SCSS
```scss
#myDiv{
  @include border-radius(3px);
}
```
###### CSS output
```css
#myDiv{
  -webkit-border-radius: 3px;
  -moz-border-radius: 3px;
  border-radius: 3px;
}
```