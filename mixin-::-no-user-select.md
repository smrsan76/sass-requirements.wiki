# no-user-select Mixin
To avoid the object selection of users in cross-browser cases, use this mixin.

## How to use no-user-select
### Parameters
> No parameters !

### Code
For example:
###### SASS
```sass
#myDiv
  +no-user-select()
```
###### SCSS
```scss
#myDiv{
  @include no-user-select();
}
```
###### CSS output
```css
#myDiv{
  -webkit-user-select: none;  /* Chrome all / Safari all */
  -moz-user-select: none;     /* Firefox all */
  -ms-user-select: none;      /* IE 10+ */
  user-select: none;          /* Likely future */
}
```