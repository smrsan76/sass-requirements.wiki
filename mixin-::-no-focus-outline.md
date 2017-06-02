# no-focus-outline Mixin
To avoid showing outlines when users focused on an input element, use this mixin.

## How to use no-focus-outline

### Parameters
> No parameters !

### Code
For example:

###### SASS
```sass
#myDiv
  +no-focus-outline()
```
###### SCSS
```scss
#myDiv{
  @include no-focus-outline();
}
```
###### CSS output
```css
#myDiv{ }
#myDiv:focus{
  outline: outline: 0 !important;
}
#myDiv::-moz-focus-inner{
  border: 0;
}
```