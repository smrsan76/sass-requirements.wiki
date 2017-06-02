# perspective Mixin
To make a cross-browser `perspective`, use this mixin.

## How to use box-sizing

### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of `perspective` properties. |

### Code
For example:
###### SASS
```sass
#myDiv
  +perspective(1000px)
```
###### SCSS
```scss
#myDiv{
  @include perspective(1000px);
}
```
###### CSS output
```css
#myDiv{
  -webkit-perspective: 1000px;
  -moz-perspective: 1000px;
  perspective: 1000px;
}
```