# backface-visib Mixin
To make a cross-browser `backface-visib`, use this mixin.

## How to use backface-visib

### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of `backface-visib` properties. |

### Code
For example:

###### SASS
```sass
#myDiv
  +backface-visib(visible)
```
###### SCSS
```scss
#myDiv{
  @include backface-visib(visible);
}
```
###### CSS output
```css
#myDiv{
  -webkit-backface-visibility: visible;
  -moz-backface-visibility: visible;
  backface-visibility: visible;
}
```