<script lang="ts">
    import '../app.css';
    import favicon from '$lib/assets/favicon.svg';

    let {children} = $props();
</script>

<svelte:head>
  <title>Garasi Frame - Elegant Picture Frames</title>
  <meta
      content="Garasi Frame offers a wide selection of high-quality picture frames with custom sizes, materials, and designs for individual and reseller customers."
      name="description"/>
  <meta content="picture frame, custom frame, Garasi Frame, frame business, wood frame, reseller frame"
        name="keywords"/>
  <meta content="Garasi Frame - Elegant Picture Frames" property="og:title"/>
  <meta
      content="Handcrafted picture frames for every memory. Custom sizes, materials, and designs for individual and reseller customers."
      property="og:description"/>
  <meta content="website" property="og:type"/>
  <link href={favicon} rel="icon"/>
</svelte:head>

<div class="px-8 md:px-16 lg:px-24">
  {@render children?.()}
</div>
