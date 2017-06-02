# Box-sizing Mixin
To make a cross-browser `box-sizing`, use this mixin.
## How to use box-sizing
### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of `box-sizing` properties. |
### Code
For example:
###### SASS
```sass
#myDiv
  +box-sizing(border-box)
```
###### SCSS
```scss
#myDiv{
  @include box-sizing(border-box);
}
```
###### CSS output
```css
#myDiv{
  -webkit-box-sizing: box-sizing;
  -moz-box-sizing:  box-sizing;
  box-sizing:  box-sizing;
}
```