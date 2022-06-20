Make your service look and feel like Osirium. If you are using the [asset] in [resource], the coded examples in the Design System will not need any additional styling. If you need to apply styles manually, you should still follow existing Osirium conventions. For example, do not assign new meanings to colours, do not change the style of buttons or adjust the thickness of borders on form inputs.

# Colour
## Colour contrast
You must make sure that the contrast ration of text and interactive elements in your service meets [level AA of the Web Content Accessibility Guidelines (WCAG 2.1)](https://www.w3.org/TR/WCAG21/#contrast-minimum).

## Main colours
If you are using a frontend kit, use the Sass variables provided rather than copying the hexadecimal (hex) colour values. For example, use `$osi-brand-colour-primary` rather than `#003388`. This means that your service will always use the most recent colour palette whenever you update. Only use the variables in the context they’re designed for. In all other cases, you should reference the colour palette directly. For example, if you wanted to use red, you should use `$osi-colour("red")` rather than `$osi-error-colour`.

## Text
|Sample             |Saas variable                      |Hex             |   
|-------------------|-----------------------------------|----------------|
|![image](https://user-images.githubusercontent.com/49647078/174646463-9701cce7-ce0e-4af5-8fe6-899a20f3176a.png)|`$osi-text-colour`                 |`​#0a0a0a`       |   
|![image](https://user-images.githubusercontent.com/49647078/174646512-ddb7341d-1dd6-4305-a248-538095292195.png)|`$osi-text-colour-secondary`       |`​#818181`       |         
<svg height="210" width="500">
  <polygon points="200,10 250,190 160,210" style="fill:lime;stroke:purple;stroke-width:1" />
</svg>
# Images

# Layout

# Spacing

# Typography
