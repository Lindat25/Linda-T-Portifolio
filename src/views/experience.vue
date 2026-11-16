<template>
  <main class="experience-page">
    <!-- Ambient Violet Glow (Design Continuity) -->
    <div class="ambient-glow" aria-hidden="true"></div>

    <div class="experience-wrapper">
      <!-- Page Header -->
      <header class="page-header">
        <div class="badge-pill">
          <span class="badge-dot"></span>
          <span>Career Milestones</span>
        </div>
        <h1 class="header-title">
          Engineering &amp; <span class="gradient-text">Experience.</span>
        </h1>
        <p class="header-subtitle">
          A track record of engineering full-stack platforms, optimizing site performance, and delivering reliable technical infrastructure.
        </p>
      </header>

      <!-- Career Timeline -->
      <section class="timeline-section" aria-label="Work Experience">
        <div class="section-title-wrap">
          <span class="section-eyebrow">Professional History</span>
          <h2 class="section-heading">Roles &amp; Impact</h2>
        </div>

        <div class="timeline-rail">
          <article
            v-for="(job, index) in experiences"
            :key="job.company + index"
            class="timeline-card"
          >
            <!-- Timeline Stem Node -->
            <div class="timeline-node">
              <div class="node-dot" :class="{ 'active-node': job.isCurrent }"></div>
              <div class="node-line"></div>
            </div>

            <!-- Experience Card Content -->
            <div class="experience-card" :class="{ 'current-role': job.isCurrent }">
              <!-- Card Header -->
              <div class="card-header-row">
                <div class="company-badge-wrap">
                  <div class="company-avatar">
                    <span>{{ job.company.charAt(0) }}</span>
                  </div>
                  <div class="role-details">
                    <div class="role-title-row">
                      <h3 class="role-title">{{ job.title }}</h3>
                      <span v-if="job.isCurrent" class="current-badge">Present</span>
                    </div>
                    <div class="company-sub">
                      <span class="company-name">{{ job.company }}</span>
                      <span class="sub-sep">&bull;</span>
                      <span class="location-text">
                        <svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                          <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path>
                          <circle cx="12" cy="10" r="3"></circle>
                        </svg>
                        {{ job.location }}
                      </span>
                    </div>
                  </div>
                </div>

                <div class="role-meta-tags">
                  <span class="type-pill" :class="job.type.toLowerCase()">{{ job.type }}</span>
                  <span class="duration-pill">{{ job.duration }}</span>
                </div>
              </div>

              <!-- Executive Summary -->
              <p class="job-summary">{{ job.summary }}</p>

              <!-- Key Achievements -->
              <div class="achievements-wrap">
                <h4 class="sub-label">Key Deliverables &amp; Outcomes</h4>
                <ul class="achievement-list">
                  <li v-for="item in job.achievements" :key="item">
                    <span class="check-icon">
                      <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                        <polyline points="20 6 9 17 4 12"></polyline>
                      </svg>
                    </span>
                    <span>{{ item }}</span>
                  </li>
                </ul>
              </div>

              <!-- Tech Stack Tags -->
              <div class="tech-stack-row">
                <span class="stack-label">Stack:</span>
                <div class="tech-chips">
                  <span v-for="tech in job.technologies" :key="tech" class="tech-chip">
                    {{ tech }}
                  </span>
                </div>
              </div>
            </div>
          </article>
        </div>
      </section>

      <!-- Educational Background Grid -->
      <section class="education-section">
        <div class="section-title-wrap">
          <span class="section-eyebrow">Academic Foundation</span>
          <h2 class="section-heading">Education &amp; Credentials</h2>
        </div>

        <div class="education-grid">
          <div v-for="edu in education" :key="edu.institution" class="education-card">
            <div class="edu-top">
              <div class="edu-icon-frame">
                <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M22 10v6M2 10l10-5 10 5-10 5z"></path>
                  <path d="M6 12v5c3 3 9 3 12 0v-5"></path>
                </svg>
              </div>
              <div class="edu-meta-right">
                <span class="edu-duration">{{ edu.duration }}</span>
                <span v-if="edu.grade" class="grade-badge">{{ edu.grade }}</span>
              </div>
            </div>

            <h3 class="edu-degree">{{ edu.degree }}</h3>
            <h4 class="edu-institution">{{ edu.institution }}</h4>
            <p class="edu-desc">{{ edu.description }}</p>

            <div v-if="edu.subjects" class="edu-subjects">
              <span class="sub-label">Focus Areas:</span>
              <div class="subject-chips">
                <span v-for="sub in edu.subjects" :key="sub" class="subject-chip">{{ sub }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'

const experiences = ref([
  {
  title: 'Web Developer & IT Support Specialist',
  company: 'Suwani Plant Hire',
  location: 'Harare, Zimbabwe',
  duration: 'May 2025 – Present',
  year: '2025 – Present',
  type: 'Full-time',
  isCurrent: true,
  summary: 'Directing full-cycle digital delivery—from initial website UI/UX design and brand visuals to full-stack WordPress engineering, link-building campaigns, cloud hosting, and technical system support.',
  achievements: [
    'Designed and developed custom, responsive websites and web applications from concept to launch, creating modern UI/UX layouts, wireframes, and brand graphics aligned with business goals.',
    'Boosted search engine rankings and domain authority through strategic link-building campaigns, comprehensive XML sitemap architecture, and Google Search Console performance tracking.',
    'Accelerated page load speeds and overall site performance by eliminating runtime console errors, streamlining design assets, and fine-tuning server-side optimization strategies.',
    'Orchestrated seamless cloud site migrations and resolved complex DNS and domain routing configurations with zero downtime.',
    'Delivered end-to-end technical IT support and system maintenance, communicating project roadmaps and technical solutions directly to key stakeholders to eliminate operational downtime.'
  ],
  technologies: [
    'Website Design (UI/UX)',
    'WordPress',
    'Link Building & SEO',
    'Cloud Infrastructure',
    'Server Optimization',
    'DNS Management',
    'Google Search Console',
    'PHP'
  ]
},
  {
    title: 'Web Developer',
    company: 'OD International',
    location: 'Umhlanga, Durban',
    duration: 'Sept 2024 – Dec 2024',
    year: '2024',
    type: 'Full-time',
    isCurrent: false,
    summary: 'Led the architecture and engineering of high-conversion client web solutions, designed Flutter mobile prototypes, and authored automated scripts for competitive market intelligence.',
    achievements: [
      'Elevated user engagement by 40% through custom-tailored WordPress and Framer web builds',
      'Engineered automated data collection scripts for competitor intelligence and analytics reporting',
      'Developed and configured production mobile application prototypes for Google Play Store compliance',
      'Enhanced digital brand presence and client reach by 45% with responsive multi-platform assets'
    ],
    technologies: ['WordPress', 'Framer', 'Flutter', 'Python', 'SEO', 'JavaScript']
  },
  {
    title: 'WordPress Developer & Technical Assistant',
    company: 'Great Systems',
    location: 'Harare, Zimbabwe (Remote)',
    duration: 'Nov 2023 – Aug 2024',
    year: '2023 – 2024',
    type: 'Remote',
    isCurrent: false,
    summary: 'Spearheaded end-to-end e-commerce builds, multi-channel technical SEO, and authoring comprehensive technical documentation to streamline customer operations.',
    achievements: [
      'Architected 5 commercial websites including complex WooCommerce e-commerce platforms',
      'Achieved a 20% organic traffic surge via technical SEO auditing, schema markup, and speed optimization',
      'Generated a 35% growth in qualified sales inquiries through conversion-focused landing pages',
      'Reduced client support tickets by 30% by developing standardized self-service technical documentation'
    ],
    technologies: ['WordPress', 'WooCommerce', 'PHP', 'Technical Writing', 'SEO', 'MySQL']
  },
  {
  title: 'Software Developer & Programming Instructor',
  company: 'Omni-Learning',
  location: 'Harare, Zimbabwe',
  duration: 'Jan 2021 – Jul 2024',
  year: '2021 – 2024',
  type: 'Part-time',
  isCurrent: false,
  summary: 'Joined initially as a Software Developer Attachee and was retained based on performance to engineer learning interfaces and lead multi-tier coding education programs across primary and secondary school levels.',
  achievements: [
    'Retained and transitioned from an initial Software Developer Attachee into a full-scope developer and technical instructor responsible for platform features and coding curricula.',
    'Engineered responsive, interactive e-learning interface components and modular web features using Vue.js and modern JavaScript to elevate student digital engagement.',
    'Designed and delivered comprehensive web development courses (HTML5, CSS3, JavaScript) for high school students, guiding them through hands-on labs and building live web projects.',
    'Spearheaded foundational programming and algorithmic logic workshops for primary school learners using Scratch, establishing early computational problem-solving skills.',
    'Mentored over 100+ students across various grade levels, conducting code reviews and cultivating practical technical literacy that measurably improved course completion rates.'
  ],
  technologies: [
    'Vue.js',
    'JavaScript',
    'HTML5 & CSS3',
    'Scratch Programming',
    'Curriculum Design',
    'Technical Instruction'
  ]
}
])

const education = ref([
  {
    degree: 'BSc (Hons) in Computer Science',
    institution: 'University of Zimbabwe',
    duration: '2019 – 2023',
    grade: 'Upper Second Class (2.1)',
    description: 'Comprehensive computer science degree emphasizing software engineering, algorithm analysis, relational database design, and computer network architecture.',
    subjects: ['Software Engineering', 'Data Structures & Algorithms', 'Database Systems', 'Computer Networks', 'Web Technologies']
  },
  {
    degree: 'Advanced Level Certificate',
    institution: 'Mufakose High School',
    duration: '2017 – 2018',
    grade: '3 A-Level Passes',
    description: 'Rigorous preparatory education focusing on high-level quantitative analysis, logical reasoning, and commercial enterprise accounting principles.',
    subjects: ['Mathematics', 'Accounting', 'Business Studies']
  }
])
</script>

<style scoped>
/* ==========================================================
   PAGE CANVAS & TYPOGRAPHY
   ========================================================== */
.experience-page {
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

.experience-wrapper {
  position: relative;
  z-index: 1;
  max-width: 1000px;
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

/* Section Title Headings */
.section-title-wrap {
  margin-bottom: 1.8rem;
}

.section-eyebrow {
  font-size: 0.76rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 700;
  color: #7c3aed;
  display: block;
  margin-bottom: 0.3rem;
}

.section-heading {
  font-size: 1.45rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
  letter-spacing: -0.01em;
}

/* ==========================================================
   UNILATERAL TIMELINE RAIL (Clean & Editorial)
   ========================================================== */
.timeline-rail {
  display: flex;
  flex-direction: column;
  position: relative;
}

.timeline-card {
  display: flex;
  position: relative;
  padding-bottom: 2.2rem;
}

.timeline-card:last-child {
  padding-bottom: 0;
}

/* Continuous Vertical Stem & Node */
.timeline-node {
  width: 32px;
  display: flex;
  flex-direction: column;
  align-items: center;
  flex-shrink: 0;
  margin-right: 1.5rem;
}

.node-dot {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: #ffffff;
  border: 3px solid #94a3b8;
  box-shadow: 0 0 0 4px rgba(148, 163, 184, 0.15);
  margin-top: 1.8rem;
  z-index: 2;
  transition: all 0.2s ease;
}

.node-dot.active-node {
  border-color: #6366f1;
  box-shadow: 0 0 0 5px rgba(99, 102, 241, 0.25);
  background: #6366f1;
}

.node-line {
  flex: 1;
  width: 2px;
  background: #e2e8f0;
  margin-top: 0.4rem;
}

.timeline-card:last-child .node-line {
  display: none;
}

/* Experience Card Body */
.experience-card {
  flex: 1;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 1.8rem 2rem;
  box-shadow: 0 4px 18px rgba(15, 23, 42, 0.03);
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.experience-card.current-role {
  border-color: rgba(99, 102, 241, 0.3);
  background: linear-gradient(180deg, #ffffff 0%, #faf9ff 100%);
}

.experience-card:hover {
  transform: translateY(-2px);
  border-color: rgba(99, 102, 241, 0.35);
  box-shadow: 0 12px 28px rgba(79, 70, 229, 0.07);
}

/* Card Header */
.card-header-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 1rem;
}

.company-badge-wrap {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.company-avatar {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  background: radial-gradient(100% 120% at 50% 0%, #1e153b 0%, #0e0a1b 100%);
  border: 1px solid rgba(139, 92, 246, 0.25);
  color: #ede9fe;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  font-weight: 700;
  flex-shrink: 0;
}

.role-details {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.role-title-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  flex-wrap: wrap;
}

.role-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
  letter-spacing: -0.01em;
}

.current-badge {
  font-size: 0.68rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  background: rgba(16, 185, 129, 0.12);
  color: #059669;
  border: 1px solid rgba(16, 185, 129, 0.3);
  padding: 0.15rem 0.55rem;
  border-radius: 999px;
}

.company-sub {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.88rem;
  color: #64748b;
  flex-wrap: wrap;
}

.company-name {
  font-weight: 600;
  color: #4f46e5;
}

.location-text {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
}

.sub-sep {
  opacity: 0.4;
}

/* Badges & Meta */
.role-meta-tags {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.type-pill {
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 0.25rem 0.65rem;
  border-radius: 999px;
  background: #f1f5f9;
  color: #475569;
}

.type-pill.remote {
  background: rgba(99, 102, 241, 0.1);
  color: #4f46e5;
}

.duration-pill {
  font-size: 0.8rem;
  font-weight: 600;
  color: #64748b;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
}

.job-summary {
  font-size: 0.94rem;
  line-height: 1.65;
  color: #334155;
  margin: 0;
}

/* Deliverables & Outcomes */
.achievements-wrap {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.sub-label {
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 700;
  color: #94a3b8;
  margin: 0;
}

.achievement-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
}

.achievement-list li {
  display: flex;
  align-items: flex-start;
  gap: 0.65rem;
  font-size: 0.9rem;
  color: #475569;
  line-height: 1.55;
}

.check-icon {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: rgba(16, 185, 129, 0.12);
  color: #059669;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 0.15rem;
}

/* Stack Chips */
.tech-stack-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  flex-wrap: wrap;
  padding-top: 0.6rem;
  border-top: 1px solid #f1f5f9;
}

.stack-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: #94a3b8;
}

.tech-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}

.tech-chip {
  font-size: 0.74rem;
  font-weight: 500;
  padding: 0.2rem 0.55rem;
  border-radius: 6px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  color: #334155;
}

/* ==========================================================
   ACADEMIC CREDENTIALS
   ========================================================== */
.education-section {
  display: flex;
  flex-direction: column;
}

.education-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 1.5rem;
}

.education-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 1.8rem;
  box-shadow: 0 4px 18px rgba(15, 23, 42, 0.03);
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.education-card:hover {
  transform: translateY(-2px);
  border-color: rgba(99, 102, 241, 0.35);
}

.edu-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.edu-icon-frame {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: rgba(99, 102, 241, 0.08);
  color: #4f46e5;
  display: flex;
  align-items: center;
  justify-content: center;
}

.edu-meta-right {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.edu-duration {
  font-size: 0.78rem;
  color: #64748b;
  font-weight: 600;
}

.grade-badge {
  font-size: 0.72rem;
  font-weight: 700;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: rgba(16, 185, 129, 0.12);
  color: #059669;
}

.edu-degree {
  font-size: 1.15rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0.2rem 0 0;
  letter-spacing: -0.01em;
}

.edu-institution {
  font-size: 0.92rem;
  font-weight: 600;
  color: #4f46e5;
  margin: 0;
}

.edu-desc {
  font-size: 0.88rem;
  color: #64748b;
  line-height: 1.6;
  margin: 0;
}

.edu-subjects {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin-top: auto;
  padding-top: 0.6rem;
}

.subject-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}

.subject-chip {
  font-size: 0.72rem;
  background: #f1f5f9;
  color: #475569;
  padding: 0.2rem 0.55rem;
  border-radius: 4px;
}

/* ==========================================================
   RESPONSIVE DESIGN
   ========================================================== */
@media (max-width: 768px) {
  .experience-page {
    padding: 2.5rem 1.25rem 5rem;
  }

  .timeline-node {
    margin-right: 0.9rem;
    width: 20px;
  }

  .node-dot {
    width: 12px;
    height: 12px;
    margin-top: 1.4rem;
  }

  .experience-card {
    padding: 1.4rem;
  }

  .card-header-row {
    flex-direction: column;
    align-items: flex-start;
  }

  .role-meta-tags {
    flex-wrap: wrap;
  }

  .education-grid {
    grid-template-columns: 1fr;
  }
}
</style>