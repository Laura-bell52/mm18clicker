<template>
  <div>
    <button @click="$emit('clicked')">Click me</button>
    <p>Автокликер активен: {{ auto ? 'Да' : 'Нет' }}</p>
  </div>
</template>

<script>
export default {
  props: ['auto'],
  mounted() {
    if (this.auto) {
      this.timer = setInterval(() => {
        this.$emit('clicked');
      }, 1000); // каждая секунда
    }
  },
  beforeUnmount() {
    clearInterval(this.timer);
  }
}
</script>
