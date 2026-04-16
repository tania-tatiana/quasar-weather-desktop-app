<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated class="glass-header">
      <q-toolbar>
        <q-icon name="filter_drama" size="md" class="logo-icon q-mr-sm" />

        <q-toolbar-title class="brand-title"> Погода у моєму місті </q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>
