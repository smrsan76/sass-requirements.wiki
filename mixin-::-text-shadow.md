# text-shadow Mixin
To make a cross-browser `text-shadow`, use this mixin.

## How to use text-shadow

### Parameters
| Param | Usage |
| --- | --- |
| $val | The value of `text-sizing` properties. |

### Modes of usage
There are two ways for using this mixin.

#### Default usage
The your value will be used.
For example:

###### SASS
```sass
#myDiv
  +text-shadow(0 0 1px 1px rgba(0,0,0,0.2))
```
###### SCSS
```scss
#myDiv{
  @include text-shadow(0 0 1px 1px rgba(0,0,0,0.2));
}
```
###### CSS output
```css
#myDiv{
  -webkit-text-shadow: 0 0 1px 1px rgba(0,0,0,0.2);
  -moz-text-shadow: 0 0 1px 1px rgba(0,0,0,0.2);
  text-shadow: 0 0 1px 1px rgba(0,0,0,0.2);
}
```

#### Using with a declared string
It's possible to put `"flat"` string in it's parameter to make a beautiful flat shadow.
(The value of `$tshadow-flat-0_050cm` variable will be used).
For example:

###### SASS
```sass
#myDiv
  +text-shadow("flat")
```
###### SCSS
```scss
#myDiv{
  @include text-shadow("flat");
}
```
###### CSS output
```css
#myDiv{
  -webkit-text-shadow: 0.050cm 0.050cm 0 rgba(0,0,0,0.2);
  -moz-text-shadow: 0.050cm 0.050cm 0 rgba(0,0,0,0.2);
  text-shadow: 0.050cm 0.050cm 0 rgba(0,0,0,0.2);
}
```