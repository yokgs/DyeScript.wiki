# Style keyword

`style` is used to define elements properties

### syntaxe 
```dye
style element property value
```

we can use it as the following example : 

```dye
style body margin 0px
style body padding 0px

```

we can also chain properties of the same element

```dye
style body margin 0px padding 0px
```

we can combine properties with same value as one property

```dye
style body margin,padding 0px
```

the result is the same for all examples above

```css
body {
  padding: 0px;
  margin: 0px;
}
```