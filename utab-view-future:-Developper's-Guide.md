brief memo, must be rewritten

# Overview
 - Vue (Vue-router + Vuex + Element UI)

# Files

 - src/components - grobal components
 - src/pages - each pages & local components
 - src/store.js - global Vuex Store
 - src/route.js - global Routing Endpoints

# Structure

## Pages

<pre>
+----index.html---------------+
|+----Vue--------------------+|
||+----UtabHeader Component-+||
|||     Each Pages          |||
||+-------------------------+||
|+---------------------------+|
+-----------------------------+
</pre>

## Stores

<pre>
[page-component] mounted() @src/pages/?.vue -> [store] initialize @ src/stores.js ( -> Background APIs -> ) -> [store] getters @ src/stores.js
[page-component] events @src/pages/?.vue -> [store] actions @ src/stores.js -> Background APIs (Utab, Auth, ...etc) @ src/stores.js & src/lib/?.js
</pre>
