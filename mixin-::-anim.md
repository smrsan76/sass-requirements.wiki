# anim Mixin
To make a cross-browser `animation`, use this mixin.

## How to use anim

### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of `animation` properties. |

### Code
For example:
###### SASS
```sass
#myDiv
  +anim(myAnim linear 5s)
```
###### SCSS
```scss
#myDiv{
  @include anim(myAnim linear 5s);
}
```
###### CSS output
```css
#myDiv{
  -webkit-animation: myAnim linear 5s;
  -o-animation: myAnim linear 5s;
  animation: myAnim linear 5s;
}
```