# Using Renderer2

![1- Using Renderer2 _ Custom Directive](https://github.com/durmax/AngularTutorial/assets/66137962/dc657912-ab0a-4f91-b917-3c4197e810f0)

https://angular.io/api/core/Renderer2

# @HostListner

![2- @HostListner](https://github.com/durmax/AngularTutorial/assets/66137962/5835f577-71d1-49ca-8ee9-93126b1b7c91)

# @HostBinding
## styles, prefixed by style.
![3- @HostBinding](https://github.com/durmax/AngularTutorial/assets/66137962/fce2de0f-97e3-43f9-9ed7-f75a943431d0)

## classes, prefixed by class.
`@HostBinding('class.valid') get valid() {return this.control.valid;}`

In this example, the get valid() function serves as a getter method, and it will be called to determine the value of the 'valid' class binding. The this.control.valid expression is evaluated within the getter function.

Depending on the value of `this.control.valid`, Angular adds or removes the valid class from the host element automatically.

## attributes, prefixed by attr.
`@HostBinding('attr.data-custom-attribute') customAttribute = 'example-value';`