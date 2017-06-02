# box-shadow Mixin
To make a cross-browser `box-shadow`, use this mixin.

## How to use box-shadow

### Parameters
| Param | Usage | Optional | Default Value |
| --- | --- | --- | --- |
| $val | The value of `box-sizing` properties. | YES | `0px 0px 2px 1px rgba(0,0,0,0.2)` |

### Modes of usage
There are three ways for using this mixin.

#### Default usage
The your value will be used.
For example:

###### SASS
```sass
#myDiv
  +box-shadow(0 0 1px 1px rgba(0,0,0,0.2))
```
###### SCSS
```scss
#myDiv{
  @include box-shadow(0 0 1px 1px rgba(0,0,0,0.2));
}
```
###### CSS output
```css
#myDiv{
  -webkit-box-shadow: 0 0 1px 1px rgba(0,0,0,0.2);
  -moz-box-shadow: 0 0 1px 1px rgba(0,0,0,0.2);
  box-shadow: 0 0 1px 1px rgba(0,0,0,0.2);
}
```

#### Using without any parameters
The default value will be used.
For example:

###### SASS
```sass
#myDiv
  +box-shadow()
```
###### SCSS
```scss
#myDiv{
  @include box-shadow();
}
```
###### CSS output
```css
#myDiv{
  -webkit-box-shadow: 0px 0px 2px 1px rgba(0,0,0,0.2);
  -moz-box-shadow: 0px 0px 2px 1px rgba(0,0,0,0.2);
  box-shadow: 0px 0px 2px 1px rgba(0,0,0,0.2);
}
```

#### Using with a declared string
It's possible to put `"flat"` string in it's parameter to make a beautiful flat shadow.
(The value of `$bshadow-flat-0_050cm` variable will be used).
For example:

###### SASS
```sass
#myDiv
  +box-shadow("flat")
```
###### SCSS
```scss
#myDiv{
  @include box-shadow("flat");
}
```
###### CSS output
```css
#myDiv{
  -webkit-box-shadow: 0.050cm 0.050cm 0 0 rgba(0,0,0,0.2);
  -moz-box-shadow: 0.050cm 0.050cm 0 0 rgba(0,0,0,0.2);
  box-shadow: 0.050cm 0.050cm 0 0 rgba(0,0,0,0.2);
}
```