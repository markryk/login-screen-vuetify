<template>
  <v-app>
    <v-main>
      <AdminForm/>
    </v-main>
  </v-app>
</template>

<script>
import AdminForm from './components/AdminForm.vue';

export default {
  name: 'App',

  components: {
    AdminForm
  },

  data: () => ({
    //
  }),
}
</script>
