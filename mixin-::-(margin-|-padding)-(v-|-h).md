# [margin | padding]-[v | h] Mixin(s)
These mixins will help you to use vertical/horizontal margin/padding together in a short way.
> Not recommended for browsers

## How to use box-sizing

### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of (`margin-top` and `margin-bottom`) or (`margin-right` and `margin-left`) or (`padding-top` and `padding-bottom`) or (`padding-right` and `padding-left`) properties. |

### Code
For example:
###### SASS
```sass
#myDiv
  //vertical margin
  +margin-v(5px)
  //horizontal margin
  +margin-h(25px)
  /******************/
  //vertical padding
  +padding-v(5px)
  //horizontal padding
  +padding-h(25px)
```
###### SCSS
```scss
#myDiv{
  //vertical margin
  @include margin-v(5px);
  //horizontal margin
  @include margin-h(25px);
  /******************/
  //vertical padding
  @include padding-v(5px);
  //horizontal padding
  @include padding-h(25px);
}
```
###### CSS output
```css
#myDiv{
  /*vertical margin*/
  margin-top: 5px;
  margin-bottom: 5px;
  /*horizontal margin*/
  margin-left: 25px;
  margin-right: 25px;
  /******************/
  /*vertical padding*/
  padding-top: 5px;
  padding-bottom: 5px;
  /*horizontal padding*/
  padding-left: 25px;
  padding-right: 25px;
}
```