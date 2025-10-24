<script setup lang="ts">
import {
  NumberFieldDecrement,
  NumberFieldIncrement,
  NumberFieldInput,
  NumberFieldRoot,
} from "reka-ui";
import { Form, Field } from "vee-validate";
import { ref, onMounted } from "vue";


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

const myRef = ref<any>(null);
onMounted(() => {
  // print all input elements
  const inputElements = myRef.value.$el.querySelectorAll('input');
  // remove last input element
  inputElements[inputElements.length - 1]?.remove();
});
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
        ref="myRef"
        :name="field.name"
        @input="field.onInput"
        @blur="field.onBlur"
        @change="field.onChange"
        v-model="field.value"
        @update:model-value="field['onUpdate:modelValue']"
      >
        <label for="numberField"> cedulka </label>
        <div>
          <NumberFieldDecrement>
            <div>-</div>
          </NumberFieldDecrement>
          <NumberFieldInput id="numberField" />
          <NumberFieldIncrement>
            <div>+</div>
          </NumberFieldIncrement>
        </div>
      </NumberFieldRoot>
      <span>{{ errors[0] }}</span>
    </Field>
    <button type="submit">Submit</button>
  </Form>
</template>
