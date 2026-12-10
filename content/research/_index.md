
---
title: Research
date: 2026-11-20

type: landing

sections:
  - block: markdown
    content:
      title: Research
      text: |
        Our research focuses on molecular self-assembly, colloidal engineering, and functional materials. We investigate advanced material systems spanning from programmable DNA nanostructures to functional soft materials and sensing applications.
        
        我们的研究涵盖分子自组装、胶体与界面化学以及功能材料，包括可编程 DNA 纳米结构、胶体软物质、响应性凝胶、气凝胶及多孔材料等体系，重点关注材料结构设计、界面调控与功能化，并探索其在传感及先进功能材料等领域的应用。

        ## Research Areas

        <style>
        .research-grid {
          display: grid;
          grid-template-columns: repeat(6, minmax(0, 1fr));
          gap: 28px 22px;
          margin-top: 24px;
        }
        .research-card {
          grid-column: span 2;
          min-width: 0;
        }
        .research-card:nth-child(4),
        .research-card:nth-child(5) {
          grid-column: span 3;
        }
        .research-card img {
          width: 100%;
          aspect-ratio: 16 / 9;
          object-fit: cover;
          border-radius: 5px;
          margin-bottom: 12px;
        }
        .research-card h3 {
          font-size: 1.05rem;
          margin: 4px 0 8px;
        }
        .research-card p {
          font-size: 0.9rem;
          color: var(--bs-secondary-color);
          line-height: 1.6;
        }
        @media (max-width: 767px) {
          .research-grid {
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 22px 14px;
          }
          .research-card,
          .research-card:nth-child(4),
          .research-card:nth-child(5) {
            grid-column: span 1;
          }
        }
        @media (max-width: 480px) {
          .research-grid {
            grid-template-columns: 1fr;
          }
        }
        </style>

        <div class="research-grid">

        <div class="research-card">
          <img src="/research/DNAnanotechnology.jpg" alt="DNA Nanotechnology">
          <h3>01. DNA Nanotechnology</h3>
          <p>Programmable DNA structures, molecular assembly and dynamic DNA systems.</p>
        </div>


        <div class="research-card">
          <img src="/research/soft-matter.jpg" alt="Functional Colloids and Soft Matter">
          <h3>02. Coacervates and Colloids</h3>
          <p>Coacervates, functional emulsions, responsive colloids and soft material interfaces.</p>
        </div>

        <div class="research-card">
          <img src="/research/aerogels.jpg" alt="Aerogels and Porous Materials">
          <h3>03. Aerogels and Porous Materials</h3>
          <p>Aerogels, porous networks, nanostructured materials and structure–property relationships.</p>
        </div>

        <div class="research-card">
          <img src="/research/antibacterials.jpg" alt="Colloidal Assembly and Engineering">
          <h3>04. Antibacterial Delivery & Food Packing Materials</h3>
          <p>Antibacterials, hydrogels, interfacial engineering and hierarchical structures.</p>
        </div>

        <div class="research-card">
          <img src="/research/underwater-sensing.png" alt="Functional Hydrogels and Underwater Sensing">
          <h3>05. Functional Hydrogels and Underwater Sensing</h3>
          <p>Conductive hydrogels, flexible sensors and underwater signal detection.</p>
        </div>

        </div>
    design:
      columns: '1'
---
