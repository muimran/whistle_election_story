<script>
  import { base } from '$app/paths';

  export let caption = "";
</script>

<div class="hero-container">
  <!-- 1. The Image - Using height: auto to preserve natural position -->
  <img src="{base}/images/header_photo.jpeg" alt="জনসভার মঞ্চে মাইক্রোফোন, সামনে মানুষের ভিড় (এআই দিয়ে তৈরি ইলাস্ট্রেশন)" class="hero-image" />

  <!-- 2. The Gradient Overlay - Absolute so it doesn't push the image -->
  <div class="fade-overlay"></div>
</div>

<!-- 3. The Caption - Outside the container so the fade doesn't cover it -->
{#if caption}
  <p class="hero-caption">{caption}</p>
{/if}

<style>
  .hero-container {
    position: relative;
    width: 100%;
    /* Remove fixed VH height to let the image breathe naturally */
    overflow: hidden;
    background-color: #fff; 
  }

  .hero-image {
    width: 100%;
    height: auto; /* Natural height prevents "pushing" or cropping */
    display: block;
  }

  .fade-overlay {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    /* Covers the bottom 10% for a subtle transition */
    height: 12%; 
    
    /* Fade from transparent to solid white */
    background: linear-gradient(
      to bottom, 
      rgba(255, 255, 255, 0) 0%, 
      rgba(255, 255, 255, 1) 100%
    );
    
    pointer-events: none;
    z-index: 2;
  }

  .hero-caption {
    margin: 0 0 4px 0;
    padding-right: 20px;
    text-align: right;
    font-size: 17px;
    line-height: 26px;
    color: #6d6d6d;
    font-style: italic;
  }
</style>