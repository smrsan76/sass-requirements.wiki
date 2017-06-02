# word-break Mixin
Does "word-break" in cross-browser way.

## How to use word-break

### Parameters
> No parameters !

### Code
For example:

###### SASS
```sass
#myDiv
  +word-break()
```
###### SCSS
```scss
#myDiv{
  @include word-break();
}
```
###### CSS output
```css
#myDiv{
  white-space: pre-wrap;
  word-break: break-all;
  /* For Chrome and IE */
  word-wrap: break-word;
}
```