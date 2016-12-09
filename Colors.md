### Color Primitives
The existing Weaveworks palette consists of these colors (names were generated using this site: http://chir.ag/projects/name-that-color).

| Sass Variable | Hex | Sample |
|-----------|------------|------------|
| $white       |        #fff |     This     
| $gray     |      #aaaaaa |    column    
| $lightgray       |        #d7d7d7 |     will     
| $lavender         |          #8383ac |      be      
| $gunpowder       |       #3c3c5b |    center    
| $sand    |     #f5f4f4 |   aligned

These variables are provided by the `weaveworks-ui-components` stylesheets and can be used to declare more meaninful local constants, like so:
```sass
$backgroundColor: $sand;
$textColor: $gunpowder;

body{
 background-color: $backgroundColor;
}
```


Instructions on using stylesheets: https://github.com/weaveworks/ui-components#importing-styles