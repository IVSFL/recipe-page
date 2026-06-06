<template>
  <v-app color="background">
    <v-app-bar color="accent">
      <h1 class="text-headline-large pa-4">Рецепты блюд на любой вкус</h1>
    </v-app-bar>

    <v-app-main>
      <RecipeList class="mt-16"/>
    </v-app-main>
  </v-app>
</template>

<script>
import RecipeList from './components/RecipeList.vue';

export default {
  name: 'App',
  components: {
    RecipeList,
  }
}
</script>