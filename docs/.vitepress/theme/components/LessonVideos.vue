<script setup lang="ts">
const lessons = [
  {
    part: 1,
    duration: "39 min",
    id: "wj9aBlol4eI",
    title: "The Mindset Behind Successful AI Projects",
    description: "Question the first answer, test assumptions, and frame the problem before you build.",
    alt: "Think before you build. Rajiv Shah considers the problem beside the AI Problem Framing book. Part 1.",
  },
  {
    part: 2,
    duration: "68 min",
    id: "JYFvO9xx79A",
    title: "How to Frame Your AI Project: The GOATS Loop",
    description: "Work through Goal, Operating Assumptions, Alternatives, Trade-offs, and Signals on your own project.",
    alt: "How to frame your AI project. Rajiv Shah points to the five steps of the GOATS Loop. Part 2.",
  },
  {
    part: 3,
    duration: "40 min",
    id: "vtA9GxvCyfw",
    title: "Diagnose Your AI Project",
    description: "Check whether there is signal, whether the system is cheating, and whether the metric reflects the job.",
    alt: "Diagnose your AI project. Rajiv Shah examines conflicting results with a magnifying glass. Part 3.",
  },
  {
    part: 4,
    duration: "36 min",
    id: "CXsUCrKWRzI",
    title: "Decision Time: Tune, Pivot, or Stop?",
    description: "Use the evidence to decide what to change, when to keep tuning, and when to stop.",
    alt: "Decision time. Rajiv Shah considers three choices: tune, pivot, or stop. Part 4.",
  },
];
</script>

<template>
  <div class="video-grid lesson-grid">
    <a
      v-for="lesson in lessons"
      :key="lesson.part"
      class="video-card"
      :href="`https://www.youtube.com/watch?v=${lesson.id}&list=PLfqKKLgZ_dyA`"
    >
      <img
        :src="`/images/videos/lesson-${lesson.part}.jpg`"
        :alt="lesson.alt"
        width="1280"
        height="720"
        loading="lazy"
      >
      <span class="lesson-meta">Lesson {{ lesson.part }} · {{ lesson.duration }}</span>
      <strong>{{ lesson.title }}</strong>
      <span>{{ lesson.description }}</span>
    </a>
  </div>
</template>
