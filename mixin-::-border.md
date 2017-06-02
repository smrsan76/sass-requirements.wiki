# border Mixin
To make `direction` properties shorter, use this mixin.

## How to use border

### Parameters
| Param | Usage | Optional |
| --- | --- | --- |
| $mode | The mode of `border-[mode]` property. | YES |
| $val | The value of `border-[mode]` property. | No |

### Modes of usage
There are two ways for using this mixin.

#### Using both parameters
If you use both parameters their usage is similar to the explanation of [parameters table](#parameters).
For example:

###### SASS
```sass
#myDiv
  +border(color; $color-blue)
```
###### SCSS
```scss
#myDiv{
  @include border(color; $color-blue);
}
```
###### CSS output
```css
#myDiv{
  border-color: #3498db;
}
```

#### Using just first parameter
If you use just the first parameter, the value of this parameter will used as the value of simple `border` property.
For example:

###### SASS
```sass
#myDiv
  +border(1px solid black)
```
###### SCSS
```scss
#myDiv{
  @include border(1px solid black);
}
```
###### CSS output
```css
#myDiv{
  border: 1px solid black;
}
```