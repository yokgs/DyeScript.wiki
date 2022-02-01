# ^ and {^} operators

^ and {^} are used to avoid repeating keywords and keep the size of the script reasonable

the following scripts present some use cases of the operators
```dye
style body margin 0px
style body padding 0px
```

```dye
style body margin 0px
^ ^ padding ^
```

```dye 
style button border none 
style button border-right 1px_solid_#000
```

```dye 
style button border none 
^ ^ {^}-right 1px_solid_#000
```

