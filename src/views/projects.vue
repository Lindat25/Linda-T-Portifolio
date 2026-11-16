<template>
  <main class="projects-page">
    <!-- Ambient Violet Glow (Theme Continuity) -->
    <div class="ambient-glow" aria-hidden="true"></div>

    <div class="projects-container">
      <!-- Page Header -->
      <header class="page-header">
        <div class="badge-pill">
          <span class="badge-dot"></span>
          <span>Verified Production Portfolio</span>
        </div>
        <h1 class="header-title">
          Production Websites &amp; <span class="gradient-text">Platforms.</span>
        </h1>
        <p class="header-subtitle">
          A showcase of live client websites, digital publications, custom tools, and web applications. Filter by category or search by technology below.
        </p>
      </header>

      <!-- Control Bar: Category Filters & Search -->
      <div class="toolbar">
        <div class="filter-pills" role="tablist" aria-label="Project categories">
          <button
            v-for="cat in categories"
            :key="cat"
            @click="selectCategory(cat)"
            :class="['pill-btn', { active: activeCategory === cat }]"
          >
            <span>{{ cat }}</span>
            <span class="pill-count">{{ getCategoryCount(cat) }}</span>
          </button>
        </div>

        <div class="search-input-wrap">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="8"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
          <input
            type="text"
            v-model="searchQuery"
            placeholder="Search by client, domain, or tech (e.g. WordPress, SEO, Solar)..."
          />
          <button v-if="searchQuery" @click="searchQuery = ''" class="clear-btn">&times;</button>
        </div>
      </div>

      <!-- Zero Search Results State -->
      <div v-if="filteredProjects.length === 0" class="empty-state">
        <p>No websites found matching "{{ searchQuery }}" in this category.</p>
        <button class="btn-reset" @click="resetFilters">Show All Websites</button>
      </div>

      <!-- Unified 3-Column Responsive Grid -->
      <div v-else class="projects-grid">
        <article
          v-for="project in paginatedProjects"
          :key="project.id"
          class="project-tile"
          @click="openModal(project)"
        >
          <!-- Card Header Bar -->
          <div class="tile-header">
            <div class="client-brand">
              <div class="brand-avatar">
                <span>{{ project.title.charAt(0) }}</span>
              </div>
              <div class="client-titles">
                <h2 class="client-name">{{ project.title }}</h2>
                <span class="client-domain" v-if="project.demo">
                  <span class="status-indicator"></span>
                  {{ getDisplayDomain(project.demo) }}
                </span>
                <span class="client-domain internal" v-else>
                  Internal Enterprise Application
                </span>
              </div>
            </div>

            <span class="category-badge">{{ project.category }}</span>
          </div>

          <!-- Card Description -->
          <p class="tile-description">
            {{ project.shortDescription }}
          </p>

          <!-- Deliverable Focus Highlight -->
          <div class="deliverable-highlight">
            <span class="del-label">Deliverable:</span>
            <span class="del-val">{{ project.deliverable }}</span>
          </div>

          <!-- Technologies Footer & Direct Links -->
          <div class="tile-footer">
            <div class="tech-pills">
              <span v-for="tech in project.technologies.slice(0, 3)" :key="tech" class="tech-chip">
                {{ tech }}
              </span>
              <span v-if="project.technologies.length > 3" class="tech-more">
                +{{ project.technologies.length - 3 }}
              </span>
            </div>

            <div class="action-buttons" @click.stop>
              <a
                v-if="project.demo"
                :href="formatUrl(project.demo)"
                target="_blank"
                rel="noopener noreferrer"
                class="btn-live"
                title="Open Live Website"
              >
                <span>Live Site</span>
                <svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
                  <polyline points="15 3 21 3 21 9"></polyline>
                  <line x1="10" y1="14" x2="21" y2="3"></line>
                </svg>
              </a>

              <button class="btn-details" @click="openModal(project)">
                Case Study
              </button>
            </div>
          </div>
        </article>
      </div>

      <!-- Pagination Controls -->
      <nav v-if="totalPages > 1" class="pagination-bar" aria-label="Page navigation">
        <button
          class="page-btn"
          :disabled="currentPage === 1"
          @click="currentPage--"
        >
          &larr; Previous
        </button>

        <div class="page-numbers">
          <button
            v-for="page in totalPages"
            :key="page"
            :class="['page-number', { active: currentPage === page }]"
            @click="currentPage = page"
          >
            {{ page }}
          </button>
        </div>

        <button
          class="page-btn"
          :disabled="currentPage === totalPages"
          @click="currentPage++"
        >
          Next &rarr;
        </button>
      </nav>
    </div>

    <!-- Case Study Detail Modal -->
    <teleport to="body">
      <transition name="modal-fade">
        <div
          v-if="selectedProject"
          class="modal-backdrop"
          @click.self="closeModal"
          role="dialog"
          aria-modal="true"
        >
          <div class="modal-dialog">
            <header class="modal-header">
              <div>
                <span class="modal-badge">{{ selectedProject.category }}</span>
                <h2 class="modal-title">{{ selectedProject.title }}</h2>
              </div>
              <button class="modal-close-btn" @click="closeModal" aria-label="Close dialog">&times;</button>
            </header>

            <div class="modal-body-scroll">
              <div class="modal-cta-row" v-if="selectedProject.demo || selectedProject.github">
                <a
                  v-if="selectedProject.demo"
                  :href="formatUrl(selectedProject.demo)"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="btn-modal primary"
                >
                  <span>Launch Live Platform</span>
                  <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2.2">
                    <line x1="5" y1="12" x2="19" y2="12"></line>
                    <polyline points="12 5 19 12 12 19"></polyline>
                  </svg>
                </a>
                <a
                  v-if="selectedProject.github"
                  :href="selectedProject.github"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="btn-modal secondary"
                >
                  <span>Inspect Codebase</span>
                </a>
              </div>

              <div class="modal-group">
                <h4 class="group-label">Architecture &amp; Scope</h4>
                <p class="group-text">{{ selectedProject.fullDescription }}</p>
              </div>

              <div class="modal-group" v-if="selectedProject.features">
                <h4 class="group-label">Key Features &amp; Deliverables</h4>
                <ul class="feature-checklist">
                  <li v-for="feature in selectedProject.features" :key="feature">
                    <span class="check-bullet">&bull;</span>
                    <span>{{ feature }}</span>
                  </li>
                </ul>
              </div>

              <div class="modal-group">
                <h4 class="group-label">Technologies &amp; Frameworks</h4>
                <div class="modal-tags">
                  <span v-for="tech in selectedProject.technologies" :key="tech" class="tech-chip">
                    {{ tech }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </transition>
    </teleport>
  </main>
</template>

<script setup>
import { ref, computed, watch, onBeforeUnmount } from 'vue'

const activeCategory = ref('All')
const searchQuery = ref('')
const selectedProject = ref(null)
const currentPage = ref(1)
const itemsPerPage = 9

const categories = ['All', 'WordPress', 'Web Apps', 'Mobile']

const projects = ref([

// --- OmniLearning Platform ---
  {
    id: 33,
    title: 'OmniLearning EduTech Platform',
    category: 'Web Apps',
    deliverable: 'Frontend Interface, Course Catalog & Student Dashboard',
    shortDescription: 'Comprehensive educational technology and coding platform featuring dynamic course enrollment, interactive kid coding modules, and learning portals.',
    fullDescription: 'Served as Frontend Developer building and maintaining user-facing interfaces for the OmniLearning digital ecosystem. Engineered responsive course navigation flows, student enrollment interfaces, and modular learning layouts connecting students to digital literacy and programming education.',
    technologies: ['Vue.js', 'JavaScript', 'HTML5', 'CSS3', 'PHP', 'UI/UX Design'],
    features: [
      'Responsive, accessible course catalog with multi-tier curriculum routing',
      'Mobile-first student learning layouts optimized for low-latency browsing',
      'Dynamic enrollment flows and interactive coding course showcase pages'
    ],
    demo: 'https://omni-learning.com/'
  },
  // 1. SCOOP TRAVELLER 
  {
    id: 1,
    title: 'Scoop Traveller Australia',
    category: 'WordPress',
    deliverable: 'Curated Destination Guides & Itinerary Publication Hub',
    shortDescription: 'Australian travel publication and destination guide featuring curated luxury itineraries, regional directories, and dynamic travel inquiry flows.',
    fullDescription: 'Designed and developed a comprehensive Australian digital travel publication built on WordPress. Optimized for content-heavy media consumption with high-resolution visual storytelling, curated regional destination guides, mobile-first responsive architecture, and dynamic travel inquiry points.',
    technologies: ['WordPress', 'PHP', 'SEO', 'JavaScript', 'HTML5', 'CSS3'],
    features: [
      'Editorial travel guide and itinerary layout templates',
      'Dynamic regional destination taxonomy with fast image delivery',
      'Mobile-responsive reading experience optimized for high traffic',
      'Integrated lead capture and travel consultation forms'
    ],
    demo: 'https://scooptraveller.com.au/'
  },

  // 2. KERNEL & CODE
  {
    id: 2,
    title: 'Kernel & Code',
    category: 'WordPress',
    deliverable: 'Developer Productivity, Tutorials & Open-Source Hub',
    shortDescription: 'Technical engineering publication targeting developers with Python/JavaScript tutorials, developer tool reviews, and remote tech job insights.',
    fullDescription: 'Technical publication and resource center built for software developers and open-source contributors. Features clean syntax-highlighted tutorials, productivity tool reviews, and structured career resources.',
    technologies: ['WordPress', 'JavaScript', 'Python', 'SEO', 'Technical Writing'],
    features: [
      'Code snippet formatting and responsive developer layout',
      'Structured technical categories for Python, JavaScript, and tooling',
      'SEO-optimized architecture targeting technical search intent'
    ],
    demo: 'https://kernelandcode.com/'
  },

  // 3. BYTESIZE FUTURE
  {
    id: 3,
    title: 'ByteSize Future',
    category: 'WordPress',
    deliverable: 'Consumer Electronics & Emerging Tech Publication',
    shortDescription: 'Consumer-friendly technology blog translating complex AI trends, smart home ecosystems, and wearable health tech into practical guides.',
    fullDescription: 'Content-rich technology publication built to distill emerging AI breakthroughs, smart home devices, and consumer electronics into accessible step-by-step guides.',
    technologies: ['WordPress', 'Elementor', 'SEO', 'CSS3', 'Content Strategy'],
    features: [
      'Modular "How-To" article templates for high readability',
      'Fast-loading asset pipelines for media-rich reviews',
      'Structured category navigation for smart home and AI topics'
    ],
    demo: 'https://bytesizefuture.com/'
  },

  // 4. ROAMBOUND LIFE
  {
    id: 4,
    title: 'Roambound Life',
    category: 'WordPress',
    deliverable: 'Overland Travel & Campervan Conversion Blueprint Hub',
    shortDescription: 'Alternative travel and overland blog providing step-by-step campervan conversion blueprints, mobile Starlink Wi-Fi guides, and off-grid recipes.',
    fullDescription: 'Practical lifestyle and alternative travel platform designed for camper builders and overland nomads. Features step-by-step van build blueprints, off-grid power setup walkthroughs, and campsite directories.',
    technologies: ['WordPress', 'PHP', 'SEO', 'HTML5', 'UI/UX Design'],
    features: [
      'Van conversion blueprint layouts and equipment guides',
      'Mobile connectivity setup tutorials (Wi-Fi, Starlink, solar)',
      'High-resolution overland photo galleries and mobile-optimized reading'
    ],
    demo: 'https://roamboundlife.com/'
  },

  // 5. CIRCUIT & SOLDER
  {
    id: 5,
    title: 'Circuit & Solder',
    category: 'WordPress',
    deliverable: 'Maker Hub & Robotics Hardware Guide Portal',
    shortDescription: 'Hardware maker project hub focusing on Raspberry Pi, Arduino build guides, beginner soldering tutorials, and 3D-printed enclosure reviews.',
    fullDescription: 'Step-by-step project directory built for electronics hobbyists, engineering students, and makers. Features detailed wiring schematics, micro-robotics walkthroughs, and 3D printing reviews.',
    technologies: ['WordPress', 'Technical Documentation', 'SEO', 'CSS3'],
    features: [
      'Step-by-step hardware project schematics and build guides',
      'Microcontroller build directories for Arduino and Raspberry Pi',
      'Clean typography structured for technical instructions'
    ],
    demo: 'https://circuitandsolder.com/'
  },

  // 6. VAULTGUARD PRIVACY
  {
    id: 6,
    title: 'VaultGuard Privacy',
    category: 'WordPress',
    deliverable: 'Consumer Cybersecurity Watchdog & Privacy Directory',
    shortDescription: 'Independent digital security platform publishing unbiased VPN evaluations, encrypted cloud guides, data breach removal protocols, and OS privacy setups.',
    fullDescription: 'Consumer-focused digital security watchdog site providing actionable data protection walkthroughs, independent VPN performance benchmarks, and router encryption tutorials.',
    technologies: ['WordPress', 'Cybersecurity', 'SEO', 'Affiliate Integration', 'PHP'],
    features: [
      'Independent security comparison matrices and software benchmarks',
      'Step-by-step encryption and OS privacy hardening guides',
      'Conversion-optimized layout with clear callouts and trust signals'
    ],
    demo: 'https://vaultguardprivacy.com/'
  },

  // 7. ECONEST DESIGN
  {
    id: 7,
    title: 'EcoNest Design',
    category: 'WordPress',
    deliverable: 'Passivhaus Architecture & Sustainable Building Portal',
    shortDescription: 'Architectural showcase spotlighting timber-frame construction, passive solar design principles, eco-friendly insulation, and non-toxic interior finishes.',
    fullDescription: 'Sustainable architecture portal built for custom home builders and green renovators. Features Passivhaus energy-efficiency principles, timber-frame engineering guides, and eco-materials reviews.',
    technologies: ['WordPress', 'Elementor', 'Architectural UI', 'SEO'],
    features: [
      'Architectural project showcases with clean whitespace',
      'Technical breakdowns of Passivhaus insulation and solar design',
      'Lead capture for sustainable architectural consultations'
    ],
    demo: 'https://econestdesign.com/'
  },

  // 8. GREEN MOTOR WORKS
  {
    id: 8,
    title: 'Green Motor Works',
    category: 'WordPress',
    deliverable: 'Classic Car EV Conversion & Retrofit Engineering Hub',
    shortDescription: 'Specialized automotive engineering publication with step-by-step guides for swapping internal combustion engines with electric drivetrains.',
    fullDescription: 'Automotive engineering resource site dedicated to EV conversions for classic cars. Covers electric crate motor benchmarks, battery placement safety tutorials, and custom fabrication showcases.',
    technologies: ['WordPress', 'PHP', 'Automotive SEO', 'Responsive Design'],
    features: [
      'Step-by-step electric motor conversion build logs',
      'Battery safety protocols and wiring schematics',
      'Classic vehicle retrofit showcases with detailed specs'
    ],
    demo: 'http://greenmotorworks.com/'
  },

  // 9. QUIET TREKKER
  {
    id: 9,
    title: 'Quiet Trekker',
    category: 'WordPress',
    deliverable: 'Wilderness Backcountry Guide & Low-Impact Travel Portal',
    shortDescription: 'Photo-rich wilderness travel guide highlighting Leave-No-Trace protocols, off-season backcountry itineraries, and sustainable hiking gear.',
    fullDescription: 'Eco-tourism and backcountry exploration portal featuring Leave-No-Trace camping protocols, multi-day hiking itineraries, gear durability tests, and eco-retreat profiles.',
    technologies: ['WordPress', 'Mobile Optimization', 'SEO', 'Image Compression'],
    features: [
      'Visual trail guides with elevation and packing checklists',
      'Leave-No-Trace ethical camping and backcountry safety guidelines',
      'Fast-loading visual galleries optimized for outdoor readers'
    ],
    demo: 'https://quiettrekker.com/'
  },

  // 10. CIVIC TENANT RIGHTS
  {
    id: 10,
    title: 'Civic Tenant Rights',
    category: 'WordPress',
    deliverable: 'Public Tenant Advocacy Portal & Legal Dispute Template Engine',
    shortDescription: 'Accessible legal resource publishing plain-English tenant rights summaries, deposit dispute templates, and repair request protocols.',
    fullDescription: 'Public legal guidance portal designed to make housing law accessible. Features tenancy agreement breakdowns, downloadable formal dispute letters, and mold/repair protocol guides.',
    technologies: ['WordPress', 'Accessible UX', 'Document Templates', 'SEO'],
    features: [
      'Downloadable formal dispute letter templates for deposit recovery',
      'Plain-English housing law summaries and notice period calculators',
      'High-contrast accessible reading typography for all devices'
    ],
    demo: 'https://civictenantrights.com/'
  },

  // 11. SOLAREDGE GRID
  {
    id: 11,
    title: 'SolarEdge Grid',
    category: 'WordPress',
    deliverable: 'Off-Grid Solar Energy Hub & Battery Storage Calculators',
    shortDescription: 'Clean-energy resource focusing on off-grid inverter sizing calculators, LiFePO4 battery storage reviews, and solar rebate walkthroughs.',
    fullDescription: 'Technical solar power knowledgebase designed for off-grid builders and rural homeowners. Features inverter sizing formulas, battery storage capacity reviews, and solar installation walkthroughs.',
    technologies: ['WordPress', 'JavaScript Calculators', 'PHP', 'SEO'],
    features: [
      'Off-grid power requirement formulas and inverter sizing calculators',
      'Lithium iron phosphate (LiFePO4) battery comparison matrices',
      'Solar government rebate and incentive walkthrough guides'
    ],
    demo: 'https://solaredgegrid.com/'
  },

  // 12. NOMAD LEDGE TAX
  {
    id: 12,
    title: 'Nomad Ledge Tax',
    category: 'WordPress',
    deliverable: 'Cross-Border Expat Tax Compliance & Wealth Advisory Hub',
    shortDescription: 'Compliance-focused tax site publishing guides on foreign earned income exclusions, dual-tax treaties, and digital nomad residency programs.',
    fullDescription: 'International tax and legal compliance portal built for digital nomads, remote executives, and offshore wealth managers. Covers residency requirements, tax treaty rules, and bank setup guides.',
    technologies: ['WordPress', 'Financial SEO', 'PHP', 'Responsive UI'],
    features: [
      'Dual-taxation treaty breakdowns and foreign earned income guides',
      'Country-by-country digital nomad visa requirement matrices',
      'International banking and legal setup tutorials'
    ],
    demo: 'https://nomadledgetax.com/'
  },

  // 13. ELLIOT GAISER
  {
    id: 13,
    title: 'Elliot Gaiser Platform',
    category: 'WordPress',
    deliverable: 'Executive Profile, Thought Leadership & Portfolio Platform',
    shortDescription: 'Personal branding, publication portfolio, and executive profile website built with clean layout hierarchy and performance-focused typography.',
    fullDescription: 'Custom personal branding web experience featuring publication showcases, executive career highlights, and responsive editorial layout.',
    technologies: ['WordPress', 'Personal Branding', 'Responsive Layout', 'SEO'],
    features: [
      'Executive biography and career milestone timeline',
      'Curated archive of published legal and policy writing',
      'Minimalist typography and fast asset delivery'
    ],
    demo: 'https://elliotgaiser.com/'
  },

  // 14. VAIBET BRAZIL
  {
    id: 14,
    title: 'VaiBet Brazil',
    category: 'WordPress',
    deliverable: 'Localized iGaming & Sports Entertainment Portal',
    shortDescription: 'High-traffic sports entertainment and gaming website configured for localized audience engagement in Brazil.',
    fullDescription: 'High-speed sports and entertainment platform styled for high-volume traffic. Features dynamic category layouts, responsive mobile navigation, and optimized caching.',
    technologies: ['WordPress', 'Dynamic Content', 'Mobile UI', 'Performance Optimization'],
    features: [
      'Mobile-first layout optimized for low-latency smartphone access',
      'Dynamic category navigation for live fixtures and odds review',
      'Performance caching and asset minification'
    ],
    demo: 'https://vaibet-br.com/'
  },

  // 15. 58BET REWARDS
  {
    id: 15,
    title: '58Bet Rewards Portal',
    category: 'WordPress',
    deliverable: 'Promotional Landing Hub & Campaign Portal',
    shortDescription: 'Conversion-focused promotional gaming platform featuring interactive incentive tiers and promotional offer showcases.',
    fullDescription: 'Responsive campaign portal engineered for high user conversion. Features modular promotional banners, streamlined user onboarding points, and localized landing pages.',
    technologies: ['WordPress', 'Conversion Optimization', 'Landing Pages', 'CSS3'],
    features: [
      'High-converting landing page structure with fast CTA paths',
      'Campaign incentive tiers and responsive bonus displays',
      'Clean asset delivery with zero script bottlenecks'
    ],
    demo: 'https://58bet-bouns.com/'
  },

  // 16. PIA BUILT HOMES
  {
    id: 16,
    title: 'Pia Built Homes',
    category: 'WordPress',
    deliverable: 'Custom Luxury Home Builder & Duplex Portfolio',
    shortDescription: 'High-end custom home builder showcase in Sydney specializing in luxury residences, consultation workflows, and localized SEO.',
    fullDescription: 'End-to-end luxury builder website for a Sydney-based construction firm. Includes interactive consultation inquiry flows, project galleries with accelerated image compression, and localized SEO schema.',
    technologies: ['WordPress', 'PHP', 'HTML5', 'CSS3', 'SEO'],
    features: [
      'Custom consultation request workflows',
      'High-res image gallery with image optimization',
      'Sydney geotargeted SEO schema for builder keywords'
    ],
    demo: 'https://www.piabuilthomes.com.au/'
  },

  {
    id: 28,
    title: 'The Income Foundry',
    category: 'WordPress',
    deliverable: 'Creator Economy & Entrepreneurial Monetization Toolkit',
    shortDescription: 'Entrepreneurial resource hub providing side hustle blueprints, digital product launch guides, and creator monetization case studies[cite: 5].',
    fullDescription: 'Designed and deployed an entrepreneurial toolkit platform built with WordPress[cite: 5]. Focuses on actionable digital monetization strategies, digital product frameworks (e-books, templates, newsletters), freelance platform evaluations, and case studies of creator businesses[cite: 5].',
    technologies: ['WordPress', 'SEO', 'Content Strategy', 'PHP', 'HTML5', 'CSS3'],
    features: [
      'Step-by-step guides for digital product launch workflows[cite: 5]',
      'Monetization review directories and freelance platform comparisons[cite: 5]',
      'Responsive editorial reading layout with conversion-focused lead capture'
    ],
    demo: 'https://theincomefoundry.com/'
  },

  // --- Overdrive Pulse ---
  {
    id: 29,
    title: 'Overdrive Pulse',
    category: 'WordPress',
    deliverable: 'Motorsport Business & Racing Culture Publication',
    shortDescription: 'Motorsport media publication focusing on the business of racing, driver contract analytics, team sponsorship dynamics, and rising talent[cite: 5].',
    fullDescription: 'A specialized digital motorsport journalism platform built with WordPress[cite: 5]. Delivers in-depth coverage of racing corporate politics, commercial sponsorships, driver market movements, and grassroots karting profiles[cite: 5].',
    technologies: ['WordPress', 'Elementor', 'SEO', 'Mobile Optimization', 'PHP'],
    features: [
      'Dynamic sports editorial layout with modular news categories[cite: 5]',
      'Driver contract updates and team sponsorship profile showcases[cite: 5]',
      'High-speed mobile reading experience with optimized asset delivery'
    ],
    demo: 'https://overdrivepulse.com/'
  },

  // --- Vista and Voyage ---
  {
    id: 30,
    title: 'Vista & Voyage',
    category: 'WordPress',
    deliverable: 'Luxury Tourism & Boutique Eco-Resort Magazine',
    shortDescription: 'High-end editorial travel magazine spotlighting boutique eco-resorts, premium culinary destinations, and curated slow-travel experiences[cite: 5].',
    fullDescription: 'Designed and built a magazine-style WordPress travel portal with visual-first storytelling[cite: 5]. Highlights boutique eco-lodges, fine-dining destination guides, premium flight optimization strategies, and curated slow-travel itineraries[cite: 5].',
    technologies: ['WordPress', 'UI/UX Design', 'Image Compression', 'SEO', 'CSS3'],
    features: [
      'Editorial luxury magazine layout with immersive typography[cite: 5]',
      'Boutique eco-resort and culinary destination review directories[cite: 5]',
      'Accelerated media loading and responsive photo-rich galleries'
    ],
    demo: 'https://vistaandvoyage.com/'
  },

  // --- Apex Trackside ---
  {
    id: 31,
    title: 'Apex Trackside',
    category: 'WordPress',
    deliverable: 'Grassroots Motorsport & Trackside Journalism Hub',
    shortDescription: 'Dedicated motorsport journalism platform delivering race day dispatches, paddock insights, and authentic grassroots track culture[cite: 5].',
    fullDescription: 'A high-impact WordPress publication engineered for authentic motorsport culture and trackside coverage[cite: 5]. Built for rapid news publishing, high-volume paddock photography, and responsive reader engagement.',
    technologies: ['WordPress', 'SEO', 'Responsive Design', 'PHP', 'HTML5'],
    features: [
      'Trackside reporting and event dispatch publishing layout[cite: 5]',
      'High-contrast racing aesthetic optimized for mobile devices',
      'Fast-loading photo galleries and live race commentary structure'
    ],
    demo: 'https://apextrackside.com/'
  },

  // --- The Thread & Lapel ---
  {
    id: 32,
    title: 'The Thread & Lapel',
    category: 'WordPress',
    deliverable: 'Bespoke Tailoring & Classic Menswear Sartorial Journal',
    shortDescription: 'Sartorial style guide and classic menswear journal covering bespoke tailoring traditions, suit fabric selection, and formal dress codes[cite: 5].',
    fullDescription: 'An elegant sartorial digital publication celebrating Savile Row craftsmanship and classic British menswear[cite: 5]. Features comprehensive suit fabric guides, formal event dress codes, and Goodyear-welt footwear maintenance walkthroughs[cite: 5].',
    technologies: ['WordPress', 'Editorial Layout', 'SEO', 'CSS3', 'Typography'],
    features: [
      'Refined editorial styling with classic British sartorial typography[cite: 5]',
      'Suit fabric selection matrices and formal dress code guides[cite: 5]',
      'Goodyear-welt footwear maintenance and wedding attire planning resources[cite: 5]'
    ],
    demo: 'https://thethreadandlapel.com/'
  },

  {
    id: 28,
    title: 'The Income Foundry',
    category: 'WordPress',
    deliverable: 'Creator Economy & Entrepreneurial Monetization Toolkit',
    shortDescription: 'Entrepreneurial resource hub providing side hustle blueprints, digital product launch guides, and creator monetization case studies[cite: 5].',
    fullDescription: 'Designed and deployed an entrepreneurial toolkit platform built with WordPress[cite: 5]. Focuses on actionable digital monetization strategies, digital product frameworks (e-books, templates, newsletters), freelance platform evaluations, and case studies of creator businesses[cite: 5].',
    technologies: ['WordPress', 'SEO', 'Content Strategy', 'PHP', 'HTML5', 'CSS3'],
    features: [
      'Step-by-step guides for digital product launch workflows[cite: 5]',
      'Monetization review directories and freelance platform comparisons[cite: 5]',
      'Responsive editorial reading layout with conversion-focused lead capture'
    ],
    demo: 'https://theincomefoundry.com/'
  },

  // --- Overdrive Pulse ---
  {
    id: 29,
    title: 'Overdrive Pulse',
    category: 'WordPress',
    deliverable: 'Motorsport Business & Racing Culture Publication',
    shortDescription: 'Motorsport media publication focusing on the business of racing, driver contract analytics, team sponsorship dynamics, and rising talent[cite: 5].',
    fullDescription: 'A specialized digital motorsport journalism platform built with WordPress[cite: 5]. Delivers in-depth coverage of racing corporate politics, commercial sponsorships, driver market movements, and grassroots karting profiles[cite: 5].',
    technologies: ['WordPress', 'Elementor', 'SEO', 'Mobile Optimization', 'PHP'],
    features: [
      'Dynamic sports editorial layout with modular news categories[cite: 5]',
      'Driver contract updates and team sponsorship profile showcases[cite: 5]',
      'High-speed mobile reading experience with optimized asset delivery'
    ],
    demo: 'https://overdrivepulse.com/'
  },

  // --- Vista and Voyage ---
  {
    id: 30,
    title: 'Vista & Voyage',
    category: 'WordPress',
    deliverable: 'Luxury Tourism & Boutique Eco-Resort Magazine',
    shortDescription: 'High-end editorial travel magazine spotlighting boutique eco-resorts, premium culinary destinations, and curated slow-travel experiences[cite: 5].',
    fullDescription: 'Designed and built a magazine-style WordPress travel portal with visual-first storytelling[cite: 5]. Highlights boutique eco-lodges, fine-dining destination guides, premium flight optimization strategies, and curated slow-travel itineraries[cite: 5].',
    technologies: ['WordPress', 'UI/UX Design', 'Image Compression', 'SEO', 'CSS3'],
    features: [
      'Editorial luxury magazine layout with immersive typography[cite: 5]',
      'Boutique eco-resort and culinary destination review directories[cite: 5]',
      'Accelerated media loading and responsive photo-rich galleries'
    ],
    demo: 'https://vistaandvoyage.com/'
  },

  // --- Apex Trackside ---
  {
    id: 31,
    title: 'Apex Trackside',
    category: 'WordPress',
    deliverable: 'Grassroots Motorsport & Trackside Journalism Hub',
    shortDescription: 'Dedicated motorsport journalism platform delivering race day dispatches, paddock insights, and authentic grassroots track culture[cite: 5].',
    fullDescription: 'A high-impact WordPress publication engineered for authentic motorsport culture and trackside coverage[cite: 5]. Built for rapid news publishing, high-volume paddock photography, and responsive reader engagement.',
    technologies: ['WordPress', 'SEO', 'Responsive Design', 'PHP', 'HTML5'],
    features: [
      'Trackside reporting and event dispatch publishing layout[cite: 5]',
      'High-contrast racing aesthetic optimized for mobile devices',
      'Fast-loading photo galleries and live race commentary structure'
    ],
    demo: 'https://apextrackside.com/'
  },

  // --- The Thread & Lapel ---
  {
    id: 32,
    title: 'The Thread & Lapel',
    category: 'WordPress',
    deliverable: 'Bespoke Tailoring & Classic Menswear Sartorial Journal',
    shortDescription: 'Sartorial style guide and classic menswear journal covering bespoke tailoring traditions, suit fabric selection, and formal dress codes[cite: 5].',
    fullDescription: 'An elegant sartorial digital publication celebrating Savile Row craftsmanship and classic British menswear[cite: 5]. Features comprehensive suit fabric guides, formal event dress codes, and Goodyear-welt footwear maintenance walkthroughs[cite: 5].',
    technologies: ['WordPress', 'Editorial Layout', 'SEO', 'CSS3', 'Typography'],
    features: [
      'Refined editorial styling with classic British sartorial typography[cite: 5]',
      'Suit fabric selection matrices and formal dress code guides[cite: 5]',
      'Goodyear-welt footwear maintenance and wedding attire planning resources[cite: 5]'
    ],
    demo: 'https://thethreadandlapel.com/'
  },

  // 17. OD INTERNATIONAL CORPORATE
  {
    id: 17,
    title: 'OD International Corporate Portal',
    category: 'WordPress',
    deliverable: 'Corporate Brand Hub, Blog & Mobile Prototype',
    shortDescription: 'Modern corporate web platform featuring structured blog publishing, SEO architecture, and mobile prototype integration.',
    fullDescription: 'Developed a corporate digital presence utilizing WordPress and Framer with localized SEO enhancements resulting in a 40% organic boost, along with companion Flutter prototypes.',
    technologies: ['WordPress', 'Framer', 'Flutter', 'JavaScript'],
    features: [
      'High-conversion corporate theme styling',
      'Automated data intelligence scripts for market tracking',
      'Dynamic service and blog publishing system'
    ],
    demo: 'https://www.odinternational.co.za/'
  },

  // 18. CLEANSERV SOUTH AFRICA
  {
    id: 18,
    title: 'CleanServ South Africa',
    category: 'WordPress',
    deliverable: 'Commercial & Domestic Cleaning Quote Engine',
    shortDescription: 'Johannesburg-wide cleaning services platform engineered with conversion-focused booking workflows and customer trust proof badges.',
    fullDescription: 'Constructed an end-to-end service website featuring instant quote request funnels, categorized commercial/domestic tiers, and local SEO structure across Johannesburg.',
    technologies: ['WordPress', 'Elementor', 'PHP', 'JavaScript'],
    features: [
      'Multi-tier quote calculators for commercial and residential sectors',
      'Localized search schema across Johannesburg service suburbs',
      'Mobile-first response speed and lead inquiry routing'
    ],
    demo: 'https://cleanserv.co.za/'
  },

  // 19. INTERNAL TASK MANAGEMENT SYSTEM
  {
    id: 19,
    title: 'Internal Task Management System',
    category: 'Web Apps',
    deliverable: 'Custom Role-Based Ticket & Task Dashboard',
    shortDescription: 'High-speed administrative task tracking tool engineered with PHP, vanilla JavaScript, and relational MySQL schemas.',
    fullDescription: 'Internal productivity tool managing user roles, task states (To Do, In Progress, Complete), and staff queue assignments with clean query architecture.',
    technologies: ['PHP', 'MySQL', 'JavaScript', 'CSS3'],
    features: [
      'Role-based authentication (Admin vs Team Member)',
      'Real-time task state transitions and deadline trackers',
      'Indexed relational MySQL database schema'
    ],
    github: 'https://github.com/Lindat25/project-management',
    demo: ''
  },

  // 20. THEADCO CEDAR SHOWCASE
  {
    id: 20,
    title: 'TheAdCo Cedar Showcase',
    category: 'WordPress',
    deliverable: 'Architectural Project Gallery & Client Inquiry Form',
    shortDescription: 'Luxury home construction portfolio with architectural galleries, modern service blocks, and tailored inquiry funnels.',
    fullDescription: 'A luxury digital showcase presenting custom construction portfolios with minimalist aesthetics and client enquiry forms.',
    technologies: ['WordPress', 'Elementor', 'HTML5', 'CSS3'],
    features: [
      'Minimalist luxury aesthetic highlighting architectural photos',
      'Categorized portfolio gallery with responsive project viewports',
      'Interactive inquiry and contact forms'
    ],
    demo: 'https://demo4.theadco.com.au/'
  },

  // 21. MAZVITA TRAVEL
  {
    id: 21,
    title: 'Mazvita Travel & Boat Charters',
    category: 'WordPress',
    deliverable: 'Safari & Boat Cruise Booking Portal',
    shortDescription: 'Experience-driven tourism platform built for Lake Kariba tours with direct WhatsApp bookings and service packages.',
    fullDescription: 'Experience-driven tourism platform built for Lake Kariba tours with direct WhatsApp bookings and service packages.',
    technologies: ['WordPress', 'Elementor', 'JavaScript'],
    features: [
      'Structured catalog for boat charters and safari excursions',
      'Direct WhatsApp and email booking lead capture',
      'Visual image galleries highlighting Lake Kariba excursions'
    ],
    demo: 'https://mazvitatravelandtours.co.zw'
  },

  // 22. ESPORTS LEAGUE TIPS
  {
    id: 22,
    title: 'Esports League Tips',
    category: 'WordPress',
    deliverable: 'High-Traffic Strategy & Media Hub',
    shortDescription: 'Content-driven gaming publication with structured taxonomies, responsive blog feeds, and SEO hierarchy.',
    fullDescription: 'Content-driven gaming publication with structured taxonomies, responsive blog feeds, and SEO hierarchy.',
    technologies: ['WordPress', 'Elementor', 'CSS3'],
    features: [
      'Multi-category taxonomy for tournament insights and game guides',
      'Dynamic post archive with responsive reading typography',
      'SEO-friendly structure with quick-navigation menus'
    ],
    demo: 'https://esportsleaguetips.com/'
  },

  // 23. WINGS OF HOPE NGO
  {
    id: 23,
    title: 'Wings of Hope NGO',
    category: 'WordPress',
    deliverable: 'Community Aid & Donation Platform',
    shortDescription: 'Accessible community non-profit website supporting cancer patients and meal drives across South Africa.',
    fullDescription: 'Accessible community non-profit website supporting cancer patients and meal drives across South Africa.',
    technologies: ['Framer', 'WordPress', 'HTML5'],
    features: [
      'High-readability layout designed for accessible donor engagement',
      'Community impact reporting and transparent outreach modules',
      'Integrated donation touchpoints and contact forms'
    ],
    demo: 'https://wings-of-hope.co.za'
  },

  // 24. LIVING BLESSINGS SCHOOL
  {
    id: 24,
    title: 'Living Blessings School Portal',
    category: 'Web Apps',
    deliverable: 'Multi-Page Admissions & Academic Portal',
    shortDescription: 'Educational web platform providing tuition checklists, enrollment guides, and student activity galleries.',
    fullDescription: 'Educational web platform providing tuition checklists, enrollment guides, and student activity galleries.',
    technologies: ['HTML5', 'CSS3', 'JavaScript', 'Vercel'],
    features: [
      'Clean multi-page routing (Programs, Admissions, Events, Contact)',
      'Admissions checklist and downloadable enrollment requirements',
      'Zero-lag static deployment hosted on Vercel'
    ],
    demo: 'https://living-blessings-p9re.vercel.app/'
  },

  // 25. TASKFLOW MOBILE
  {
    id: 25,
    title: 'TaskFlow Mobile Application',
    category: 'Mobile',
    deliverable: 'Cross-Platform Mobile Task Manager',
    shortDescription: 'Cross-platform productivity app built in Flutter with real-time Firebase sync and offline SQLite persistence.',
    fullDescription: 'Cross-platform productivity app built in Flutter with real-time Firebase sync and offline SQLite persistence.',
    technologies: ['Flutter', 'Firebase', 'SQLite'],
    features: [
      'Cross-platform codebase running smoothly on Android & iOS',
      'Offline-first synchronization with local SQLite database',
      'User authentication and session state with Firebase Auth'
    ],
    demo: ''
  },

  // 26. SUWANI PLANT HIRE
  {
    id: 26,
    title: 'Suwani Fleet & Equipment Catalog',
    category: 'WordPress',
    deliverable: 'Commercial Plant Hire & Equipment Spec Engine',
    shortDescription: 'Heavy equipment hiring portal featuring multi-category machinery catalogs, quote request endpoints, and server load optimization.',
    fullDescription: 'Heavy equipment hiring portal featuring multi-category machinery catalogs, quote request endpoints, and server load optimization.',
    technologies: ['WordPress', 'PHP', 'Server Optimization'],
    features: [
      'Machinery fleet specifications and capacity listings',
      'Inquiry endpoints for commercial hire contracts',
      'Server-side asset optimization and speed tuning'
    ],
    demo: ''
  },

  // 27. DEVELOPER PORTFOLIO
  {
    id: 27,
    title: 'Developer Portfolio Dashboard',
    category: 'Web Apps',
    deliverable: 'Vue 3 Single Page Application Architecture',
    shortDescription: 'Custom personal developer portfolio constructed with Vue 3, featuring theme variables and modal case studies.',
    fullDescription: 'Custom personal developer portfolio constructed with Vue 3, featuring theme variables and modal case studies.',
    technologies: ['Vue.js', 'Vite', 'Modern CSS'],
    features: [
      'Unified midnight-violet visual system and modular structure',
      'Zero-dependency vector icons and smooth page transitions',
      'Responsive split sidebar and mobile navigation'
    ],
    demo: 'https://lindatakuva.dev'
  }
])

// Filtering
const filteredProjects = computed(() => {
  return projects.value.filter((project) => {
    const matchCategory =
      activeCategory.value === 'All' || project.category === activeCategory.value

    const q = searchQuery.value.toLowerCase().trim()
    const matchQuery =
      !q ||
      project.title.toLowerCase().includes(q) ||
      project.shortDescription.toLowerCase().includes(q) ||
      project.deliverable.toLowerCase().includes(q) ||
      project.technologies.some((t) => t.toLowerCase().includes(q)) ||
      (project.demo && project.demo.toLowerCase().includes(q))

    return matchCategory && matchQuery
  })
})

// Pagination
const totalPages = computed(() => Math.ceil(filteredProjects.value.length / itemsPerPage) || 1)
const paginatedProjects = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage
  return filteredProjects.value.slice(start, start + itemsPerPage)
})

const getCategoryCount = (cat) => {
  if (cat === 'All') return projects.value.length
  return projects.value.filter((p) => p.category === cat).length
}

const selectCategory = (cat) => {
  activeCategory.value = cat
  currentPage.value = 1
}

const resetFilters = () => {
  activeCategory.value = 'All'
  searchQuery.value = ''
  currentPage.value = 1
}

watch(searchQuery, () => {
  currentPage.value = 1
})

const getDisplayDomain = (url) => {
  if (!url) return ''
  return url.replace(/^https?:\/\//, '').replace(/\/$/, '')
}

const formatUrl = (url) => (url && url.startsWith('http') ? url : `https://${url}`)

const openModal = (p) => {
  selectedProject.value = p
  document.body.style.overflow = 'hidden'
  window.addEventListener('keydown', handleEsc)
}

const closeModal = () => {
  selectedProject.value = null
  document.body.style.overflow = ''
  window.removeEventListener('keydown', handleEsc)
}

const handleEsc = (e) => {
  if (e.key === 'Escape') closeModal()
}

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleEsc)
  document.body.style.overflow = ''
})
</script>

<style scoped>
/* ==========================================================
   PAGE CANVAS & EXPANDED 1320px CONTAINER
   ========================================================== */
.projects-page {
  position: relative;
  min-height: 100vh;
  width: 100%;
  background-color: #fafbfc;
  color: #0f172a;
  padding: 3.5rem clamp(1.5rem, 4vw, 4rem) 6rem;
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
  width: 1000px;
  height: 500px;
  background: radial-gradient(circle, rgba(124, 58, 237, 0.08) 0%, rgba(99, 102, 241, 0.03) 50%, transparent 70%);
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
}

.projects-container {
  position: relative;
  z-index: 1;
  max-width: 1320px;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 2.2rem;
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
  border-radius: 999px;
  background: rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(99, 102, 241, 0.2);
  font-size: 0.8rem;
  font-weight: 600;
  color: #4f46e5;
  letter-spacing: 0.04em;
  margin-bottom: 1.1rem;
}

.badge-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #4f46e5;
}

.header-title {
  font-size: clamp(2.2rem, 4vw, 3.2rem);
  font-weight: 800;
  letter-spacing: -0.03em;
  color: #0f172a;
  margin: 0 0 0.8rem;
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
  max-width: 680px;
  line-height: 1.6;
  margin: 0;
}

/* ==========================================================
   TOOLBAR (FILTERS + SEARCH)
   ========================================================== */
.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  padding: 0.8rem 1.2rem;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.02);
}

.filter-pills {
  display: flex;
  gap: 0.45rem;
  flex-wrap: wrap;
}

.pill-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.45rem 0.95rem;
  border-radius: 999px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  color: #64748b;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
}

.pill-btn:hover {
  color: #4f46e5;
  border-color: rgba(99, 102, 241, 0.35);
}

.pill-btn.active {
  background: #0f172a;
  color: #ffffff;
  border-color: #0f172a;
}

.pill-count {
  font-size: 0.68rem;
  padding: 0.1rem 0.45rem;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.06);
}

.pill-btn.active .pill-count {
  background: rgba(255, 255, 255, 0.22);
  color: #ffffff;
}

.search-input-wrap {
  position: relative;
  display: flex;
  align-items: center;
  min-width: 280px;
}

.search-input-wrap svg {
  position: absolute;
  left: 0.9rem;
  color: #94a3b8;
  pointer-events: none;
}

.search-input-wrap input {
  width: 100%;
  padding: 0.5rem 2rem 0.5rem 2.4rem;
  border: 1.5px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.84rem;
  color: #0f172a;
  background: #ffffff;
  transition: border-color 0.15s ease;
}

.search-input-wrap input:focus {
  outline: none;
  border-color: #6366f1;
}

.clear-btn {
  position: absolute;
  right: 0.6rem;
  background: transparent;
  border: none;
  color: #94a3b8;
  font-size: 1.1rem;
  cursor: pointer;
}

/* ==========================================================
   UNIFIED RESPONSIVE PROJECT GRID (3-Columns)
   ========================================================== */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(360px, 1fr));
  gap: 1.5rem;
}

.project-tile {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  padding: 1.6rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  box-shadow: 0 4px 14px rgba(15, 23, 42, 0.02);
  cursor: pointer;
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.project-tile:hover {
  transform: translateY(-3px);
  border-color: rgba(99, 102, 241, 0.35);
  box-shadow: 0 14px 28px rgba(79, 70, 229, 0.07);
}

.tile-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.8rem;
}

.client-brand {
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.brand-avatar {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: radial-gradient(100% 120% at 50% 0%, #1e153b 0%, #0e0a1b 100%);
  border: 1px solid rgba(139, 92, 246, 0.25);
  color: #ede9fe;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.client-titles {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.client-name {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.01em;
}

.client-domain {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.74rem;
  color: #64748b;
  font-family: ui-monospace, monospace;
}

.client-domain.internal {
  font-family: inherit;
  font-style: italic;
  color: #94a3b8;
}

.status-indicator {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #10b981;
}

.category-badge {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 0.2rem 0.55rem;
  border-radius: 6px;
  background: #f1f5f9;
  color: #475569;
  flex-shrink: 0;
}

.tile-description {
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.6;
  color: #475569;
  flex: 1;
}

/* Deliverable Box */
.deliverable-highlight {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  background: #f8fafc;
  border: 1px solid #f1f5f9;
  padding: 0.65rem 0.85rem;
  border-radius: 8px;
}

.del-label {
  font-size: 0.68rem;
  text-transform: uppercase;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: #94a3b8;
}

.del-val {
  font-size: 0.84rem;
  font-weight: 600;
  color: #1e293b;
}

/* Tile Footer */
.tile-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.8rem;
  padding-top: 0.8rem;
  border-top: 1px solid #f1f5f9;
}

.tech-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem;
}

.tech-chip {
  font-size: 0.72rem;
  padding: 0.15rem 0.45rem;
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  border-radius: 4px;
  color: #334155;
  font-weight: 500;
}

.tech-more {
  font-size: 0.72rem;
  color: #7c3aed;
  font-weight: 700;
}

.action-buttons {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  flex-shrink: 0;
}

.btn-live {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.45rem 0.85rem;
  border-radius: 6px;
  background: #0f172a;
  color: #ffffff;
  text-decoration: none;
  font-size: 0.78rem;
  font-weight: 600;
  transition: background 0.15s ease;
}

.btn-live:hover {
  background: #4f46e5;
}

.btn-details {
  padding: 0.45rem 0.75rem;
  border-radius: 6px;
  border: 1px solid #e2e8f0;
  background: #ffffff;
  color: #475569;
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
}

.btn-details:hover {
  background: #f8fafc;
  border-color: #cbd5e1;
}

/* ==========================================================
   PAGINATION CONTROLS
   ========================================================== */
.pagination-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 0.6rem;
  margin-top: 1.5rem;
}

.page-btn {
  padding: 0.5rem 1rem;
  border-radius: 6px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  font-size: 0.84rem;
  font-weight: 600;
  color: #334155;
  cursor: pointer;
}

.page-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.page-numbers {
  display: flex;
  gap: 0.35rem;
}

.page-number {
  width: 34px;
  height: 34px;
  border-radius: 6px;
  border: 1px solid #e2e8f0;
  background: #ffffff;
  color: #475569;
  font-size: 0.84rem;
  font-weight: 600;
  cursor: pointer;
}

.page-number.active {
  background: #0f172a;
  border-color: #0f172a;
  color: #ffffff;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  background: #ffffff;
  border: 1px dashed #cbd5e1;
  border-radius: 14px;
  color: #64748b;
}

.btn-reset {
  margin-top: 0.8rem;
  padding: 0.5rem 1.1rem;
  border-radius: 6px;
  border: none;
  background: #4f46e5;
  color: #ffffff;
  font-weight: 600;
  cursor: pointer;
}

/* ==========================================================
   MODAL
   ========================================================== */
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.7);
  backdrop-filter: blur(4px);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem;
}

.modal-dialog {
  width: 100%;
  max-width: 680px;
  max-height: 85vh;
  background: #ffffff;
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.25);
}

.modal-header {
  padding: 1.3rem 1.6rem;
  background: #ffffff;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.modal-badge {
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 600;
  color: #7c3aed;
  display: block;
  margin-bottom: 0.25rem;
}

.modal-title {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.modal-close-btn {
  background: transparent;
  border: none;
  font-size: 1.6rem;
  color: #94a3b8;
  cursor: pointer;
  line-height: 1;
}

.modal-close-btn:hover {
  color: #0f172a;
}

.modal-body-scroll {
  padding: 1.6rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.modal-cta-row {
  display: flex;
  gap: 0.6rem;
  flex-wrap: wrap;
}

.btn-modal {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.55rem 1.1rem;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 500;
  text-decoration: none;
}

.btn-modal.primary {
  background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
  color: #ffffff;
}

.btn-modal.secondary {
  background: #f8fafc;
  color: #0f172a;
  border: 1px solid #e2e8f0;
}

.modal-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.group-label {
  margin: 0;
  font-size: 0.76rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 600;
  color: #64748b;
}

.group-text {
  margin: 0;
  font-size: 0.92rem;
  line-height: 1.65;
  color: #334155;
}

.feature-checklist {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.feature-checklist li {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  font-size: 0.9rem;
  color: #334155;
}

.check-bullet {
  color: #7c3aed;
  font-weight: bold;
}

.modal-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

/* Modal Transitions */
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.2s ease;
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}

/* ==========================================================
   RESPONSIVENESS
   ========================================================== */
@media (max-width: 900px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 680px) {
  .projects-page {
    padding: 2.5rem 1.25rem 5rem;
  }
  .toolbar {
    flex-direction: column;
    align-items: stretch;
  }
  .search-input-wrap {
    width: 100%;
  }
}
</style>