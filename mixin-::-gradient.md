# gradient Mixin
To make a cross-browser gradients with supple arguments, use this mixin.

## How to use gradient

### Parameters
| Param | Usage | Optional | Default Value
| --- | --- | --- | --- |
| $adjustment | Color and percentage adjustment for gradient | NO | No Default Value |
| $dir | Direction of gradient | YES | `top` |
| $default-bg | Default `background-color` property value | YES | "" |
| $gradient-mode | Specifies the mode of gradient, such as `linear`, `radial` and etc. | YES | linear |

### Modes :: many ways to use it !!!
There is a rule that says "If no value has set for an optional parameter, the default value will be used".
Be careful and follow this rule.

For example:

###### SASS
```sass
#myDiv
  +gradient("#{$color-light-blue} 5%, #{$color-light-green}", left, null, radial)
```
###### SCSS
```scss
#myDiv{
  @include gradient("#{$color-light-blue} 5%, #{$color-light-green}", left, null, radial);
}
```
###### CSS output
```css
#myDiv{
  background: -webkit-radial-gradient(left,#39d5ff 5%, #5efca1); /* For Safari 5.1 to 6.0 */
  background: -o-radial-gradient(left,#39d5ff 5%, #5efca1); /* For Opera 11.1 to 12.0 */
  background: -moz-radial-gradient(left,#39d5ff 5%, #5efca1); /* For Firefox 3.6 to 15 */
  background: radial-gradient(at left,#39d5ff 5%, #5efca1); /* Standard syntax */
}
```