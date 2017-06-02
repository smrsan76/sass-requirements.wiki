# anim-delay Mixin
To make a cross-browser `animation-delay`, use this mixin.

## How to use anim-delay

### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of `animation-delay` properties. |

### Code
For example:
###### SASS
```sass
#myDiv
  +anim-delay(3px)
```
###### SCSS
```scss
#myDiv{
  @include anim-delay(3px);
}
```
###### CSS output
```css
#myDiv{
  -webkit-animation-delay: 3px;
  -moz-animation-delay: 3px;
  -o-animation-delay: 3px;
  animation-delay: 3px;
}
```