<template>
  <main class="skills-page">
    <!-- Ambient Violet Glow (Theme Continuity) -->
    <div class="ambient-glow" aria-hidden="true"></div>

    <div class="skills-wrapper">
      <!-- Section Header -->
      <header class="page-header">
        <div class="badge-pill">
          <span class="badge-dot"></span>
          <span>Technical Capabilities</span>
        </div>
        <h1 class="header-title">
          Skills, Tools &amp; <span class="gradient-text">Architecture.</span>
        </h1>
        <p class="header-subtitle">
          A disciplined stack balancing modern full-stack web engineering, CMS scalability, and emerging specializations in data analytics and security.
        </p>
      </header>

      <!-- 1. Technical Stack Clusters -->
      <div class="clusters-container">
        <!-- Cluster 1: Languages & Full-Stack Development -->
        <section class="cluster-card">
          <div class="cluster-header">
            <div class="cluster-icon-box">
              <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <polyline points="16 18 22 12 16 6"></polyline>
                <polyline points="8 6 2 12 8 18"></polyline>
              </svg>
            </div>
            <div>
              <h2 class="cluster-title">Programming &amp; Core Stacks</h2>
              <p class="cluster-caption">Frontend systems, server runtimes, and mobile frameworks</p>
            </div>
          </div>

          <div class="skills-subgrid">
            <article v-for="skill in coreDevelopment" :key="skill.name" class="skill-tile">
              <div class="skill-meta-top">
                <h3 class="skill-name">{{ skill.name }}</h3>
                <span class="level-pill" :class="skill.level">{{ skill.levelLabel }}</span>
              </div>
              <div class="meter-track">
                <div class="meter-bar" :style="{ width: skill.percentage + '%' }"></div>
              </div>
              <p class="skill-description">{{ skill.description }}</p>
            </article>
          </div>
        </section>

        <!-- Cluster 2: Data Analytics & Databases -->
        <section class="cluster-card">
          <div class="cluster-header">
            <div class="cluster-icon-box">
              <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <ellipse cx="12" cy="5" rx="9" ry="3"></ellipse>
                <path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"></path>
                <path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"></path>
              </svg>
            </div>
            <div>
              <h2 class="cluster-title">Data Analytics &amp; Databases</h2>
              <p class="cluster-caption">Exploratory data analysis, relational structures, and modeling</p>
            </div>
          </div>

          <div class="skills-subgrid">
            <article v-for="skill in dataAnalytics" :key="skill.name" class="skill-tile">
              <div class="skill-meta-top">
                <h3 class="skill-name">{{ skill.name }}</h3>
                <span class="level-pill" :class="skill.level">{{ skill.levelLabel }}</span>
              </div>
              <div class="meter-track">
                <div class="meter-bar" :style="{ width: skill.percentage + '%' }"></div>
              </div>
              <p class="skill-description">{{ skill.description }}</p>
            </article>
          </div>
        </section>

        <!-- Cluster 3: Creative & Engineering Tooling -->
        <section class="cluster-card">
          <div class="cluster-header">
            <div class="cluster-icon-box">
              <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"></path>
              </svg>
            </div>
            <div>
              <h2 class="cluster-title">Engineering Tools &amp; Design</h2>
              <p class="cluster-caption">Version control, asset preparation, and collaborative workflows</p>
            </div>
          </div>

          <div class="skills-subgrid">
            <article v-for="skill in designTools" :key="skill.name" class="skill-tile">
              <div class="skill-meta-top">
                <h3 class="skill-name">{{ skill.name }}</h3>
                <span class="level-pill" :class="skill.level">{{ skill.levelLabel }}</span>
              </div>
              <div class="meter-track">
                <div class="meter-bar" :style="{ width: skill.percentage + '%' }"></div>
              </div>
              <p class="skill-description">{{ skill.description }}</p>
            </article>
          </div>
        </section>
      </div>

      <!-- 2. Ongoing Upskilling & Certifications (Midnight Violet Showcase) -->
      <section class="learning-banner">
        <div class="banner-grid-texture" aria-hidden="true"></div>
        <div class="banner-header">
          <span class="banner-badge">Continuing Education</span>
          <h2 class="banner-title">Active Certifications &amp; Specializations</h2>
          <p class="banner-subtitle">
            Expanding core web engineering into enterprise security and advanced business intelligence.
          </p>
        </div>

        <div class="learning-cards-grid">
          <div v-for="course in currentLearning" :key="course.name" class="learning-panel">
            <div class="panel-top">
              <div class="panel-icon-wrap">
                <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path>
                </svg>
              </div>
              <span class="timeline-tag">{{ course.completion }}</span>
            </div>
            <h3 class="course-name">{{ course.name }}</h3>
            <p class="course-desc">{{ course.description }}</p>
            
            <div class="course-progress-wrap">
              <div class="course-track">
                <div class="course-fill" :style="{ width: course.progress + '%' }"></div>
              </div>
              <span class="course-pct">{{ course.progress }}% Progress</span>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Professional & Operational Impact -->
      <section class="soft-section">
        <div class="soft-header">
          <span class="section-eyebrow">Workplace Excellence</span>
          <h2 class="soft-title">Professional &amp; Operational Strengths</h2>
        </div>

        <div class="soft-grid">
          <div v-for="skill in softSkills" :key="skill.name" class="soft-card">
            <div class="soft-icon" v-html="skill.iconSvg"></div>
            <h3 class="soft-name">{{ skill.name }}</h3>
            <p class="soft-desc">{{ skill.description }}</p>
          </div>
        </div>
      </section>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'

const coreDevelopment = ref([
  {
    name: 'Vue.js',
    level: 'advanced',
    levelLabel: 'Advanced',
    percentage: 90,
    description: 'Component architecture, Vue Router, state management, and responsive reactive interfaces.'
  },
  {
    name: 'PHP & Laravel',
    level: 'advanced',
    levelLabel: 'Advanced',
    percentage: 90,
    description: 'MVC structuring, custom REST API design, Eloquent ORM, and secure backend routing.'
  },
  {
    name: 'WordPress CMS',
    level: 'expert',
    levelLabel: 'Mastery',
    percentage: 95,
    description: 'Bespoke theme styling, Elementor Pro architecture, custom post taxonomies, and WooCommerce.'
  },
  {
    name: 'JavaScript (ES6+)',
    level: 'advanced',
    levelLabel: 'Advanced',
    percentage: 85,
    description: 'Modern asynchronous programming, DOM lifecycle manipulation, and client-side logic.'
  },
  {
    name: 'HTML5 & Modern CSS',
    level: 'expert',
    levelLabel: 'Mastery',
    percentage: 95,
    description: 'Semantic markup, CSS Grid, Flexbox, media queries, and responsive accessibility.'
  },
  {
    name: 'Flutter & Dart',
    level: 'intermediate',
    levelLabel: 'Proficient',
    percentage: 70,
    description: 'Cross-platform mobile UI prototyping, widget composition, and client mobile integrations.'
  }
])

const dataAnalytics = ref([
  {
    name: 'Python for Data Analysis',
    level: 'advanced',
    levelLabel: 'Advanced',
    percentage: 80,
    description: 'Tabular data cleansing, statistical transformation, and workflow manipulation using Pandas & NumPy.'
  },
  {
    name: 'MySQL Database Systems',
    level: 'advanced',
    levelLabel: 'Advanced',
    percentage: 85,
    description: 'Relational schema architecture, indexed queries, foreign-key relationships, and data integrity.'
  },
  {
    name: 'Data Visualization & EDA',
    level: 'intermediate',
    levelLabel: 'Proficient',
    percentage: 75,
    description: 'Extracting exploratory patterns and communicating business trends via structured metrics.'
  },
  {
    name: 'Machine Learning Foundations',
    level: 'intermediate',
    levelLabel: 'Intermediate',
    percentage: 70,
    description: 'Predictive classification, algorithmic regression, and model validation using Scikit-Learn.'
  }
])

const designTools = ref([
  {
    name: 'Git & GitHub Workflows',
    level: 'advanced',
    levelLabel: 'Advanced',
    percentage: 85,
    description: 'Version control branch strategies, collaborative PR reviews, and remote repository hygiene.'
  },
  {
    name: 'Adobe Photoshop',
    level: 'intermediate',
    levelLabel: 'Proficient',
    percentage: 75,
    description: 'High-res image optimization, digital asset compositing, and visual banner preparation.'
  },
  {
    name: 'Adobe Illustrator',
    level: 'intermediate',
    levelLabel: 'Proficient',
    percentage: 70,
    description: 'Vector asset production, brand identity scaling, iconography, and print/web preparation.'
  },
  {
    name: 'Canva Pro & Visual Specs',
    level: 'advanced',
    levelLabel: 'Advanced',
    percentage: 90,
    description: 'Rapid marketing collateral design, campaign assets, and social pitch presentations.'
  }
])

const currentLearning = ref([
  {
    name: 'Advanced Data Analytics & BI',
    completion: 'Target Completion: 2026',
    progress: 75,
    description: 'Deepening statistical SQL queries, automated ETL scripting, and executive KPI reporting pipelines.'
  },
  {
    name: 'Cybersecurity & Threat Detection',
    completion: 'Professional Training',
    progress: 55,
    description: 'Network vulnerability protocols, endpoint security policies, and defense-in-depth infrastructure.'
  }
])

const softSkills = ref([
  {
    name: 'Technical Writing & Documentation',
    iconSvg: `<svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="16" y1="13" x2="8" y2="13"></line><line x1="16" y1="17" x2="8" y2="17"></line><polyline points="10 9 9 9 8 9"></polyline></svg>`,
    description: 'Authoring clean system guides and client handbooks that reduce recurring support queries.'
  },
  {
    name: 'Analytical Troubleshooting',
    iconSvg: `<svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg>`,
    description: 'Methodical root-cause investigation across application code, network endpoints, and operating systems.'
  },
  {
    name: 'Project Lifecycle Management',
    iconSvg: `<svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>`,
    description: 'Translating business milestones into actionable sprints, ensuring on-schedule delivery and quality.'
  },
  {
    name: 'Collaborative Problem Solving',
    iconSvg: `<svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>`,
    description: 'Communicating clearly across cross-functional teams, technical peers, and non-technical stakeholders.'
  }
])
</script>

<style scoped>
/* ==========================================================
   PAGE CANVAS & TYPOGRAPHY
   ========================================================== */
.skills-page {
  position: relative;
  min-height: 100vh;
  width: 100%;
  background-color: #f5f5f5;
  color: #0f172a;
  padding: 4rem 2rem 6rem;
  box-sizing: border-box;
  display: flex;
  justify-content: center;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  overflow: hidden;
}

.ambient-glow {
  position: absolute;
  top: -12%;
  left: 50%;
  transform: translateX(-50%);
  width: 900px;
  height: 500px;
  background: radial-gradient(circle, rgba(124, 58, 237, 0.08) 0%, rgba(99, 102, 241, 0.03) 50%, transparent 70%);
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
}

.skills-wrapper {
  position: relative;
  z-index: 1;
  max-width: 1080px;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 3.5rem;
}

/* Header */
.page-header {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.badge-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.35rem 0.95rem;
  background: rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 600;
  color: #4f46e5;
  margin-bottom: 1.1rem;
}

.badge-dot {
  width: 7px;
  height: 7px;
  background: #4f46e5;
  border-radius: 50%;
}

.header-title {
  font-size: clamp(2.2rem, 4.5vw, 3.2rem);
  font-weight: 800;
  color: #0f172a;
  letter-spacing: -0.03em;
  margin: 0 0 0.8rem;
  line-height: 1.2;
}

.gradient-text {
  background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.header-subtitle {
  font-size: 1.05rem;
  color: #64748b;
  max-width: 620px;
  margin: 0;
  line-height: 1.6;
}

/* ==========================================================
   TECHNICAL CLUSTERS
   ========================================================== */
.clusters-container {
  display: flex;
  flex-direction: column;
  gap: 2.2rem;
}

.cluster-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 4px 18px rgba(15, 23, 42, 0.03);
  display: flex;
  flex-direction: column;
  gap: 1.6rem;
}

.cluster-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding-bottom: 1.2rem;
  border-bottom: 1px solid #f1f5f9;
}

.cluster-icon-box {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  background: rgba(99, 102, 241, 0.08);
  color: #4f46e5;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.cluster-title {
  font-size: 1.22rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 0.2rem;
}

.cluster-caption {
  font-size: 0.85rem;
  color: #64748b;
  margin: 0;
}

.skills-subgrid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
  gap: 1.2rem;
}

/* Individual Skill Tile */
.skill-tile {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 1.2rem;
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  transition: all 0.2s ease;
}

.skill-tile:hover {
  background: #ffffff;
  border-color: rgba(99, 102, 241, 0.35);
  box-shadow: 0 6px 18px rgba(79, 70, 229, 0.06);
  transform: translateY(-2px);
}

.skill-meta-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.skill-name {
  font-size: 0.98rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
}

/* Subtle Mastery Pills */
.level-pill {
  font-size: 0.68rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 0.2rem 0.55rem;
  border-radius: 999px;
}

.level-pill.expert {
  background: rgba(16, 185, 129, 0.12);
  color: #059669;
}

.level-pill.advanced {
  background: rgba(99, 102, 241, 0.12);
  color: #4f46e5;
}

.level-pill.intermediate {
  background: rgba(245, 158, 11, 0.12);
  color: #d97706;
}

/* Clean, Sleek 3px Indicator Track */
.meter-track {
  width: 100%;
  height: 4px;
  background: #e2e8f0;
  border-radius: 999px;
  overflow: hidden;
}

.meter-bar {
  height: 100%;
  background: linear-gradient(90deg, #4f46e5, #7c3aed);
  border-radius: 999px;
}

.skill-description {
  font-size: 0.84rem;
  color: #64748b;
  line-height: 1.55;
  margin: 0;
}

/* ==========================================================
   MIDNIGHT VIOLET LEARNING BANNER (Pairs with Projects/Sidebar)
   ========================================================== */
.learning-banner {
  position: relative;
  border-radius: 18px;
  background: radial-gradient(100% 120% at 50% 0%, #1e153b 0%, #0e0a1b 100%);
  border: 1px solid rgba(139, 92, 246, 0.2);
  color: #ffffff;
  padding: 2.4rem;
  overflow: hidden;
  box-shadow: 0 16px 36px rgba(15, 23, 42, 0.15);
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.banner-grid-texture {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(196, 181, 253, 0.12) 1px, transparent 1px);
  background-size: 16px 16px;
  pointer-events: none;
}

.banner-header {
  position: relative;
  z-index: 1;
  max-width: 620px;
}

.banner-badge {
  display: inline-block;
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #c4b5fd;
  margin-bottom: 0.6rem;
}

.banner-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 0.5rem;
  color: #ffffff;
  letter-spacing: -0.02em;
}

.banner-subtitle {
  font-size: 0.92rem;
  color: #94a3b8;
  margin: 0;
  line-height: 1.55;
}

.learning-cards-grid {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 1.4rem;
}

.learning-panel {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(196, 181, 253, 0.15);
  border-radius: 12px;
  padding: 1.4rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  backdrop-filter: blur(8px);
}

.panel-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.panel-icon-wrap {
  width: 36px;
  height: 36px;
  border-radius: 8px;
  background: rgba(139, 92, 246, 0.18);
  border: 1px solid rgba(167, 139, 250, 0.3);
  color: #ede9fe;
  display: flex;
  align-items: center;
  justify-content: center;
}

.timeline-tag {
  font-size: 0.72rem;
  font-weight: 600;
  color: #cbd5e1;
  background: rgba(255, 255, 255, 0.08);
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
}

.course-name {
  font-size: 1.05rem;
  font-weight: 700;
  color: #ffffff;
  margin: 0;
}

.course-desc {
  font-size: 0.85rem;
  color: #94a3b8;
  line-height: 1.55;
  margin: 0;
}

.course-progress-wrap {
  margin-top: auto;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.course-track {
  width: 100%;
  height: 4px;
  background: rgba(255, 255, 255, 0.12);
  border-radius: 999px;
  overflow: hidden;
}

.course-fill {
  height: 100%;
  background: linear-gradient(90deg, #818cf8, #c084fc);
  border-radius: 999px;
}

.course-pct {
  font-size: 0.72rem;
  color: #c4b5fd;
  font-weight: 600;
  align-self: flex-end;
}

/* ==========================================================
   PROFESSIONAL & SOFT SKILLS
   ========================================================== */
.soft-section {
  display: flex;
  flex-direction: column;
  gap: 1.8rem;
}

.soft-header {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.section-eyebrow {
  font-size: 0.76rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 700;
  color: #7c3aed;
}

.soft-title {
  font-size: 1.35rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
}

.soft-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1.25rem;
}

.soft-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  padding: 1.5rem 1.3rem;
  box-shadow: 0 4px 14px rgba(15, 23, 42, 0.02);
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.soft-card:hover {
  transform: translateY(-3px);
  border-color: rgba(99, 102, 241, 0.3);
}

.soft-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: rgba(99, 102, 241, 0.08);
  color: #4f46e5;
  display: flex;
  align-items: center;
  justify-content: center;
}

.soft-name {
  font-size: 1rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
}

.soft-desc {
  font-size: 0.85rem;
  color: #64748b;
  line-height: 1.6;
  margin: 0;
}

/* ==========================================================
   RESPONSIVE DESIGN
   ========================================================== */
@media (max-width: 768px) {
  .skills-page {
    padding: 2.5rem 1.25rem 5rem;
  }

  .cluster-card {
    padding: 1.4rem;
  }

  .skills-subgrid {
    grid-template-columns: 1fr;
  }

  .learning-banner {
    padding: 1.5rem;
  }

  .learning-cards-grid {
    grid-template-columns: 1fr;
  }

  .soft-grid {
    grid-template-columns: 1fr;
  }
}
</style>