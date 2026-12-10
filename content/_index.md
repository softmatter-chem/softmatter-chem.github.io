---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

sections:
  # 1. Homepage introduction
  - block: hero
    content:
      title: |
        Soft Matter Chemistry
        Research Group
      image:
        filename: welcome.jpg
      text: |

        @Yantai University
        
        Our research focuses on DNA nanotechnology, molecular self-assembly, colloidal systems, and functional soft materials.



# 2. Research highlights
  - block: markdown
    content:
      title: Research Highlights
      text: |
        <div class="row g-4">

          <div class="col-12 col-md-4 text-center">
            <img src="/research/highlights-01.jpg"
                 class="img-fluid"
                 style="width:100%; aspect-ratio:4/5; object-fit:cover;"
                 alt="PI 02">
            <h3 class="mt-3"> </h3>
            <p> </p>
            <p>Hydrophobic eutectogels for stable underwater sensing and distress alarms</p>
            <p>Mater. Horiz. 2025 <a href="https://doi.org/10.1039/d5mh01437a">Read the full text →</a></p>
          </div>


          <div class="col-12 col-md-4 text-center">
            <img src="/research/highlights-02.jpg"
                 class="img-fluid"
                 style="width:100%; aspect-ratio:4/5; object-fit:cover;"
                 alt="PI 03">
            <h3 class="mt-3"> </h3>
            <p> </p>
            <p>Controlled fabrication of aerogels for water/ion transport applications</p>
            <p>Chem. Eng. J. 2026 <a href="https://doi.org/10.1016/j.cej.2025.171720">Read the full text →</a></p>
          </div>


          <div class="col-12 col-md-4 text-center">
            <img src="/research/highlights-03.png"
                 class="img-fluid"
                 style="width:100%; aspect-ratio:4/5; object-fit:cover;"
                 alt="PI 01">
            <h3 class="mt-3"> </h3>
            <p>Engineering DNA nanostructure flexibility through molecular spacers</p>
            <p>Soft Matter 2025 <a href="https://doi.org/10.1039/D4SM01028K">Read the full text →</a></p>
          </div>


        </div>
    design:
      columns: '1'



  # 3. Latest news
  - block: collection
    content:
      title: Latest News
      subtitle:
      text:
      count: 2
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: post
    design:
      view: card
      columns: '1'



  # 4. Latest preprints
  - block: collection
    content:
      title: Latest Publications
      text: ""
      count: 2
      filters:
        folders:
          - publication
        publication_type: ''
    design:
      view: citation
      columns: '1'



  # 5. Team page link
  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./people/" cta_text="Meet the team →" %}}
    design:
      columns: '1'
---