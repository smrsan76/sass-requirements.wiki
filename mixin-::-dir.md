# dir Mixin
To make `direction` property shorter, use this mixin.

## How to use dir

### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of box-sizing property. |

### Code
For example:
###### SASS
```sass
#myDiv
  +dir(rtl)
```
###### SCSS
```scss
#myDiv{
  @include dir(rtl);
}
```
###### CSS output
```css
#myDiv{
  direciton: rtl;
}
```