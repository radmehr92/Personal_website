<template>
  <div class="ar-site" :class="{ 'ar-fa': isFa }" :lang="isFa ? 'fa' : 'en'" :dir="isFa ? 'rtl' : 'ltr'">
    <a class="skip-link" href="#bio">{{ content.skip }}</a>
    <header class="ar-header">
      <div class="shell header-inner">
        <a class="brand" href="#bio" @click="chooseSection('bio')">
          <span class="brand-mark" aria-hidden="true">AR<span>.</span></span>
          <span class="brand-copy"><strong>{{ content.name }}</strong><small>{{ content.profileLabel }}</small></span>
        </a>
        <nav class="desktop-nav" :aria-label="content.menuLabel">
          <a v-for="item in nav" :key="item.id" :href="'#' + item.id" :class="{ active: activeSection === item.id }" :aria-current="activeSection === item.id ? 'location' : undefined" @click="chooseSection(item.id)">{{ item.label }}</a>
        </nav>
        <div class="header-controls">
          <div class="language-switch" :aria-label="content.languageLabel" role="group" dir="ltr">
            <button type="button" lang="en" :class="{ selected: !isFa }" :aria-pressed="!isFa" @click="setLanguage('en')">EN</button>
            <button type="button" lang="fa" :class="{ selected: isFa }" :aria-pressed="isFa" @click="setLanguage('fa')">FA</button>
          </div>
          <button id="ar-menu-button" type="button" class="menu-button" :aria-label="menuOpen ? content.closeLabel : content.menuLabel" :aria-expanded="menuOpen" aria-controls="ar-mobile-nav" @click="menuOpen = !menuOpen"><span></span><span></span><span></span></button>
        </div>
      </div>
      <nav v-show="menuOpen" id="ar-mobile-nav" class="mobile-nav shell" :aria-label="content.menuLabel">
        <a v-for="item in nav" :key="item.id" :href="'#' + item.id" :class="{ active: activeSection === item.id }" @click="chooseSection(item.id)">{{ item.label }}</a>
      </nav>
    </header>

    <main>
      <section id="bio" class="hero section-anchor" aria-labelledby="bio-title">
        <div class="shell hero-grid">
          <div class="hero-copy">
            <p class="eyebrow">{{ content.eyebrow }} <span></span></p>
            <h1 id="bio-title">{{ content.name }}</h1>
            <p class="hero-role">{{ content.role }}</p>
            <p class="hero-specialty">{{ content.specialty }}</p>
            <span class="accent-rule" aria-hidden="true"></span>
            <p class="hero-bio">{{ content.heroBio }}</p>
            <div class="hero-actions">
              <a class="action action-primary" href="https://www.linkedin.com/in/ali-radmehr/" target="_blank" rel="noopener noreferrer"><span class="linkedin-mark" aria-hidden="true">in</span>{{ content.linkedin }}<span aria-hidden="true">↗</span></a>
              <a class="action action-secondary" href="#contact"><span class="mail-icon" aria-hidden="true">✉</span>{{ content.contactCta }}</a>
            </div>
          </div>
          <figure class="hero-figure">
            <div class="portrait-stage">
              <img :src="portrait" class="portrait" :alt="content.name" width="1539" height="1022" fetchpriority="high" decoding="async" />
            </div>
          </figure>
        </div>
        <div class="shell skill-strip" :aria-label="isFa ? 'تخصص‌ها' : 'Expertise'">
          <div v-for="(skill, index) in content.skills" :key="index" class="skill-item">
            <svg v-if="index === 0" class="skill-icon" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="14" cy="18" r="11"/><circle cx="14" cy="18" r="6"/><path d="M14 18 27 5m-6 0h6v6"/></svg>
            <svg v-else-if="index === 1" class="skill-icon" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round" aria-hidden="true"><path d="m13 3 6 0 1 4 3 2 4-1 3 5-3 3v3l3 3-3 5-4-1-3 2-1 4h-6l-1-4-3-2-4 1-3-5 3-3v-3l-3-3 3-5 4 1 3-2z" transform="translate(1 0) scale(.93)"/><circle cx="16" cy="16" r="5"/></svg>
            <svg v-else-if="index === 2" class="skill-icon" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round" aria-hidden="true"><path d="m2 10 14-7 14 7-14 7zm0 7 14 7 14-7M2 24l14 7 14-7"/></svg>
            <svg v-else class="skill-icon" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 29h27M6 29V19h5v10m4 0V14h5v15m4 0V8h5v21M3 12l8-6 6 3L29 1m-6 0h6v6"/></svg>
            <span>{{ skill }}</span>
          </div>
        </div>
        <div class="shell company-row">
          <div class="company-heading">
            <p class="company-label"><span class="company-dash" aria-hidden="true"></span>{{ content.companies }}</p>

          </div>
          <div ref="logoViewport" class="company-logos" :class="{ 'is-paused': logosPaused }" dir="ltr">
            <div ref="logoTrack" class="company-track">
              <div v-for="copy in 2" :key="copy" class="company-group" :aria-hidden="copy === 2 ? 'true' : undefined">
                <div v-for="logo in companyLogos" :key="logo.asset" class="company-logo"><img :src="images[logo.asset]" :alt="copy === 1 ? logo.alt : ''" width="84" height="52" decoding="async" /></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="section-anchor about-section" aria-labelledby="about-title">
        <div class="shell about-grid">
          <div class="section-heading"><p class="eyebrow">{{ content.about }} <span></span></p><h2 id="about-title">{{ content.aboutTitle }}</h2></div>
          <p class="about-copy">{{ content.bio }}</p>
          <img class="section-photo about-photo" :src="images[sectionImages.about]" alt="" width="400" height="220" loading="lazy" decoding="async" />
        </div>
      </section>

      <section id="technology" class="section-anchor technology-section" aria-labelledby="technology-title">
        <div class="shell technology-grid">
          <div class="technology-heading">
            <h2 id="technology-title"><span class="heading-dash" aria-hidden="true"></span>{{ content.technologyTitle }}</h2>
          </div>
          <div class="technology-content">
            <div class="technology-cards">
              <article v-for="item in content.technologyAreas" :key="item.id" class="technology-card">
                <div class="technology-icon" aria-hidden="true">
                  <svg v-if="item.id === 'fullstack'" viewBox="0 0 56 48" fill="none" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="16" y="12" width="32" height="27" rx="4" fill="#e1edfc" stroke="#9bbbe2"/>
                    <rect x="5" y="5" width="36" height="28" rx="4" fill="#fff" stroke="#5279a5"/>
                    <path d="M5 12h36" stroke="#bacce0"/><circle cx="10" cy="8.5" r="1.2" fill="#eab308"/><circle cx="14" cy="8.5" r="1" fill="#90acce"/>
                    <path d="m18 18-5 5 5 5m10-10 5 5-5 5m-3-11-3 12" stroke="#075aaf"/>
                    <path d="M22 39v-3m12 3v-3m-16 7h20" stroke="#9bbbe2"/>
                  </svg>
                  <svg v-else-if="item.id === 'ai'" viewBox="0 0 56 48" fill="none" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M9 10h10l6 10m-16 17h10l6-9m22-18H37l-6 10m16 17H37l-6-9M28 5v10m0 18v10" stroke="#9bbbe2"/>
                    <rect x="17" y="13" width="22" height="22" rx="5" fill="#e1edfc" stroke="#5279a5"/>
                    <path d="m23 24 4 4 7-8" stroke="#075aaf" stroke-width="2"/>
                    <circle cx="8" cy="10" r="3" fill="#fff" stroke="#5279a5"/><circle cx="8" cy="37" r="3" fill="#fff" stroke="#5279a5"/><circle cx="48" cy="10" r="3" fill="#fff" stroke="#5279a5"/><circle cx="48" cy="37" r="3" fill="#fff" stroke="#5279a5"/><circle cx="28" cy="5" r="2" fill="#eab308"/><circle cx="28" cy="43" r="2" fill="#eab308"/>
                  </svg>
                  <svg v-else-if="item.id === 'architecture'" viewBox="0 0 56 48" fill="none" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M28 4 42 11.5 28 19 14 11.5 28 4Z" fill="#fff" stroke="#5279a5"/><path d="M14 11.5v13L28 32l14-7.5v-13M28 19v13" fill="#e1edfc" stroke="#5279a5"/>
                    <path d="m5 28 11-6 12 6-12 6-11-6Zm23 0 12-6 11 6-11 6-12-6Z" fill="#fff" stroke="#5279a5"/>
                    <path d="M5 28v8l11 6 12-6v-8m-12 6v8m12-6 12 6 11-6v-8m-11 6v8" fill="#edf4fc" stroke="#5279a5"/>
                    <path d="m28 7 8 4.5-8 4.5-8-4.5 8-4.5Z" fill="#eab308" stroke="none"/>
                  </svg>
                  <svg v-else viewBox="0 0 56 48" fill="none" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="5" y="7" width="45" height="34" rx="5" fill="#fff" stroke="#9bbbe2"/>
                    <path d="M12 32V16m0 16h31" stroke="#c3d5eb"/>
                    <rect x="15" y="25" width="5" height="7" rx="1" fill="#d2e3f8"/><rect x="24" y="21" width="5" height="11" rx="1" fill="#abc7ed"/><rect x="33" y="15" width="5" height="17" rx="1" fill="#7fa7dc"/>
                    <path d="m16 20 9-5 8 3 12-10" stroke="#075aaf" stroke-width="1.8"/><path d="M40 8h5v5" stroke="#075aaf"/><circle cx="44.5" cy="8" r="2.4" fill="#eab308" stroke="#fff"/>
                  </svg>
                </div>
                <div class="technology-card-copy">
                  <h3>{{ item.title }}</h3>
                  <p>{{ item.description }}</p>
                </div>
              </article>
            </div>
          </div>
        </div>
      </section>

      <section id="experience" class="section-anchor experience-section" aria-labelledby="experience-title">
        <div class="shell experience-grid">
          <aside class="section-heading experience-aside">
            <p class="eyebrow">{{ content.experienceTitle }} <span></span></p>
            <h2 id="experience-title">{{ content.careerTitle }}</h2>
            <img class="section-photo" :src="images[sectionImages.experience]" alt="" width="360" height="240" loading="lazy" decoding="async" />
          </aside>
          <div class="timeline">
            <article v-for="(job, index) in content.experience" :key="index" class="career-entry" :class="{ current: index === 0 }">
              <span class="timeline-dot" aria-hidden="true"></span>
              <div v-if="job.pending" class="career-card career-pending">
                <div class="pending-skeleton" aria-hidden="true">
                  <div class="pending-head">
                    <span class="pending-logo"></span>
                    <span class="pending-lines"><i></i><i></i></span>
                    <span class="pending-lines pending-meta"><i></i><i></i></span>
                  </div>
                  <div class="pending-body"><i></i><i></i><i></i></div>
                </div>
                <div class="pending-overlay">
                  <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>
                  <span>{{ isFa ? 'در حال به‌روزرسانی' : 'Currently being updated' }}</span>
                </div>
              </div>
              <div v-else class="career-card">
                <div class="career-head">
                  <div class="entry-logo">
                    <img v-if="job.logo" :src="images[job.logo]" :alt="job.company" width="52" height="52" loading="lazy" decoding="async" />
                    <span v-else class="company-monogram" aria-hidden="true">RF</span>
                  </div>
                  <div class="career-name"><h3>{{ job.title }}</h3><p>{{ job.company }}</p></div>
                  <div class="career-meta"><p class="date">{{ job.date }}</p><p>{{ job.location }}</p></div>
                </div>
                <p v-if="index === 0" class="current-description">{{ job.achievements[0] }}</p>
                <details v-else class="career-details">
                  <summary>{{ content.more }} <span class="detail-count">{{ job.achievements.length }}</span><span class="chevron" aria-hidden="true"></span></summary>
                  <ul><li v-for="(achievement, ai) in job.achievements" :key="ai">{{ achievement }}</li></ul>
                </details>
              </div>
            </article>
          </div>
        </div>
      </section>

      <div class="credentials-section">
        <div class="shell credentials-grid">
          <section id="education" class="section-anchor credentials-column" aria-labelledby="education-title">
            <div class="credential-heading"><h2 id="education-title"><span class="heading-dash"></span>{{ content.educationTitle }}</h2><img :src="images[sectionImages.education]" class="section-photo thumbnail" alt="" width="120" height="80" loading="lazy" decoding="async" /></div>
            <div class="credential-list">
              <article v-for="(item, index) in content.education" :key="index" class="credential-card">
                <div class="entry-logo"><img :src="images[item.logo]" :alt="item.institution" width="52" height="52" loading="lazy" decoding="async" /></div>
                <div class="credential-copy"><h3>{{ item.title }}</h3><p>{{ item.institution }}</p><p class="credential-meta">{{ item.degree }} · {{ item.location }}</p></div>
                <span class="credential-date">{{ item.date }}</span>
              </article>
            </div>
          </section>
          <section id="certification" class="section-anchor credentials-column" aria-labelledby="certification-title">
            <div class="credential-heading"><h2 id="certification-title"><span class="heading-dash"></span>{{ content.certificationTitle }}</h2><img :src="images[sectionImages.certification]" class="section-photo thumbnail" alt="" width="120" height="80" loading="lazy" decoding="async" /></div>
            <div class="credential-list">
              <article v-for="(item, index) in content.certification" :key="index" class="credential-card">
                <div class="entry-logo"><img :src="images[item.logo]" :alt="item.institution" width="52" height="52" loading="lazy" decoding="async" /></div>
                <div class="credential-copy"><h3>{{ item.title }}</h3><p>{{ item.institution }}</p><p class="credential-meta">{{ item.degree }} · {{ item.location }}</p></div>
                <span class="credential-date">{{ item.date }}</span>
              </article>
            </div>
          </section>
        </div>
      </div>

      <section id="contact" class="section-anchor contact-section" aria-labelledby="contact-title">
        <div class="shell contact-grid">
          <div class="section-heading"><h2 id="contact-title"><span class="heading-dash"></span>{{ content.contactTitle }}</h2><img :src="images[sectionImages.contact]" class="section-photo contact-photo" alt="" width="320" height="150" loading="lazy" decoding="async" /></div>
          <address class="contact-links">
            <a href="tel:+989166427426"><span>{{ content.phoneLabel }}</span><strong dir="ltr">{{ content.phoneDisplay }}</strong><span aria-hidden="true">↗</span></a>
            <a href="mailto:ali.radmeehr@gmail.com"><span>{{ content.emailLabel }}</span><strong dir="ltr">ali.radmeehr@gmail.com</strong><span aria-hidden="true">↗</span></a>
            <a href="https://www.linkedin.com/in/ali-radmehr/" target="_blank" rel="noopener noreferrer"><span>{{ content.linkedinLabel }}</span><strong dir="ltr">linkedin.com/in/ali-radmehr</strong><span aria-hidden="true">↗</span></a>
          </address>
        </div>
      </section>
    </main>
    <footer class="ar-footer"><div class="shell footer-inner"><a class="footer-brand" href="#bio"><span class="brand-mark" aria-hidden="true">AR<span>.</span></span><strong>{{ content.name }}</strong><span>{{ content.role }}</span></a><small>{{ content.footer }}</small><a class="back-top" href="#bio" :aria-label="content.top">↑</a></div></footer>
  </div>
</template>


<script setup>
import { computed, onMounted, onBeforeUnmount, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import portrait from '@/assets/image/A5.jpg'
import asset2 from "@/assets/image/factory/naft.png"
import asset3 from "@/assets/image/factory/bime.png"
import asset4 from "@/assets/image/factory/parsgraphic.ir (1).png"
import asset5 from "@/assets/image/factory/Sugas-Logo_Sugas-En8080.png"
import asset6 from "@/assets/image/factory/tap.png"
import asset7 from "@/assets/image/factory/harrir.png"
import asset8 from "@/assets/image/factory/sanat.png"
import asset9 from "@/assets/image/factory/rata.jpg"
import asset10 from "@/assets/image/edu/azad.png"
import asset11 from "@/assets/image/edu/e2.jpg"
import asset12 from "@/assets/image/edu/teh.png"
import asset13 from "@/assets/image/edu/e4.jpeg"
import asset14 from "@/assets/image/ce/gmp.png"
import asset15 from "@/assets/image/ce/c1.jpg"
import asset16 from "@/assets/image/ce/HACCP.jpg"
import asset17 from "@/assets/image/ce/icdl.png"
import asset18 from "@/assets/image/ce/ic.jpg"
import asset19 from "@/assets/image/ce/re.png"
import asset20 from "@/assets/image/industry/bg2.jpg"
import asset21 from "@/assets/image/ce/as.png"
import asset22 from "@/assets/image/ce/de.jpg"
import asset23 from "@/assets/image/industry/industrial-quality-ai.png"
import asset24 from "@/assets/image/industry/2.jpg"
import asset25 from "@/assets/image/edu/e3.jpg"
import asset26 from "@/assets/image/ce/c2.jpg"
import asset27 from "@/assets/image/call/ca1.jpg"

const images = { asset2, asset3, asset4, asset5, asset6, asset7, asset8, asset9, asset10, asset11, asset12, asset13, asset14, asset15, asset16, asset17, asset18, asset19, asset20, asset21, asset22, asset23, asset24, asset25, asset26, asset27 }
const sectionImages = {"about": "asset23", "experience": "asset24", "education": "asset25", "certification": "asset26", "contact": "asset27"}
const companyLogos = [
  {
    "asset": "asset2",
    "alt": "naft"
  },
  {
    "asset": "asset3",
    "alt": "bime"
  },
  {
    "asset": "asset4",
    "alt": "parsgraphic"
  },
  {
    "asset": "asset5",
    "alt": "sugas"
  },
  {
    "asset": "asset6",
    "alt": "tap"
  },
  {
    "asset": "asset7",
    "alt": "harrir"
  },
  {
    "asset": "asset8",
    "alt": "sanat"
  }
]

// Both translations are extracted from the original desktop source.
const profile = {
  "en": {
    "name": "Ali Radmehr",
    "role": "Business Executive",
    "specialty": "Strategy · Operations · Technology",
    "bio": "Master's degree holder in Industrial Engineering (Quality and Productivity) with an MBA from the University of Tehran and a background in Chemical Engineering, specializing in Quality Management across industrial and manufacturing environments. Experienced in leading Quality Control and Quality Assurance teams, managing quality operations, implementing quality standards and systems, and driving continuous improvement through CAPA, SPC, FMEA, and root cause analysis. Skilled in integrating QC and QA into production processes, while leveraging technical and R&D expertise to enhance process reliability, product quality, and operational performance. I also work as a full-stack developer and develop AI systems for industrial applications, combining software engineering with industrial management and process improvement. I have designed a dedicated Statistical Process Control (SPC) monitoring system and a pilot AI system for industrial quality control.",
    "linkedin": "My LinkedIn",
    "contactCta": "Contact Me",
    "companies": "Companies I've Worked With",
    "experienceTitle": "Experience",
    "educationTitle": "Education",
    "certificationTitle": "Key Certifications & Training",
    "contactTitle": "Contact Me",
    "footer": "Designed & Developed by Ali Radmehr · ©2026",
    "phoneLabel": "Phone number",
    "emailLabel": "Email",
    "linkedinLabel": "LinkedIn",
    "phoneDisplay": "+98 916 642 7426",
    "experience": [
      { "pending": true },
      {
        "title": "Senior Quality Manager | Rata",
        "company": "Rata Company",
        "date": "Oct 2025 – Nov 2026",
        "location": "Isfahan, Iran",
        "label": "Key Achievements",
        "achievements": [
          "Built and led the Quality department by defining roles, forming a professional team, and establishing/updating Quality Control and Quality Assurance systems with an efficient organizational structure.",
          "Aligned quality processes with ISO 9001 standards through SOP redesign, internal audits, and operational improvements.",
          "Designed and implemented digital quality forms for real-time tracking, reporting, and data-driven analysis.",
          "Established advanced CAPA systems using 5Why and Fishbone analysis for root cause elimination.",
          "Trained three-shift QC teams through ISO 9001 and CAPA programs to improve operational independence.",
          "Optimized production quality through modern inspection protocols and continuous improvement initiatives.",
          "Implemented FMEA-based risk management to identify failure modes and preventive actions.",
          "Improved measurement system reliability through MSA implementation and testing accuracy control."
        ],
        "logo": "asset9"
      },
      {
        "title": "Project & Quality Management | Sanat Express",
        "company": "Borna Varna Sanat Technology Development Company",
        "date": "Jul 2024 - Sep 2025 · 1 yr 1 mo",
        "location": "Tehran, Iran",
        "label": "Key Achievements",
        "achievements": [
          "Designed and implemented project quality management processes covering Quality Planning, Quality Assurance, and Quality Control in accordance with PMBOK and industry standards.",
          "Managed quality throughout the project lifecycle to ensure time, cost, and quality objectives were met.",
          "Established inspection, testing, and quality monitoring processes to verify deliverables against customer requirements and technical standards.",
          "Coordinated cross-functional teams to resolve quality-related issues and improve project execution efficiency.",
          "Applied continuous improvement tools including PDCA, inspection checklists, and root cause analysis to enhance project quality performance.",
          "Managed quality risks and implemented corrective and preventive actions (CAPA) to strengthen overall project outcomes."
        ],
        "logo": "asset8"
      },
      {
        "title": "Quality Manager | Sugas",
        "company": "Pars Tabiat Cellulose Company (Subsidiary of Pars Paper Group)",
        "date": "Aug 2020 - Jul 2024 · 4 yrs",
        "location": "Shoush, Khuzestan Province, Iran",
        "label": "Key Achievements",
        "achievements": [
          "Led Quality operations with a team of 45 employees across three shifts, covering both Quality Control and Quality Assurance, while ensuring compliance with ISO 9001 standards throughout production processes.",
          "Designed and implemented Statistical Process Control (SPC) systems, reducing production waste and improving process accuracy through data-driven quality management and CAPA integration.",
          "Built, trained, and managed Quality Control teams while enhancing technical capabilities through structured training programs focused on HACCP principles and risk prevention.",
          "Optimized quality processes by redesigning inspection protocols, reducing inspection time, and improving production line efficiency in alignment with GMP practices.",
          "Developed and implemented new quality standards aligned with industry requirements, ensuring compliance across all production shifts through periodic evaluations.",
          "Implemented FMEA-based risk management systems to identify potential failure modes, prioritize risks, and establish preventive actions for critical production processes.",
          "Presented periodic quality performance reports to senior management and the board of directors, providing improvement strategies based on ISO 9001 and CAPA indicators."
        ],
        "logo": "asset5"
      },
      {
        "title": "Technical Responsible Person | Sugas",
        "company": "Pars Tabiat Cellulose Company (Subsidiary of Pars Paper Group)",
        "date": "Dec 2020 - Jul 2024 · 3 yrs 8 mos",
        "location": "Shoush, Khuzestan Province, Iran",
        "label": "Key Achievements",
        "achievements": [
          "Managed technical operations at Pars Tabiat Cellulose Company (Sugas), supervising engineering, technical, and production support activities in compliance with industrial standards and organizational requirements.",
          "Managed and coordinated the process of obtaining and maintaining official licenses, including operating permits, health certificates, Sib-e Salamat certification, and import approvals for raw materials from relevant authorities.",
          "Established effective communication with governmental and regulatory organizations to accelerate licensing procedures, renew approvals, and ensure continuous production operations.",
          "Reviewed and approved technical requirements for raw materials, product specifications, and manufacturing processes in collaboration with Quality Control and Production departments.",
          "Developed, reviewed, and managed technical documentation, operational procedures, and production-related requirements while contributing to corrective actions and continuous improvement initiatives."
        ],
        "logo": "asset5"
      },
      {
        "title": "Research & Development Project Provider | Harir Khuzestan",
        "company": "Harir Khuzestan Company (Subsidiary of Taseeko - Tapico Holding)",
        "date": "Apr 2023 - Jun 2023 · 3 mos",
        "location": "Shoush, Khuzestan Province, Iran",
        "label": "Key Achievements",
        "achievements": [
          "Conducted research and technical feasibility studies for the implementation of a compact white bagasse pulp production line project at Harir Khuzestan Company, including technology assessment, production process evaluation, and technical requirement analysis.",
          "Established technical communication and negotiations with European and East Asian pulp and paper industry equipment designers and manufacturers to evaluate proposed solutions and identify suitable technologies."
        ],
        "logo": "asset7"
      },
      {
        "title": "Project & Quality Management | Hamyar Naft",
        "company": "Ministry of Petroleum",
        "date": "Aug 2018 - Jul 2020 · 1 yr 11 mos",
        "location": "Tehran, Iran",
        "label": "Key Achievements",
        "achievements": [
          "Planned and implemented project quality management processes (Quality Planning, Quality Assurance & Quality Control) with focus on output quality, process compliance, and meeting technical requirements.",
          "Monitored project execution quality through inspections, performance evaluation, and non-conformity identification to improve overall quality performance.",
          "Optimized project processes using quality tools, root cause analysis, corrective actions, and continuous improvement methods.",
          "Managed quality aspects throughout the project lifecycle from planning to final delivery, including risk management and team coordination.",
          "Prepared technical documentation and management reports while coordinating teams to ensure proper implementation of quality requirements."
        ],
        "logo": "asset2"
      }
    ],
    "education": [
      {
        "title": "Industrial Engineering - Quality and Productivity",
        "date": "2026",
        "institution": "Islamic Azad University",
        "location": "Tehran, Tehran Province, Iran",
        "degree": "Master's degree",
        "logo": "asset10",
        "background": "asset11"
      },
      {
        "title": "MBA",
        "date": "2024 – 2026",
        "institution": "University of Tehran",
        "location": "Tehran, Tehran Province, Iran",
        "degree": "Business Administration and Management – General",
        "logo": "asset12",
        "background": "asset13"
      },
      {
        "title": "Chemical Engineering",
        "date": "2013 – 2017",
        "institution": "Islamic Azad University",
        "location": "Dezful, Khuzestan Province, Iran",
        "degree": "Bachelor's Degree",
        "logo": "asset10",
        "background": "asset11"
      }
    ],
    "certification": [
      {
        "title": "GMP (Good Manufacturing Practice)",
        "date": "2021",
        "institution": "Narin Sanat Dez Co.",
        "location": "Dezful, Khuzestan Province, Iran",
        "degree": "Specialized Training",
        "logo": "asset14",
        "background": "asset15"
      },
      {
        "title": "HACCP (Hazard Analysis Critical Control Point)",
        "date": "2021",
        "institution": "Narin Sanat Dez Co.",
        "location": "Dezful, Khuzestan Province, Iran",
        "degree": "Specialized Training",
        "logo": "asset16",
        "background": "asset11"
      },
      {
        "title": "ICDL Core & Advanced Modules",
        "date": "2018",
        "institution": "Technical and Vocational Course",
        "location": "Shoush, Khuzestan Province, Iran",
        "degree": "Specialized Training",
        "logo": "asset17",
        "background": "asset18"
      },
      {
        "title": "Research & Methodology Workshop",
        "date": "2017",
        "institution": "Nowandish Gostar International Iranian Academy",
        "location": "Dezful, Khuzestan Province, Iran",
        "degree": "Specialized Training",
        "logo": "asset19",
        "background": "asset20"
      },
      {
        "title": "Introductory & Advanced Course in Aspen HYSYS",
        "date": "2016",
        "institution": "Nowandish Gostar International Iranian Academy",
        "location": "Dezful, Khuzestan Province, Iran",
        "degree": "Specialized Training",
        "logo": "asset21",
        "background": "asset22"
      }
    ],
    "eyebrow": "PROFESSIONAL PROFILE",
    "heroBio": "Driving operational excellence and business growth through industrial management, full-stack development, and AI systems for industry.",
    "profileLabel": "My Journey",
    "home": "Home",
    "about": "About",
    "aboutTitle": "A Results-Driven Executive Leader",
    "careerTitle": "Career Journey",
    "skills": [
      "Industrial Strategy & Business Development",
      "Operations & Performance",
      "Quality Management & Systems",
      "Continuous Improvement & Operational Excellence"
    ],
    "technologyNav": "Technology",
    "technologyTitle": "Technology & Software Development",
    "technologyIntro": "Connecting industrial expertise with software engineering and intelligent systems to support operational performance and digital transformation.",
    "technologyAreas": [
      {
        "id": "fullstack",
        "title": "Full-Stack Development",
        "description": "Building end-to-end web applications."
      },
      {
        "id": "ai",
        "title": "Industrial AI",
        "description": "Intelligent systems for industrial processes and decisions."
      },
      {
        "id": "architecture",
        "title": "Software Architecture",
        "description": "Designing modular, scalable software systems."
      },
      {
        "id": "digital",
        "title": "Digital Transformation",
        "description": "Digitizing workflows to improve operational performance."
      }
    ],
    "menuLabel": "Navigation menu",
    "languageLabel": "Site language",
    "closeLabel": "Close menu",
    "skip": "Skip to content",
    "more": "Responsibilities & achievements",
    "top": "Back to top"
  },
  "fa": {
    "name": "علی رادمهر",
    "role": "مدیر ارشد اجرایی",
    "specialty": "استراتژی · عملیات · فناوری",
    "bio": "کارشناسی ارشد مهندسی صنایع گرایش کیفیت و بهره‌وری، فارغ‌التحصیل مهندسی شیمی با مدرک MBA از دانشگاه تهران و تخصص در مدیریت کیفیت در محیط‌های صنعتی و تولیدی. دارای تجربه رهبری تیم‌های کنترل کیفیت و تضمین کیفیت، مدیریت عملیات کیفی، استقرار استانداردها و سیستم‌های کیفیت و پیشبرد بهبود مستمر از طریق ابزارهایی مانند CAPA، SPC، FMEA و تحلیل علت ریشه‌ای. مهارت در یکپارچه‌سازی کنترل کیفیت و تضمین کیفیت در فرآیندهای تولید و بهره‌گیری از دانش فنی و تحقیق و توسعه برای ارتقای قابلیت اطمینان فرآیند، کیفیت محصول و عملکرد عملیاتی. در کنار فعالیت‌های مدیریتی، به‌عنوان توسعه‌دهنده فول‌استک و توسعه‌دهنده سیستم‌های هوش مصنوعی در صنعت فعالیت می‌کنم و مهندسی نرم‌افزار را با مدیریت صنعتی و بهبود فرآیندها پیوند می‌دهم. از جمله دستاوردهای فنی من، طراحی سیستم تخصصی مانیتورینگ کنترل آماری فرآیند (SPC) و طراحی سیستم پایلوت هوش مصنوعی در کنترل کیفیت صنعتی است.",
    "linkedin": "لینکدین من",
    "contactCta": "تماس با من",
    "companies": "شرکت‌هایی که با آن‌ها همکاری داشته‌ام",
    "experienceTitle": "سوابق شغلی",
    "educationTitle": "تحصیلات",
    "certificationTitle": "دوره‌ها و گواهینامه‌های تخصصی",
    "contactTitle": "تماس با من",
    "footer": "طراحی و توسعه توسط علی رادمهر · ۱۴۰۵",
    "phoneLabel": "شماره تماس",
    "emailLabel": "ایمیل",
    "linkedinLabel": "لینکدین",
    "phoneDisplay": "۰۹۱۶۶۴۲۷۴۲۶",
    "experience": [
      { "pending": true },
      {
        "title": "مدیر ارشد کیفیت | راتا",
        "company": "شرکت راتا",
        "date": "مهر ۱۴۰۴ – آبان ۱۴۰۵",
        "location": "اصفهان، ایران",
        "label": "دستاوردهای کلیدی",
        "achievements": [
          "ساختارسازی و رهبری واحد کیفیت با تعریف نقش‌ها، تشکیل تیم تخصصی و استقرار و به‌روزرسانی سیستم‌های کنترل کیفیت و تضمین کیفیت در قالب ساختار سازمانی کارآمد.",
          "هم‌راستاسازی فرآیندهای کیفی با استاندارد ISO 9001 از طریق بازطراحی دستورالعمل‌ها و اجرای ممیزی داخلی.",
          "طراحی و استقرار فرم‌های دیجیتال کنترل کیفیت جهت ردیابی لحظه‌ای، گزارش‌دهی و تحلیل داده‌ها.",
          "پیاده‌سازی سیستم CAPA با استفاده از ابزارهای 5Why و Fishbone برای حذف ریشه‌ای مشکلات.",
          "آموزش و توانمندسازی تیم سه شیفت کنترل کیفیت با تمرکز بر ISO 9001 و استقلال عملیاتی.",
          "بهینه‌سازی مستمر خطوط تولید با اجرای پروتکل‌های نوین کنترل کیفیت و افزایش کیفیت محصول.",
          "استقرار مدیریت ریسک مبتنی بر FMEA برای شناسایی خرابی‌ها و اقدامات پیشگیرانه.",
          "پیاده‌سازی سیستم تحلیل اندازه‌گیری (MSA) جهت افزایش دقت ابزارها و کاهش خطاهای آزمون."
        ],
        "logo": "asset9"
      },
      {
        "title": "مدیریت پروژه و کیفیت | صنعت اکسپرس",
        "company": "شرکت توسعه صنعت ورنا فناوری برنا",
        "date": "مرداد ۱۴۰۳ - شهریور ۱۴۰۴ · ۱ سال و ۱ ماه",
        "location": "تهران، ایران",
        "label": "دستاوردهای کلیدی",
        "achievements": [
          "طراحی و اجرای فرآیندهای مدیریت کیفیت پروژه شامل برنامه‌ریزی کیفیت، تضمین کیفیت و کنترل کیفیت بر اساس استانداردهای PMBOK و الزامات صنعتی.",
          "مدیریت کیفیت در طول چرخه حیات پروژه با تمرکز بر تحقق اهداف زمانی، هزینه‌ای و کیفی.",
          "ایجاد فرآیندهای بازرسی، تست و پایش کیفیت جهت اطمینان از انطباق خروجی‌های پروژه با الزامات مشتری و استانداردهای فنی.",
          "هماهنگی تیم ‌های چند رشته‌ ای برای حل مسائل کیفی و افزایش بهره ‌وری اجرای پروژه.",
          "بهینه ‌سازی عملکرد کیفی پروژه با استفاده از ابزارهای بهبود مستمر شامل PDCA، چک ‌لیست‌ های بازرسی و تحلیل ریشه‌ ای مشکلات.",
          "مدیریت ریسک ‌های کیفی و اجرای اقدامات اصلاحی و پیشگیرانه (CAPA) جهت ارتقای نتایج پروژه."
        ],
        "logo": "asset8"
      },
      {
        "title": "مدیریت کیفیت | سوگاس",
        "company": "شرکت پارس طبیعت سلولز (سوگاس) زیر مجموعه گروه کاغذ پارس",
        "date": "مرداد ۱۳۹۹ – تیر ۱۴۰۳ / ۴ سال",
        "location": "شوش، استان خوزستان، ایران",
        "label": "دستاوردهای کلیدی",
        "achievements": [
          "رهبری و مدیریت عملیات کیفیت با هدایت واحدی شامل ۴۵ نفر پرسنل در سه شیفت کاری، شامل کنترل کیفیت و تضمین کیفیت، و نظارت بر اجرای استاندارد ISO 9001 در تمامی مراحل تولید.",
          "طراحی و استقرار سیستم کنترل کیفیت آماری (SPC) با هدف کاهش ضایعات تولید، افزایش دقت فرآیندها و ادغام سیستم CAPA برای اقدامات اصلاحی و پیشگیرانه مبتنی بر داده.",
          "تشکیل، آموزش و هدایت تیم‌های کنترل کیفیت و ارتقای مهارت‌های فنی کارکنان از طریق برنامه‌های آموزشی منظم با تمرکز بر فرهنگ HACCP و پیشگیری از ریسک‌های بهداشتی.",
          "بازطراحی پروتکل‌های کنترل کیفیت، کاهش زمان بازرسی‌ها و افزایش بهره‌وری خطوط تولید با انطباق فرآیندها با الزامات GMP.",
          "تدوین و اجرای استانداردهای کیفی جدید هماهنگ با الزامات صنعتی و نظارت بر انطباق فرآیندها در تمامی شیفت‌های تولید از طریق ارزیابی‌های دوره‌ای.",
          "پیاده‌سازی سیستم مدیریت ریسک مبتنی بر FMEA جهت شناسایی حالات بالقوه خرابی، اولویت‌بندی ریسک‌ها و طراحی اقدامات پیشگیرانه در فرآیندهای کلیدی تولید.",
          "ارائه گزارش‌های دوره‌ای عملکرد کیفی به مدیریت ارشد و هیئت مدیره و پیشنهاد راهکارهای بهبود مبتنی بر شاخص‌های ISO 9001 و CAPA برای تصمیم‌گیری‌های استراتژیک."
        ],
        "logo": "asset5"
      },
      {
        "title": "مسئول فنی | سوگاس",
        "company": "شرکت پارس طبیعت سلولز (سوگاس) زیرمجموعه گروه کاغذ پارس",
        "date": "آذر ۱۳۹۹ – تیر ۱۴۰۳ / ۳ سال و ۸ ماه",
        "location": "شوش، استان خوزستان، ایران",
        "label": "وظایف و دستاوردها",
        "achievements": [
          "مدیریت امور فنی و تکنیکال شرکت پارس طبیعت سلولز (سوگاس) و نظارت بر انطباق فرآیندهای تولید با الزامات فنی، استانداردهای صنعتی و دستورالعمل‌های سازمانی.",
          "مدیریت و پیگیری دریافت مجوزها و گواهینامه‌های قانونی شامل پروانه بهره‌برداری، پروانه بهداشت، گواهی سیب سلامت و مجوزهای مرتبط با واردات مواد اولیه از مراجع ذی‌صلاح.",
          "برقراری ارتباط و هماهنگی با سازمان‌های نظارتی و اجرایی جهت تسریع فرآیندهای قانونی، تمدید مجوزها و اطمینان از استمرار فعالیت تولیدی مطابق الزامات کشور.",
          "بررسی و تأیید الزامات فنی مواد اولیه، مشخصات محصولات و فرآیندهای تولیدی با همکاری واحدهای کنترل کیفیت و تولید به‌منظور تضمین انطباق و بهبود عملکرد عملیاتی.",
          "تدوین، بازنگری و مدیریت مستندات فنی، دستورالعمل‌های اجرایی و الزامات مرتبط با فرآیندهای تولید، همچنین مشارکت در اقدامات اصلاحی و بهبود مستمر سیستم‌های فنی کارخانه."
        ],
        "logo": "asset5"
      },
      {
        "title": "ارائه دهنده طرح تحقیقاتی و توسعه خط خمیرسازی | حریر خوزستان",
        "company": "شرکت حریر خوزستان (زیر مجموعه هلدینگ تاسیکو - تاپیکو)",
        "date": "فروردین ۱۴۰۲ – خرداد ۱۴۰۲ / ۳ ماه",
        "location": "شوش، استان خوزستان، ایران",
        "label": "وظایف و دستاوردها",
        "achievements": [
          "انجام مطالعات تحقیقاتی و امکان‌ سنجی فنی اجرای طرح خط خمیرسازی باگاس سفید کامپکت شرکت حریر خوزستان، شامل بررسی فناوری‌ های موجود، فرآیند تولید و ارزیابی الزامات فنی پروژه.",
          "مذاکره و برقراری ارتباطات فنی با شرکت‌ های طراح و سازنده تجهیزات و تأسیسات صنایع سلولزی اروپایی و شرق آسیایی، به‌ منظور بررسی راهکار های اجرایی و ارزیابی فناوری‌ های پیشنهادی."
        ],
        "logo": "asset7"
      },
      {
        "title": "مدیریت پروژه و کیفیت | همیار نفت",
        "company": "وزارت نفت - شرکت نفت",
        "date": "مرداد ۱۳۹۷ – تیر ۱۳۹۹ / ۱ سال و ۱۱ ماه",
        "location": "تهران، استان تهران، ایران",
        "label": "وظایف و دستاوردها",
        "achievements": [
          "برنامه‌ریزی و اجرای فرآیندهای مدیریت کیفیت پروژه (برنامه‌ریزی کیفیت، تضمین کیفیت و کنترل کیفیت) با تمرکز بر کیفیت خروجی‌ها، انطباق فرآیندها و دستیابی به الزامات فنی.",
          "نظارت بر کیفیت اجرای پروژه از طریق بازرسی‌ها، ارزیابی عملکرد و شناسایی عدم انطباق‌ها جهت بهبود عملکرد کیفی.",
          "بهینه‌سازی فرآیندهای پروژه با استفاده از ابزارهای کیفیت، تحلیل علت ریشه‌ای، اقدامات اصلاحی و رویکرد بهبود مستمر.",
          "مدیریت جنبه‌های کیفی در طول چرخه حیات پروژه از برنامه‌ریزی تا تحویل نهایی، شامل مدیریت ریسک و هماهنگی تیم‌ها.",
          "تهیه مستندات فنی و گزارش‌های مدیریتی و هماهنگی تیم‌ها برای اطمینان از اجرای صحیح الزامات کیفی پروژه."
        ],
        "logo": "asset2"
      }
    ],
    "education": [
      {
        "title": "مهندسی صنایع - گرایش کیفیت و بهره وری",
        "date": "۱۴۰۵",
        "institution": "دانشگاه آزاد",
        "location": "تهران , استان تهران , ایران",
        "degree": "مقطع کارشناسی ارشد",
        "logo": "asset10",
        "background": "asset11"
      },
      {
        "title": "مدیریت",
        "date": "۱۴۰۳ – ۱۴۰۵",
        "institution": "دانشگاه تهران",
        "location": "تهران , استان تهران , ایران",
        "degree": "مدیریت کسب‌وکار و مدیریت – گرایش عمومی",
        "logo": "asset12",
        "background": "asset13"
      },
      {
        "title": "مهندسی شیمی",
        "date": "۱۳۹۶",
        "institution": "دانشگاه آزاد",
        "location": "دزفول , استان خوزستان , ایران",
        "degree": "مقطع کارشناسی",
        "logo": "asset10",
        "background": "asset11"
      }
    ],
    "certification": [
      {
        "title": "دوره GMP (عملیات تولید خوب)",
        "date": "۱۳۹۹",
        "institution": "نارین صنعت دز",
        "location": "دزفول , استان خوزستان , ایران",
        "degree": "دوره تخصصی",
        "logo": "asset14",
        "background": "asset15"
      },
      {
        "title": "دوره HACCP (تجزیه و تحلیل خطر و نقاط کنترل بحرانی)",
        "date": "۱۳۹۹",
        "institution": "نارین صنعت دز",
        "location": "دزفول , استان خوزستان , ایران",
        "degree": "دوره تخصصی",
        "logo": "asset16",
        "background": "asset11"
      },
      {
        "title": "دوره ICDL مقدماتی و پیشرفته",
        "date": "۱۳۹۷",
        "institution": "سازمان آموزش فنی و حرفه ای کشور",
        "location": "شوش , استان خوزستان , ایران",
        "degree": "دوره تخصصی",
        "logo": "asset17",
        "background": "asset18"
      },
      {
        "title": "کارگاه روش تحقیق و پژوهش",
        "date": "۱۳۹۶",
        "institution": "آکادمی نواندیش گستر بین الملل ایرانیان",
        "location": "دزفول , استان خوزستان , ایران",
        "degree": "دوره تخصصی",
        "logo": "asset19",
        "background": "asset20"
      },
      {
        "title": "دوره مقدماتی و پیشرفته نرم افزار Aspen Hysys",
        "date": "۱۳۹۴",
        "institution": "آکادمی نواندیش گستر بین الملل ایرانیان",
        "location": "دزفول , استان خوزستان , ایران",
        "degree": "دوره تخصصی",
        "logo": "asset21",
        "background": "asset22"
      }
    ],
    "eyebrow": "مسیر من",
    "heroBio": "تمرکز بر تعالی عملیاتی و رشد کسب‌وکار، در کنار توسعه نرم‌افزارهای فول‌استک و سیستم‌های هوش مصنوعی در صنعت.",
    "profileLabel": "مسیر من",
    "home": "خانه",
    "about": "درباره من",
    "aboutTitle": "رهبری اجرایی نتیجه‌محور",
    "careerTitle": "مسیر حرفه‌ای",
    "skills": [
      "استراتژی صنعتی و توسعه کسب‌وکار",
      "عملیات و عملکرد",
      "مدیریت و سیستم‌های کیفیت",
      "بهبود مستمر و تعالی عملیاتی"
    ],
    "technologyNav": "فناوری",
    "technologyTitle": "فناوری و توسعه نرم‌افزار",
    "technologyIntro": "تلفیق دانش صنعتی با مهندسی نرم‌افزار و سیستم‌های هوشمند برای بهبود عملکرد عملیاتی و تحول دیجیتال.",
    "technologyAreas": [
      {
        "id": "fullstack",
        "title": "توسعه نرم‌افزار فول‌استک",
        "description": "توسعه کامل نرم‌افزارهای تحت وب، از رابط کاربری تا بک‌اند."
      },
      {
        "id": "ai",
        "title": "هوش مصنوعی صنعتی",
        "description": "توسعه سیستم‌های هوشمند برای فرآیندها و تصمیم‌گیری صنعتی."
      },
      {
        "id": "architecture",
        "title": "معماری نرم‌افزار",
        "description": "طراحی سیستم‌های نرم‌افزاری ماژولار و مقیاس‌پذیر."
      },
      {
        "id": "digital",
        "title": "تحول دیجیتال",
        "description": "دیجیتالی‌سازی فرآیندها برای بهبود عملکرد عملیاتی."
      }
    ],
    "menuLabel": "منوی پیمایش",
    "languageLabel": "زبان سایت",
    "closeLabel": "بستن منو",
    "skip": "رفتن به محتوای اصلی",
    "more": "جزئیات و دستاوردها",
    "top": "بازگشت به بالا"
  }
}

const { locale } = useI18n({ useScope: 'global' })
const isFa = computed(() => String(locale.value).toLowerCase().startsWith('fa'))
const content = computed(() => profile[isFa.value ? 'fa' : 'en'])
const menuOpen = ref(false)
const logosPaused = ref(false)
const logoViewport = ref(null)
const logoTrack = ref(null)
function stepLogos(direction) {
  const viewport = logoViewport.value
  const track = logoTrack.value
  if (!viewport || !track) return
  const animation = track.getAnimations?.().find(item => item.animationName === 'ar-logo-slide' || item.animationName?.startsWith('ar-logo-slide-')) || track.getAnimations?.()[0]
  if (animation && animation.currentTime != null) {
    const duration = Number(animation.effect.getTiming().duration)
    if (Number.isFinite(duration) && duration > 0) {
      animation.currentTime = ((Number(animation.currentTime) + direction * duration / companyLogos.length) % duration + duration) % duration
      return
    }
  }
  viewport.scrollBy({ left: direction * Math.max(100, viewport.clientWidth / 5), behavior: 'instant' })
}
const activeSection = ref('bio')
const nav = computed(() => [
  { id: 'bio', label: content.value.home },
  { id: 'about', label: content.value.about },
  { id: 'technology', label: content.value.technologyNav },
  { id: 'experience', label: content.value.experienceTitle },
  { id: 'education', label: content.value.educationTitle },
  { id: 'certification', label: isFa.value ? 'دوره‌ها' : 'Certifications' },
  { id: 'contact', label: isFa.value ? 'تماس' : 'Contact' },
])
let observer
function setLanguage(lang) {
  locale.value = lang
  menuOpen.value = false
}
function chooseSection(id) {
  activeSection.value = id
  menuOpen.value = false
}
function closeOnEscape(e) {
  if (e.key === 'Escape' && menuOpen.value) {
    menuOpen.value = false
    document.getElementById('ar-menu-button')?.focus()
  }
}
function updateDocument() {
  document.documentElement.lang = isFa.value ? 'fa' : 'en'
  document.title = isFa.value ? 'علی رادمهر | مدیر ارشد اجرایی' : 'Ali Radmehr | Business Executive'
}
// Preserve analytics integrations present in the supplied project.
function initializeAnalytics() {
  const w = window
  const src = 'https://mc.yandex.ru/metrika/tag.js?id=105841822'
  if (!w.__radmehrMetrikaInitialized) {
    w.ym = w.ym || function () { (w.ym.a = w.ym.a || []).push(arguments) }
    w.ym.l = Date.now()
    if (!Array.from(document.scripts).some(script => script.src === src)) {
      const script = document.createElement('script')
      script.async = true
      script.src = src
      document.head.appendChild(script)
    }
    w.ym(105841822, 'init', { ssr: true, webvisor: true, clickmap: true, ecommerce: 'dataLayer', accurateTrackBounce: true, trackLinks: true })
    w.__radmehrMetrikaInitialized = true
  }
  if (w._paq) {
    w._paq.push(['setCustomUrl', w.location.pathname])
    w._paq.push(['setDocumentTitle', 'Ali Radmehr | علی رادمهر'])
    w._paq.push(['trackPageView'])
  }
}
onMounted(() => {
  updateDocument()
  initializeAnalytics()
  document.addEventListener('keydown', closeOnEscape)
  if ('IntersectionObserver' in window) {
    observer = new IntersectionObserver(entries => {
      const visible = entries.filter(entry => entry.isIntersecting).sort((a, b) => a.boundingClientRect.top - b.boundingClientRect.top)
      if (visible.length) activeSection.value = visible[0].target.id
    }, { rootMargin: '-88px 0px -65% 0px', threshold: 0 })
    nav.value.forEach(item => { const el = document.getElementById(item.id); if (el) observer.observe(el) })
  }
})
onBeforeUnmount(() => {
  observer?.disconnect()
  document.removeEventListener('keydown', closeOnEscape)
})
watch(locale, () => { if (typeof document !== 'undefined') updateDocument() })
</script>

<style scoped>
/* One light visual system, logical CSS for both writing directions. */
.ar-site { --ink:#101d39; --blue:#0667bd; --blue-deep:#075aaf; --muted:#4b5c73; --line:#dce5ef; --paper:#f5f8fc; --white:#fff; --radius:16px; --shadow:0 3px 12px rgb(23 53 89 / 5%); color:var(--ink); background:var(--white); font-family:Arial, Helvetica, sans-serif; font-size:15px; line-height:1.55; min-width:0; -webkit-font-smoothing:antialiased; isolation:isolate; }
.ar-site.ar-fa { font-family:IRANSans, 'IrRegular', Tahoma, Arial, sans-serif; }
.ar-site.ar-fa :is(h1,h2,h3,strong,.hero-role,.eyebrow,.skill-item) { font-family:IRANSans, 'IrBold', Tahoma, Arial, sans-serif; }
.ar-site *, .ar-site *::before, .ar-site *::after { box-sizing:border-box; }
.ar-site :is(h1,h2,h3,p,figure) { margin:0; }
.ar-site a { color:inherit; text-decoration:none; }
.ar-site button { font:inherit; cursor:pointer; }
.ar-site img { display:block; max-width:100%; }
.ar-site :is(a,button,summary):focus-visible { outline:3px solid #176dc0; outline-offset:4px; }
.ar-site :global(html) { scroll-behavior:smooth; }
.shell { width:min(100% - 96px, 1320px); margin-inline:auto; min-width:0; }
.section-anchor { scroll-margin-top:94px; }
.skip-link { position:absolute; inset-inline-start:20px; top:-100px; z-index:100; padding:10px 15px; background:white; border:2px solid var(--blue); }
.skip-link:focus { top:8px; }
.ar-header { position:sticky; top:0; z-index:50; background:rgb(250 252 255 / 96%); border-bottom:1px solid #e6edf5; backdrop-filter:blur(16px); }
.header-inner { min-height:78px; display:flex; align-items:center; justify-content:space-between; gap:28px; }
.brand { display:flex; align-items:center; gap:18px; flex:none; }
.brand-mark { display:inline-block; color:#132a51; font-family:Arial, sans-serif; font-size:40px; font-weight:800; line-height:1; letter-spacing:-.12em; direction:ltr; padding-inline-end:4px; }
.brand-mark span { color:var(--blue); font-size:.65em; }
.brand-copy { display:grid; border-inline-start:1px solid #d5deeb; padding-inline-start:18px; line-height:1.35; }
.brand-copy strong { font-size:18px; letter-spacing:-.03em; }
.brand-copy small { color:var(--muted); font-size:13px; }
.desktop-nav { display:flex; align-items:center; gap:clamp(16px,2.1vw,34px); }
.desktop-nav a { position:relative; font-size:13px; font-weight:600; padding-block:25px; white-space:nowrap; }
.desktop-nav a.active { color:var(--blue); }
.desktop-nav a.active::after { content:''; position:absolute; inset-inline:0; bottom:14px; height:2px; background:var(--blue); }
.header-controls { display:flex; align-items:center; gap:10px; flex:none; }
.language-switch { display:flex; border:1px solid #e2e9f2; border-radius:999px; background:#edf3fa; padding:3px; box-shadow:var(--shadow); }
.language-switch button { border:0; border-radius:999px; background:transparent; color:var(--ink); min-width:46px; min-height:34px; font-size:12px; font-weight:700; }
.language-switch .selected { color:white; background:linear-gradient(135deg,#087dce,#0758a8); }
.menu-button { display:none; background:white; border:1px solid var(--line); border-radius:9px; width:42px; height:42px; padding:10px; }
.menu-button span { display:block; height:2px; background:var(--ink); margin:4px 0; border-radius:1px; }
.mobile-nav { display:none; }
.hero { background:linear-gradient(115deg,#fbfcfe 0%,#f2f7fc 47%,#e8f1fc 100%); overflow:hidden; }
.hero-grid { display:grid; grid-template-columns:minmax(0,1.08fr) minmax(0,1fr); align-items:center; gap:22px; min-height:clamp(470px,43vw,645px); padding-top:25px; }
.hero-copy { padding-block:clamp(35px,5vw,80px); position:relative; z-index:2; min-width:0; }
.eyebrow { color:#43536c; font-size:12px; font-weight:700; text-transform:uppercase; letter-spacing:.25em; display:flex; align-items:center; gap:15px; }
.eyebrow span { width:32px; height:2px; background:var(--blue); flex:none; }
.hero h1 { font-size:clamp(46px,5.4vw,85px); font-weight:750; letter-spacing:-.055em; line-height:1.12; margin-block:27px 8px; overflow-wrap:anywhere; }
.hero-role { color:var(--blue-deep); font-weight:750; font-size:clamp(30px,3.55vw,55px); letter-spacing:-.035em; line-height:1.16; }
.hero-specialty { font-size:clamp(16px,1.55vw,23px); color:#243653; line-height:1.4; margin-top:5px!important; }
.accent-rule { display:block; width:48px; height:2px; background:var(--blue); margin-block:24px 19px; }
.hero-bio { max-width:57ch; font-size:clamp(16px,1.45vw,20px); line-height:1.6; color:#293a53; }
.hero-actions { display:flex; flex-wrap:wrap; gap:15px; margin-top:31px; }
.action { display:inline-flex; justify-content:center; align-items:center; gap:10px; min-height:50px; border-radius:12px; padding:10px 22px; font-size:14px; font-weight:700; white-space:nowrap; transition:transform .18s ease, box-shadow .18s ease,background .18s ease; }
.action:hover { transform:translateY(-2px); }
.action-primary { background:linear-gradient(135deg,#0787db,#0057af); color:white!important; box-shadow:0 5px 14px rgb(0 80 165 / 12%); }
.action-secondary { border:1px solid #bbcce0; background:rgb(255 255 255 / 60%); }
.linkedin-mark { font-weight:800; font-family:Arial,sans-serif; font-size:22px; line-height:1; }
.mail-icon { font-size:22px; line-height:1; }
.ar-fa .hero h1,.ar-fa .hero-role,.ar-fa .brand-copy strong { letter-spacing:0; }
.ar-fa .hero-role { font-size:clamp(25px,2.7vw,41px); line-height:1.6; }
.ar-fa .eyebrow { letter-spacing:0; font-size:14px; }
.ar-fa .hero-specialty { text-align:right; }
.skill-strip { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); padding-block:24px; }
.skill-item { display:flex; align-items:center; gap:19px; padding:10px clamp(14px,2vw,30px); border-inline-end:1px solid #d7e3f0; line-height:1.45; font-weight:700; font-size:14px; min-width:0; }
.skill-item:first-child { padding-inline-start:0; }.skill-item:last-child { border:0; padding-inline-end:0; }
.skill-icon { flex:none; width:39px; height:39px; color:var(--blue); }
.about-section { padding-block:clamp(38px,4.2vw,64px) 25px; background:#f9fbfe; border-bottom:1px solid #e6edf5; }
.about-grid { display:grid; grid-template-columns:minmax(0,.82fr) minmax(0,1.55fr) minmax(0,1fr); align-items:center; gap:30px; }
.section-heading { min-width:0; }
.section-heading h2,.credential-heading h2 { font-size:clamp(23px,2.25vw,33px); line-height:1.23; letter-spacing:-.035em; font-weight:750; }
.section-heading .eyebrow { margin-bottom:13px; }
.ar-fa :is(.section-heading h2,.credential-heading h2) { letter-spacing:0; line-height:1.55; }
.about-copy { font-size:14px; color:#384961; border-inline-start:1px solid #c9d8e9; padding-inline-start:24px; line-height:1.8; }
.section-photo { width:100%; height:auto; aspect-ratio:3/2; object-fit:cover; border-radius:var(--radius); background:#e8eff7; }
.about-photo { aspect-ratio:2.1/1; }
.experience-section { padding-block:clamp(44px,5vw,78px); background:linear-gradient(120deg,#fff,#f8fbfe); }
.experience-grid { display:grid; grid-template-columns:minmax(0,.36fr) minmax(0,1fr); gap:34px; align-items:start; }
.experience-aside .section-photo { margin-top:24px; }
.timeline { position:relative; padding-inline-start:24px; display:grid; gap:12px; min-width:0; }
.timeline::before { content:''; position:absolute; inset-inline-start:5px; top:34px; bottom:40px; width:2px; background:#a7c7e9; }
.career-entry { position:relative; min-width:0; }
.timeline-dot { position:absolute; inset-inline-start:-25px; top:33px; width:14px; height:14px; border-radius:50%; border:2px solid var(--blue); background:white; z-index:1; }
.current .timeline-dot { background:var(--blue); box-shadow:0 0 0 4px #dceaf8; }
.career-card { background:#fff; border:1px solid #dfe7f0; box-shadow:var(--shadow); border-radius:var(--radius); padding:15px 18px; min-width:0; }
.current .career-card { background:linear-gradient(120deg,#edf5ff,#f9fbfe); border-color:#c5daef; }
.career-head { display:grid; grid-template-columns:52px minmax(0,1fr) minmax(0,.55fr); gap:13px; align-items:center; min-width:0; }
.entry-logo { width:52px; height:52px; display:grid; place-items:center; background:#fff; border:1px solid #e4ebf3; border-radius:10px; flex:none; }
.entry-logo img { width:43px; height:43px; object-fit:contain; }
.company-monogram { font-weight:800; color:var(--blue-deep); font-size:20px; direction:ltr; }
.career-name h3,.credential-copy h3 { font-size:15px; line-height:1.45; font-weight:700; overflow-wrap:anywhere; }
.career-name p,.career-meta p,.credential-copy p { color:var(--muted); font-size:13px; overflow-wrap:anywhere; line-height:1.55; }
.career-meta { border-inline-start:1px solid #dce5ef; padding-inline-start:14px; }
.career-meta .date { color:#263e5c; font-weight:600; }
.current-description { margin-top:12px!important; padding-inline-start:65px; color:#344963; font-size:13px; line-height:1.65; }
.career-details { margin-top:10px; padding-inline-start:65px; }
.career-details summary { display:flex; list-style:none; align-items:center; gap:9px; color:var(--blue-deep); font-size:12px; font-weight:600; cursor:pointer; min-height:30px; }
.career-details summary::-webkit-details-marker { display:none; }
.detail-count { color:var(--muted); font-size:11px; }
.chevron { border:solid currentColor; border-width:0 1.5px 1.5px 0; width:7px; height:7px; transform:rotate(45deg); margin-inline-start:auto; margin-inline-end:4px; }
.career-details[open] .chevron { transform:rotate(225deg); }
.career-details ul { color:#344963; margin:9px 0 4px; padding-inline-start:18px; font-size:13px; line-height:1.75; }
.career-details li+li { margin-top:6px; }
.credentials-section { padding-block:clamp(40px,4.5vw,68px); background:linear-gradient(130deg,#f7faff,#edf4fc); border-block:1px solid #e4ecf5; }
.credentials-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:40px; }
.credentials-column+ .credentials-column { border-inline-start:1px solid #d1dfed; padding-inline-start:40px; }
.credential-heading { display:flex; align-items:center; justify-content:space-between; gap:12px; margin-bottom:18px; }
.credential-heading h2 { display:flex; align-items:center; gap:10px; font-size:clamp(19px,1.9vw,28px); }
.heading-dash { width:19px; height:2px; background:var(--blue); display:inline-block; flex:none; vertical-align:middle; margin-inline-end:8px; }
.thumbnail { width:96px; height:62px; flex:none; border-radius:10px; }
.credential-list { display:grid; gap:10px; }
.credential-card { display:grid; grid-template-columns:44px minmax(0,1fr) auto; gap:12px; align-items:center; border-radius:14px; padding:13px; background:#fff; border:1px solid #dfe7f1; box-shadow:var(--shadow); min-width:0; }
.credential-card .entry-logo { width:44px; height:44px; border-radius:50%; }
.credential-card .entry-logo img { width:36px; height:36px; }
.credential-copy h3 { font-size:14px; }
.credential-copy .credential-meta { font-size:11px; margin-top:3px; }
.credential-date { font-size:11px; color:var(--muted); max-width:100px; text-align:end; overflow-wrap:anywhere; }
.contact-section { padding-block:clamp(36px,4vw,58px); background:#fafcfe; }
.contact-grid { display:grid; grid-template-columns:minmax(0,.36fr) minmax(0,1fr); gap:34px; align-items:center; }
.contact-photo { margin-top:16px; aspect-ratio:2.3/1; }
.contact-links { display:grid; gap:8px; font-style:normal; min-width:0; }
.contact-links a { display:grid; grid-template-columns:minmax(80px,.5fr) minmax(0,1fr) auto; gap:13px; align-items:center; border-bottom:1px solid var(--line); padding:14px 0; min-width:0; font-size:14px; }
.contact-links a span:first-child { color:var(--muted); }.contact-links a strong { font-weight:600; overflow-wrap:anywhere; text-align:start; }.contact-links a span:last-child { color:var(--blue); }
.contact-links a:hover strong { color:var(--blue); }
.ar-footer { border-top:1px solid #dce6f1; background:#f1f6fc; }
.footer-inner { display:flex; align-items:center; gap:20px; justify-content:space-between; padding-block:20px; min-width:0; }
.footer-brand { display:flex; align-items:center; flex-wrap:wrap; gap:14px; font-size:13px; }.footer-brand .brand-mark { font-size:29px; }.footer-brand>span:last-child { border-inline-start:1px solid #c7d7e8; padding-inline-start:14px; color:var(--muted); }
.footer-inner small { color:var(--muted); font-size:11px; }
.back-top { display:grid; place-items:center; width:38px; height:38px; border:1px solid #c9d9eb; background:white; color:var(--blue)!important; border-radius:50%; flex:none; font-size:20px; }
@media (max-width:1150px) { .shell { width:calc(100% - 64px); }.header-inner { gap:16px; }.desktop-nav { gap:14px; }.brand-copy { padding-inline-start:12px; }.brand { gap:12px; }.brand-copy strong { font-size:16px; }.brand-mark { font-size:35px; }.hero-grid { min-height:440px; }.skill-item { gap:12px; font-size:13px; }.skill-icon { width:33px;height:33px; }.credentials-grid { gap:24px; }.credentials-column+ .credentials-column { padding-inline-start:24px; } }
@media (max-width:950px) { .desktop-nav { display:none; }.menu-button { display:block; }.mobile-nav { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:6px; padding-block:10px 18px; }.mobile-nav a { border-radius:8px; padding:10px 12px; font-size:13px; font-weight:600; }.mobile-nav a.active { color:var(--blue); background:#e8f1fb; }.hero-grid { grid-template-columns:minmax(0,1.05fr) minmax(0,1fr); gap:14px; min-height:420px; }.hero h1 { font-size:clamp(38px,6vw,57px); }.hero-role { font-size:clamp(28px,4vw,40px); }.hero-actions { gap:10px; }.action { padding-inline:15px; font-size:13px; }.about-grid { grid-template-columns:minmax(0,1fr) minmax(0,1fr); gap:20px; }.about-copy { grid-column:1/-1; grid-row:2; }.about-photo { grid-column:2; grid-row:1; max-width:310px; justify-self:end; }.experience-grid { grid-template-columns:minmax(0,.4fr) minmax(0,1fr); gap:24px; }.career-head { grid-template-columns:46px minmax(0,1fr); }.career-meta { grid-column:2; border:0; padding:0; }.current-description,.career-details { padding-inline-start:0; }.credentials-grid { grid-template-columns:1fr; }.credentials-column+ .credentials-column { border-inline-start:0; border-top:1px solid #d1dfed; padding-inline-start:0; padding-top:28px; }.credential-heading h2 { font-size:24px; }.credential-card { grid-template-columns:44px minmax(0,1fr) auto; } }
@media (max-width:650px) { .shell { width:calc(100% - 36px); }.header-inner { min-height:66px; }.brand-mark { font-size:30px; }.brand-copy { padding-inline-start:9px; }.brand-copy strong { font-size:14px; }.brand-copy small { font-size:10px; }.brand { gap:8px; }.language-switch button { min-width:34px; min-height:32px; font-size:11px; }.header-controls { gap:6px; }.menu-button { width:38px; height:38px; padding:8px; }.section-anchor { scroll-margin-top:79px; }.hero-grid { grid-template-columns:1fr; gap:0; padding-top:0; }.hero-copy { padding-block:35px 24px; }.hero h1 { margin-top:17px; font-size:clamp(39px,10vw,59px); }.hero-role { font-size:clamp(30px,7vw,42px); }.hero-specialty { font-size:15px; }.hero-bio { font-size:15px; }.eyebrow { font-size:10px; letter-spacing:.2em; gap:10px; }.accent-rule { margin-block:17px 15px; }.hero-actions { margin-top:22px; }.action { min-height:46px; padding-inline:14px; }.skill-strip { grid-template-columns:repeat(2,minmax(0,1fr)); padding-block:18px; gap:0; }.skill-item { font-size:12px; padding:13px 10px; gap:10px; }.skill-item:nth-child(odd) { padding-inline-start:0; }.skill-item:nth-child(even) { border-inline-end:0; }.skill-item:nth-child(-n+2) { border-bottom:1px solid #d7e3f0; }.skill-icon { width:29px;height:29px; }.about-grid { gap:14px; align-items:start; }.section-heading h2 { font-size:24px; }.about-photo { aspect-ratio:1.25; align-self:center; }.about-copy { padding-inline-start:13px; font-size:13px; }.experience-grid,.contact-grid { grid-template-columns:1fr; gap:20px; }.experience-aside { display:grid; grid-template-columns:minmax(0,1fr) minmax(0,.65fr); align-items:center; gap:8px 14px; }.experience-aside .eyebrow { grid-column:1; margin:0; }.experience-aside h2 { grid-column:1; }.experience-aside .section-photo { grid-column:2;grid-row:1/3; margin:0; aspect-ratio:1.6; }.timeline { padding-inline-start:17px; gap:10px; }.timeline::before { inset-inline-start:3px; }.timeline-dot { inset-inline-start:-20px; width:12px;height:12px; }.career-card { padding:13px; border-radius:13px; }.career-head { gap:9px; grid-template-columns:42px minmax(0,1fr); }.entry-logo { width:42px;height:42px; }.entry-logo img { width:34px;height:34px; }.career-name h3 { font-size:14px; }.career-name p,.career-meta p { font-size:12px; }.current-description,.career-details ul { font-size:12px; }.credential-heading h2 { font-size:21px; }.thumbnail { width:80px;height:52px; }.credential-card { padding:10px; gap:9px; grid-template-columns:40px minmax(0,1fr); }.credential-card .entry-logo { width:40px;height:40px; }.credential-date { grid-column:2; max-width:none; text-align:start; }.contact-grid .section-heading { display:flex; align-items:center; justify-content:space-between; gap:16px; }.contact-photo { margin:0; width:38%; }.contact-links a { grid-template-columns:minmax(0,1fr) auto; font-size:13px; gap:5px 10px; }.contact-links a span:first-child { grid-column:1; }.contact-links a strong { grid-column:1; grid-row:2; }.contact-links a span:last-child { grid-column:2; grid-row:1/3; }.footer-inner { flex-wrap:wrap; gap:13px; }.footer-inner small { order:3; width:100%; }.footer-brand { gap:8px; }.footer-brand>span:last-child { padding-inline-start:8px; } }
@media (max-width:370px) { .shell { width:calc(100% - 28px); }.brand-copy small { display:none; }.brand-mark { font-size:27px; }.header-inner { gap:8px; }.action { padding-inline:11px; gap:7px; }.skill-item { gap:7px; }.skill-icon { width:25px;height:25px; }.credential-heading h2 { font-size:19px; }.thumbnail { width:65px; }.about-grid { grid-template-columns:1fr; }.about-photo { grid-column:1; grid-row:3; max-width:none; aspect-ratio:2.1; }.about-copy { grid-row:2; }.mobile-nav { grid-template-columns:repeat(2,minmax(0,1fr)); } }
@media (prefers-reduced-motion:reduce) { .ar-site :is(a,button) { transition:none; }.ar-site :global(html) { scroll-behavior:auto; } }


@font-face {
  font-family: 'IRANSansX';
  src: url('@/assets/fonts/IRANSansX-Regular.woff2') format('woff2');
  font-style: normal; font-weight: 400; font-display: swap;
}
@font-face {
  font-family: 'IRANSansX';
  src: url('@/assets/fonts/IRANSansX-Bold.woff2') format('woff2');
  font-style: normal; font-weight: 700; font-display: swap;
}
.ar-site, .ar-site.ar-fa,
.ar-site.ar-fa :is(h1,h2,h3,strong,.hero-role,.eyebrow,.skill-item) {
  font-family: 'IRANSansX', Tahoma, Arial, sans-serif;
}
.ar-site :is(button,input,textarea,select) { font-family: inherit; }

/* Approved light hero: original photo, borderless, with a transparent lower edge. */
.hero {
  position: relative; isolation: isolate;
  background: linear-gradient(118deg,#fafbfe 0%,#f2f6fd 48%,#e0ebfb 100%);
  padding-bottom: 32px;
}
.hero::before {
  content: ''; position: absolute; z-index: -1; pointer-events: none; inset: 0 0 28% 42%;
  background: linear-gradient(133deg,transparent 30%,rgb(255 255 255 / 62%) 30.15%,transparent 30.5%,rgb(192 214 245 / 38%) 31%,rgb(214 229 250 / 28%) 53%,transparent 53.2%,transparent 72%,rgb(255 255 255 / 60%) 72.2%,transparent 72.5%);
}
.hero-grid { grid-template-columns: minmax(0,1.3fr) minmax(0,1fr); min-height: 390px; gap: 20px; padding-top: 12px; }
.hero-copy { padding-block: 34px 32px; }
.hero h1 { font-size: clamp(38px,4.2vw,64px); font-weight: 700; margin-block: 18px 5px; letter-spacing: -.045em; }
.hero-role { font-size: clamp(26px,2.85vw,43px); font-weight: 700; letter-spacing: -.025em; line-height: 1.4; }
.hero-specialty { font-size: clamp(13px,1.25vw,18px); letter-spacing: .12em; color: #43536c; }
.hero .eyebrow span { background: #eab308; }
.hero .accent-rule { display: none; }
.hero-bio { margin-top: 20px!important; font-size: clamp(14px,1.25vw,17px); max-width: 62ch; line-height: 1.8; }
.hero-actions { margin-top: 24px; }
.hero .action { min-height: 44px; border-radius: 10px; padding: 9px 18px; font-size: 13px; }
.hero-figure { min-width: 0; align-self: stretch; display: grid; place-items: center; padding: 0; }
.portrait-stage, .ar-fa .portrait-stage {
  width: min(100%,390px); aspect-ratio: 1539 / 1022; position: relative; isolation: isolate;
  overflow: visible; border: 0; border-radius: 0; background: none; box-shadow: none;
}
.portrait {
  display: block; width: 100%; height: 100%; object-fit: contain; border: 0; border-radius: 0; box-shadow: none;
  mask-image: url("data:image/webp;base64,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"), linear-gradient(to bottom,#000 0%,#000 73%,transparent 100%);
  mask-size: 100% 100%,100% 100%; mask-repeat: no-repeat; mask-position: center;
  mask-mode: alpha,alpha; mask-composite: intersect;
  -webkit-mask-composite: source-in;
}
.ar-fa .hero h1,.ar-fa .hero-role,.ar-fa .hero-specialty { letter-spacing: 0; }
.ar-fa .hero-specialty { text-align: start; }
.hero .skill-strip { background: rgb(255 255 255 / 56%); border: 1px solid rgb(255 255 255 / 92%); border-radius: 18px; padding: 16px 22px; box-shadow: 0 3px 14px rgb(34 66 110 / 3%); }
.company-row { margin-top: 24px; min-width: 0; }
.company-heading { display: flex; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 12px; }
.company-label { display: flex; align-items: center; gap: 12px; font-size: clamp(14px,1.5vw,20px); font-weight: 700; line-height: 1.65; }
.company-dash { width: 30px; height: 2px; background: #eab308; flex: none; }
.company-controls { display: flex; align-items: center; gap: 7px; flex: none; }
.company-control { display: grid; place-items: center; width: 34px; height: 34px; padding: 0; border: 1px solid #d5e0ef; border-radius: 50%; background: rgb(255 255 255 / 52%); color: var(--ink); font-size: 23px!important; line-height: 1; }
.company-control:hover { background: #fff; border-color: #9eb9d9; }
.company-control.pause-control { font-size: 12px!important; }
.company-logos { overflow: hidden; min-width: 0; width: 100%; background: rgb(255 255 255 / 49%); border: 1px solid rgb(255 255 255 / 96%); border-radius: 18px; padding-block: 13px; box-shadow: 0 3px 14px rgb(34 66 110 / 3%); mask-image: linear-gradient(90deg,transparent,#000 5%,#000 95%,transparent); }
.company-track { display: flex; width: max(200%,1960px); animation: ar-logo-slide 40s linear infinite; will-change: transform; }
.company-group { flex: 0 0 50%; min-width: 0; display: grid; grid-template-columns: repeat(7,minmax(0,1fr)); }
.company-logo { min-width: 0; display: grid; place-items: center; height: 55px; border-right: 1px solid #dce5f0; }
.company-logo img { width: 84px; height: 48px; object-fit: contain; }
.company-logos:hover .company-track, .company-logos.is-paused .company-track { animation-play-state: paused; }
@keyframes ar-logo-slide { from { transform: translateX(0); } to { transform: translateX(-50%); } }
@media (max-width: 950px) {
  .hero-grid { min-height: 350px; grid-template-columns: minmax(0,1.15fr) minmax(0,.85fr); }
  .portrait-stage, .ar-fa .portrait-stage { width: min(100%,340px); }
  .hero .skill-strip { padding-inline: 12px; }
}
@media (max-width: 650px) {
  .hero { padding-bottom: 24px; }
  .hero::before { inset: 28% 0 25% 0; opacity: .6; }
  .hero-grid { grid-template-columns: 1fr; gap: 0; padding-top: 0; min-height: 0; }
  .hero-copy { padding-block: 28px 8px; }
  .hero h1 { font-size: clamp(34px,8.5vw,48px); }
  .hero-role { font-size: clamp(24px,6.3vw,34px); }
  .hero-specialty { font-size: 13px; }
  .hero-bio { font-size: 14px; }
  .hero-figure { padding-block: 8px 18px; }
  .portrait-stage, .ar-fa .portrait-stage { width: min(100%,265px); }
  .hero .skill-strip { padding: 8px 12px; }
  .company-label { gap: 7px; font-size: 13px; }
  .company-dash { width: 15px; }
  .company-control { width: 30px; height: 30px; }
  .company-controls { gap: 4px; }
  .company-row { margin-top: 18px; }
  .company-track { width: max(200%,1400px); }
  .company-logo { height: 44px; }
  .company-logo img { width: 62px; height: 39px; }
}
@media (prefers-reduced-motion: reduce) {
  .company-logos { overflow-x: auto; mask-image: none; }
  .company-track { animation: none; will-change: auto; width: max(100%,980px); }
  .company-group { flex-basis: 100%; }
  .company-group + .company-group { display: none; }
}


/* Unreleased position: decorative placeholders only; no private data. */
.career-pending { position:relative; overflow:hidden; min-height:156px; display:grid; align-items:center; }
.pending-skeleton { filter:blur(5px); opacity:.48; pointer-events:none; user-select:none; }
.pending-head { display:grid; grid-template-columns:52px minmax(0,1fr) minmax(0,.55fr); gap:13px; align-items:center; }
.pending-logo { width:52px; height:52px; border-radius:10px; background:#bdcfe1; }
.pending-lines { display:grid; gap:9px; }
.pending-lines i,.pending-body i { display:block; height:9px; border-radius:4px; background:#9db2cb; width:78%; }
.pending-lines i:last-child { width:54%; background:#becddd; }
.pending-body { display:grid; gap:8px; margin-block-start:18px; padding-inline-start:65px; }
.pending-body i { width:95%; background:#b8c9dc; height:7px; }
.pending-body i:nth-child(2) { width:86%; }
.pending-body i:last-child { width:60%; }
.pending-overlay { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; gap:8px; background:rgb(248 251 255 / 55%); color:var(--blue-deep); font-size:14px; font-weight:700; text-align:center; padding:16px; }
@media (max-width:950px) { .pending-head { grid-template-columns:46px minmax(0,1fr); }.pending-meta { grid-column:2; }.pending-body { padding-inline-start:0; } }
@media (max-width:650px) { .career-pending { min-height:156px; }.pending-head { grid-template-columns:42px minmax(0,1fr); gap:9px; }.pending-logo { width:42px; height:42px; }.pending-overlay { font-size:13px; } }


/* Compact technology panel: custom technical motifs, one shared surface, no large cards. */
.technology-section { padding-block:24px; background:#fff; border-bottom:1px solid #e6edf5; }
.technology-grid { display:grid; gap:15px; }
.technology-heading h2 { display:flex; align-items:center; gap:0; color:var(--ink); font-size:clamp(17px,1.55vw,21px); font-weight:700; line-height:1.55; }
.technology-content { min-width:0; }
.technology-cards { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); border:1px solid #dfe8f3; background:#fbfdff; border-radius:12px; }
.technology-card { display:grid; grid-template-columns:48px minmax(0,1fr); align-content:center; align-items:start; gap:12px; min-width:0; padding:17px 15px; border-inline-end:1px solid #e1e9f2; }
.technology-card:last-child { border-inline-end:0; }
.technology-icon { display:grid; place-items:center; width:48px; height:45px; flex:none; margin-top:1px; }
.technology-icon svg { width:100%; height:100%; overflow:visible; }
.technology-card-copy { min-width:0; }
.technology-card h3 { font-size:13px; font-weight:700; line-height:1.55; overflow-wrap:anywhere; color:var(--ink); }
.technology-card p { margin-top:5px; font-size:12px; line-height:1.65; color:var(--muted); overflow-wrap:anywhere; }
@media (max-width:1150px) { .technology-card { grid-template-columns:42px minmax(0,1fr); gap:9px; padding:15px 11px; } .technology-icon { width:42px; height:40px; } }
/* Keep the existing navigation adjustment unchanged. */
@media (max-width:1050px) and (min-width:951px) { .desktop-nav { gap:10px; } .desktop-nav a { font-size:12px; } }
@media (max-width:950px) {
  .technology-cards { grid-template-columns:repeat(2,minmax(0,1fr)); }
  .technology-card:nth-child(even) { border-inline-end:0; }
  .technology-card:nth-child(-n+2) { border-bottom:1px solid #e1e9f2; }
}
@media (max-width:650px) {
  .technology-section { padding-block:19px; }
  .technology-grid { gap:12px; }
  .technology-card { grid-template-columns:1fr; gap:7px; padding:12px; align-content:start; }
  .technology-icon { width:43px; height:38px; margin:0; }
  .technology-card h3 { font-size:12px; }
  .technology-card p { font-size:11.5px; line-height:1.7; }
}
@media (max-width:370px) { .technology-card { padding:10px; } }

</style>
