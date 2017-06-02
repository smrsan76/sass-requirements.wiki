# tranform Mixin
To make a cross-browser `transform`, use this mixin.

## How to use transform

### Parameters
| Param | Usage | Optional | Default Value |
| --- | --- | --- | --- |
| $val | The value of `transform` properties. | YES | `inherit` |

### Code
For example:
###### SASS
```sass
#myDiv
  +transform(rotate(180deg))
```
###### SCSS
```scss
#myDiv{
  @include transform(rotate(180deg));
}
```
###### CSS output
```css
#myDiv{
  -webkit-transform: rotate(180deg);
  -moz-transform: rotate(180deg);
  -ms-transform: rotate(180deg);
  -o-transform: rotate(180deg);
  transform: rotate(180deg);
}
```