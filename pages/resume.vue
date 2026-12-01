<template lang="pug">
  div.resume-page
    div.container
      h1 Resume
      p Here's my resume as a PDF.
      a.button(:href="pdfUrl" target="_blank" rel="noopener") View PDF
      a.download(:href="pdfUrl" download) Download
</template>

<script>
export default {
  name: 'ResumePage',
  data() {
    return {
      pdfUrl: '/resume/mason_gentry_resume.pdf'
    }
  },
  head() {
    return {
      title: 'Resume'
    }
  },
  // This page is for masongentry.com only; the agency site shares these pages
  asyncData({ error }) {
    if (process.env.IS_AGENCY) {
      return error({ statusCode: 404, message: 'Page not found' })
    }
  },
  mounted() {
    // The layout's background is shared store state; match /founders
    this.$store.commit('updateState', {field: 'backgroundColor', value: '#F8F7F4'})
    this.$store.commit('updateState', {field: 'textColor', value: '#1D1E20'})
    this.$store.commit('updateState', {field: 'pageBackgroundColor', value: null})
    this.$store.commit('updateState', {field: 'pageTextColor', value: null})
  }
}
</script>

<style lang="sass" scoped>
.resume-page
  background-color: #F8F7F4
  color: #1D1E20
  min-height: 100vh
  padding: 120px 40px 80px

.container
  max-width: 650px
  padding-left: 0
  padding-right: 0

h1
  font-size: 32px
  font-weight: 600
  margin-bottom: var(--space-xs)

p
  font-size: 18px !important
  line-height: 1.6 !important
  margin-bottom: var(--space-s) !important

.button
  display: inline-block
  background-color: #1D1E20
  color: #F8F7F4
  font-size: 16px
  font-weight: 600
  padding: 12px 24px
  border-radius: 6px
  text-decoration: none !important

.download
  margin-left: var(--space-s)
  color: inherit
  font-size: 16px
  text-decoration: underline !important

@media (max-width: 768px)
  .resume-page
    padding: 90px 15px 60px
</style>
