---
title: ""
template: home.html
---

<style>
    /* hide page title */
    .md-typeset h1,
    .md-source-file {
        display: none;
    }
    .hero {
        align-content: center;
        display: flex;
        align-items: center;
        justify-content: center;
        text-align: center;
    }

    .kima-logo {
        position: relative;
        display: inline-block;
        width: 100%;
    }

    .hero .circle-image {
        display: block;
        width: 306px;
    }

    .santa-hat {
        position: absolute;
        width: 160px;
        top: -10px;
        right: 160px;
        transform: scaleX(-1) rotate(25deg);
        transform-origin: bottom center;
        pointer-events: none;
    }

    .cta-buttons {
        padding-top: 100px;
    }
</style>

<div class="hero">
    <div class="col-lg-4 col-md-6 text-center">
        <div id="element" class="kima-logo">
          <img src="assets/logo_transparent.png" alt="kima" class="circle-image" />
          <img src="assets/santa-hat.png" class="santa-hat" alt="" />
        </div>
        <!--  -->
        <p class="text-muted wow animated slideInUp" data-wow-delay=".15s">
            A data analysis framework <br /> for exoplanet detection
        </p>
        <!--  -->
        <!-- <details> -->
            <!-- <summary> -->
            <!-- Contribute to kima's documentation -->
            <!-- <button class="md-button md-button--primary">Documentation</button> -->
            <!-- </summary> -->
            <!-- Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum. -->
        <!-- </details> -->
        <!--  -->
        <div class="cta-buttons">
            <a href="docs">
                <button class="md-button md-button--primary">Documentation</button>
                <!-- <button class="md-button">Documentation</button> -->
            </a>
        </div>
    </div>
</div>
  
