# How to use _vars.sass variables
To use it's predefined variables you should know about their naming rule.
It means that some prefixes should be used before variable names. (depended on their value)

## Color Prefix
Use `color-` prefix before the name of variables that they include color value.
For example:
###### SASS
```sass
#myDiv
    background: $color-light-red
```
###### SCSS
```scss
#myDiv{
    background: $color-light-red;
}
```
## Box Shadow Prefix
Use `bshadow-` prefix before the name of variables that they include shadow value for `box-shadow` property.
For example:
###### SASS
```sass
#myDiv
    box-shadow: $bshadow-flat-0_075cm
```
###### SCSS
```scss
#myDiv{
    box-shadow: $bshadow-flat-0_075cm;
}
```
## Text Shadow Prefix
Use `tshadow-` prefix before the name of variables that they include shadow value for `text-shadow` property.
For example:
###### SASS
```sass
#myDiv
    text-shadow: $tshadow-flat-0_050cm
```
###### SCSS
```scss
#myDiv{
    text-shadow: $tshadow-flat-0_050cm
}
```