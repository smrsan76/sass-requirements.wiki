# transition Mixin
To make a cross-browser `transition`, use this mixin.

## How to use transition

### Parameters
| Param | Usage | Optional | Default Value |
| --- | --- | --- | --- |
| $val | The value of `transition` properties. | YES | `inherit` |

### Code
For example:
###### SASS
```sass
#myDiv
  +transition(all ease 0.3s)
```
###### SCSS
```scss
#myDiv{
  @include transition(all ease 0.3s);
}
```
###### CSS output
```css
#myDiv{
  -webkit-transition: all ease 0.3s;
  -moz-transition: all ease 0.3s;
  -o-transition: all ease 0.3s;
  transition: all ease 0.3s;
}
```