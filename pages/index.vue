<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-3xl font-bold mb-6 text-center">
      Welcome to Nuxt.js Practice
    </h1>

    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
      <p class="text-lg mb-4">
        Hello, React developer! Ready to learn Vue.js and Nuxt.js?
      </p>
      <p class="mb-4">
        This is your first Nuxt.js page. In Nuxt, pages are automatically routed
        based on their file name.
      </p>

      <div class="mt-6">
        <h2 class="text-xl font-semibold mb-3">Key Nuxt.js Concepts:</h2>
        <ul class="list-disc pl-6 space-y-2">
          <li>
            <strong>File-based routing:</strong> Files in pages/ become routes
          </li>
          <li>
            <strong>Auto-imports:</strong> Components, composables, and
            utilities are auto-imported
          </li>
          <li>
            <strong>Server-side rendering:</strong> SEO-friendly by default
          </li>
          <li><strong>Middleware:</strong> Route protection and logic</li>
          <li><strong>Modules:</strong> Extend functionality with plugins</li>
        </ul>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <div class="bg-blue-50 rounded-lg p-6">
        <h3 class="text-xl font-semibold mb-3">Vue.js vs React Concepts</h3>
        <ul class="list-disc pl-6 space-y-2">
          <li>
            <strong>State:</strong> React uses useState/useReducer; Vue uses
            reactive data/computed
          </li>
          <li>
            <strong>Templates:</strong> React uses JSX; Vue uses template syntax
          </li>
          <li>
            <strong>Components:</strong> React is function-based; Vue has
            Options API and Composition API
          </li>
          <li>
            <strong>Props:</strong> Similar concept but different implementation
          </li>
        </ul>
      </div>

      <div class="bg-green-50 rounded-lg p-6">
        <h3 class="text-xl font-semibold mb-3">Interview Tips</h3>
        <ul class="list-disc pl-6 space-y-2">
          <li>Emphasize your understanding of component-based architecture</li>
          <li>
            Mention transferable concepts like state management and lifecycle
          </li>
          <li>Show willingness to learn and adapt to new frameworks</li>
          <li>Highlight similarities between React and Vue concepts</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script setup>
// In Nuxt 3, we use the Composition API with <script setup>
// This is the recommended approach and similar to React hooks conceptually

// Example of reactive state in Vue (similar to React's useState)
const counter = ref(0);

// Example of a method (similar to functions in React components)
const increment = () => {
  counter.value++;
};
</script>
