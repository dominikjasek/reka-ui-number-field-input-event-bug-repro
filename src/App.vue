<script setup lang="ts">
import {
  NumberFieldDecrement,
  NumberFieldIncrement,
  NumberFieldInput,
  NumberFieldRoot,
} from "reka-ui";
import { Form, Field } from "vee-validate";

const mustBeUnder5 = (value) => {
  if (!value) {
    return "this field is required";
  }

  if (value > 5) {
    return "the value must be under 5";
  }

  return true;
};

const onSubmit = (values) => {
  alert(JSON.stringify(values, null, 2));
};

</script>

<template>
  <Form
    :initial-values="{
      numberField: 3,
    }"
    @submit="onSubmit"
  >
    <Field
      name="numberField"
      validateOnInput
      :rules="mustBeUnder5"
      v-slot="{ field, errors }"
    >
      <NumberFieldRoot
        :name="field.name"
        @input="field.onInput"
        v-model="field.value"
        @update:model-value="field['onUpdate:modelValue']"
      >
        <NumberFieldDecrement> - </NumberFieldDecrement>
        <NumberFieldInput />
        <NumberFieldIncrement> + </NumberFieldIncrement>
      </NumberFieldRoot>
      <span>{{ errors[0] }}</span>
    </Field>
    <button type="submit">Submit</button>
  </Form>
</template>
