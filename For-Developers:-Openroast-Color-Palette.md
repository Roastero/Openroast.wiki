In order to keep our color palette uniform across all of the Openroast applications, please follow the color guidelines outlined below. 

## Main Colors
- White: #fff
- Blue: #2aa1d3
- Green: #8ab71b
- Red: #ee4e10
- Yellow: #f0b017
- Dark Gray: #23252b
- Medium Gray: #2e3138
- Light Gray: #444953

### Darkened Colors
All web based colors should be darkened at 15% via css. See example below:

```SCSS
background-color: darken($blue, 15%)
```

Qt does not allow the darken css tag, and therefore the actual color
values need to be entered.

- Blue: #047bad
- Green: #649100
- Yellow: #ca8a00