# text-stroke Mixin
To making text stroke by using text-shadow, use this mixin.

## How to use text-stroke

### Parameters
| Param | Usage | Optional |
| --- | --- | --- |
| $fg-color | The value of `color` property. | NO |
| $stroke-color | The color of text-shadow. | YES |

### Modes of usage
There are two ways for using this mixin.

#### Using both parameters
It will act similar to explanations in [parameters table](#parameters).
For example:

###### SASS
```sass
#myDiv
  +text-stroke(white, red)
```
###### SCSS
```scss
#myDiv{
  @include text-stroke(white, red);
}
```
###### CSS output
```css
#myDiv{
  color: white;
  text-shadow: -1px -1px 0 red,
                1px -1px 0 red,
               -1px 1px 0 red,
                1px 1px 0 red;
}
```

#### Using just the first parameter
In this case, it will not specify any colors for the value of `color` property.
For example:

###### SASS
```sass
#myDiv
  +text-stroke(red)
```
###### SCSS
```scss
#myDiv{
  @include text-stroke(red);
}
```
###### CSS output
```css
#myDiv{
  text-shadow: -1px -1px 0 red,
                1px -1px 0 red,
               -1px 1px 0 red,
                1px 1px 0 red;
}
```