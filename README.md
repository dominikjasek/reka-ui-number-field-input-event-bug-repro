# reka-ui-number-field-repro

### Motivation

I want to be able to use [Reka-UI NumberField](https://reka-ui.com/docs/components/number-field#input) together with [Vee-Validate validation on input](https://vee-validate.logaretm.com/v4/guide/components/validation/#customizing-validation-triggers). 

Therefore I need to add 

```ts
@input="field.onInput"
```

to `<NumberFieldRoot />` (or `<NumberFieldInput />`, doesn't matter, bug is for both). 

### Bug description

When I type on keyboard, there are two bugs:

1) Warning about incorrect prop type
   
   <img width="410" height="131" alt="image" src="https://github.com/user-attachments/assets/7c190631-2902-4276-a534-c9449bdd48b2" />
   
```js
   [Vue warn]: Invalid prop: type check failed for prop "modelValue". Expected Number | Null, got String with value "32". 
  at <NumberFieldRoot name="numberField" modelValue="32" onUpdate:modelValue= (2) [ƒ, ƒ] > 
  at <Field name="numberField" validateOnInput="" rules=fn<mustBeUnder5> > 
  at <Form initial-values= {numberField: 3} onSubmit=fn<onSubmit> > 
  at <App>
```
  
2) I am unable to type negative numbers. When I select whole text and type `-`, it does nothing. If I type `-` again, it works.

See following video:

https://github.com/user-attachments/assets/b79d2c60-17fd-4cd1-82ea-4cf852ae6e58



## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```
