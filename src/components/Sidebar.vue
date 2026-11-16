<template>
  <aside class="sidebar" :class="currentTheme">
    <!-- Profile Header -->
    <div class="profile-section">
      <div class="profile-avatar-wrap">
        <img :src="profileImage" alt="Linda Takuva" class="profile-avatar" />
        <span class="avatar-ring"></span>
      </div>
      <h2 class="profile-name">Linda Takuva</h2>
      <p class="profile-title">Web Developer / IT Support</p>

      <div class="status-badge" title="Open to new opportunities">
        <span class="status-ping"></span>
        <span class="status-dot"></span>
        <span class="status-text">Available for work</span>
      </div>
    </div>

    <!-- Navigation -->
    <nav class="navigation" aria-label="Main Navigation">
      <router-link
        v-for="item in navItems"
        :key="item.name"
        :to="item.path"
        class="nav-link"
        :class="{ active: route.path === item.path }"
        :aria-label="item.name"
      >
        <span class="nav-icon" v-html="item.iconSvg"></span>
        <span class="nav-label">{{ item.name }}</span>
        <!-- Chevron Right SVG -->
        <svg class="nav-arrow" viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="9 18 15 12 9 6"></polyline>
        </svg>
      </router-link>
    </nav>

    <!-- Social & CV Footer -->
    <div class="sidebar-footer">
      <div class="social-row">
        <!-- GitHub SVG -->
        <a 
          href="https://github.com/Lindat25" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="social-btn" 
          aria-label="GitHub Profile"
          title="GitHub"
        >
          <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor">
            <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/>
          </svg>
        </a>

        <!-- LinkedIn SVG -->
        <a 
          href="https://linkedin.com/in/linda-takuva-87b6442a9" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="social-btn" 
          aria-label="LinkedIn Profile"
          title="LinkedIn"
        >
          <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor">
            <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/>
          </svg>
        </a>
      </div>

      <div class="cv-actions">
        <!-- View CV Button -->
        <button class="cv-btn preview-btn" @click="openCV" aria-label="Preview CV">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
            <circle cx="12" cy="12" r="3"></circle>
          </svg>
          <span>View CV</span>
        </button>

        <!-- Download CV Button -->
        <a 
          class="cv-btn download-btn" 
          :href="cvUrl" 
          download="Linda_Takuva_CV.pdf" 
          aria-label="Download CV"
        >
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
            <polyline points="7 10 12 15 17 10"></polyline>
            <line x1="12" y1="15" x2="12" y2="3"></line>
          </svg>
          <span>Download</span>
        </a>
      </div>
    </div>
  </aside>

  <!-- CV Viewer Modal with Close X -->
  <teleport to="body">
    <transition name="modal-fade">
      <div
        v-if="showCvModal"
        class="cv-backdrop"
        @click.self="closeCV"
        role="dialog"
        aria-modal="true"
        aria-label="CV Viewer Modal"
      >
        <div class="cv-container">
          <header class="cv-modal-header">
            <div class="cv-modal-title">
              <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#4338ca" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                <polyline points="14 2 14 8 20 8"></polyline>
                <line x1="16" y1="13" x2="8" y2="13"></line>
                <line x1="16" y1="17" x2="8" y2="17"></line>
                <polyline points="10 9 9 9 8 9"></polyline>
              </svg>
              <span>Linda_Takuva_CV.pdf</span>
            </div>

            <!-- Prominent X Close Button -->
            <button class="modal-close-btn" @click="closeCV" aria-label="Close CV preview" title="Close (Esc)">
              <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <line x1="18" y1="6" x2="6" y2="18"></line>
                <line x1="6" y1="6" x2="18" y2="18"></line>
              </svg>
            </button>
          </header>

          <iframe :src="cvUrl" title="CV Document" frameborder="0"></iframe>
        </div>
      </div>
    </transition>
  </teleport>
</template>

<script setup>
import { ref, onBeforeUnmount } from 'vue'
import { useRoute } from 'vue-router'
import profileImage from '@/assets/images/profile.jpeg'

const route = useRoute()
const cvUrl = new URL('@/assets/cv/Linda_Takuva_CV.pdf', import.meta.url).href
const currentTheme = ref('theme-royal-violet')
const showCvModal = ref(false)

// All icons rendered with high-compatibility SVG strings
const navItems = [
  { 
    name: 'Home', 
    path: '/', 
    iconSvg: `<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path><polyline points="9 22 9 12 15 12 15 22"></polyline></svg>` 
  },
  { 
    name: 'About', 
    path: '/about', 
    iconSvg: `<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>` 
  },
  { 
    name: 'Projects', 
    path: '/projects', 
    iconSvg: `<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"></polyline><polyline points="8 6 2 12 8 18"></polyline></svg>` 
  },
  { 
    name: 'Skills', 
    path: '/skills', 
    iconSvg: `<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 2 7 12 12 22 7 12 2"></polygon><polyline points="2 17 12 22 22 17"></polyline><polyline points="2 12 12 17 22 12"></polyline></svg>` 
  },
  { 
    name: 'Experience', 
    path: '/experience', 
    iconSvg: `<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2" ry="2"></rect><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"></path></svg>` 
  },
  { 
    name: 'Certifications', 
    path: '/certifications', 
    iconSvg: `<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="7"></circle><polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"></polyline></svg>` 
  },
  { 
    name: 'Contact', 
    path: '/contact', 
    iconSvg: `<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"></line><polygon points="22 2 15 22 11 13 2 9 22 2"></polygon></svg>` 
  }
]

const handleEsc = (e) => {
  if (e.key === 'Escape') closeCV()
}

const openCV = () => {
  showCvModal.value = true
  document.body.style.overflow = 'hidden'
  window.addEventListener('keydown', handleEsc)
}

const closeCV = () => {
  showCvModal.value = false
  document.body.style.overflow = ''
  window.removeEventListener('keydown', handleEsc)
}

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleEsc)
  document.body.style.overflow = ''
})
</script>

<style scoped>
/* ==========================================================
   THEME VARIABLES
   ========================================================== */
.sidebar {
  --sb-bg: linear-gradient(165deg, #5b21b6 0%, #4338ca 50%, #312e81 100%);
  --sb-border: rgba(255, 255, 255, 0.12);
  --sb-text: #ffffff;
  --sb-text-muted: rgba(255, 255, 255, 0.72);
  --sb-hover: rgba(255, 255, 255, 0.08);
  --sb-active-bg: rgba(255, 255, 255, 0.18);
  --sb-active-border: rgba(255, 255, 255, 0.35);
  --sb-card-btn: rgba(255, 255, 255, 0.12);
  --sb-solid-btn-bg: #ffffff;
  --sb-solid-btn-text: #4338ca;
  --sb-glow: rgba(129, 140, 248, 0.25);
}

/* ==========================================================
   SIDEBAR LAYOUT
   ========================================================== */
.sidebar {
  position: fixed;
  left: 0;
  top: 0;
  width: 290px;
  height: 100vh;
  background: var(--sb-bg);
  border-right: 1px solid var(--sb-border);
  color: var(--sb-text);
  padding: 1.8rem 1.2rem 1.4rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 4px 0 24px rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(14px);
  z-index: 1000;
  box-sizing: border-box;
}

/* Profile Section */
.profile-section {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.profile-avatar-wrap {
  width: 96px;
  height: 96px;
  position: relative;
  margin-bottom: 0.8rem;
}

.profile-avatar {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid rgba(255, 255, 255, 0.85);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.25);
}

.avatar-ring {
  position: absolute;
  inset: -5px;
  border-radius: 50%;
  border: 2px dashed rgba(255, 255, 255, 0.3);
  animation: rotateRing 16s linear infinite;
}

@keyframes rotateRing {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.profile-name {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0;
  color: #fff;
}

.profile-title {
  font-size: 0.84rem;
  color: var(--sb-text-muted);
  margin: 0.25rem 0 0.7rem;
}

.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  background: rgba(16, 185, 129, 0.15);
  border: 1px solid rgba(16, 185, 129, 0.4);
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
  position: relative;
}

.status-dot {
  width: 7px;
  height: 7px;
  background: #10b981;
  border-radius: 50%;
}

.status-ping {
  position: absolute;
  left: 12px;
  width: 7px;
  height: 7px;
  background: #10b981;
  border-radius: 50%;
  animation: ping 1.8s cubic-bezier(0, 0, 0.2, 1) infinite;
}

@keyframes ping {
  75%, 100% {
    transform: scale(2.4);
    opacity: 0;
  }
}

.status-text {
  font-size: 0.74rem;
  font-weight: 600;
  color: #a7f3d0;
}

/* Navigation */
.navigation {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  margin: 1rem 0;
  overflow-y: auto;
}

.navigation::-webkit-scrollbar {
  width: 4px;
}
.navigation::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 4px;
}

.nav-link {
  display: flex;
  align-items: center;
  padding: 0.65rem 0.85rem;
  border-radius: 10px;
  color: var(--sb-text-muted);
  text-decoration: none;
  font-size: 0.92rem;
  font-weight: 500;
  transition: all 0.2s ease;
}

.nav-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 0.75rem;
  opacity: 0.8;
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.nav-label {
  flex: 1;
}

.nav-arrow {
  opacity: 0;
  transform: translateX(-4px);
  transition: all 0.2s ease;
}

.nav-link:hover {
  color: var(--sb-text);
  background: var(--sb-hover);
  transform: translateX(3px);
}
.nav-link:hover .nav-icon {
  opacity: 1;
  transform: scale(1.08);
}
.nav-link:hover .nav-arrow {
  opacity: 0.7;
  transform: translateX(0);
}

.nav-link.active {
  color: #ffffff;
  background: var(--sb-active-bg);
  border: 1px solid var(--sb-active-border);
  box-shadow: 0 4px 14px var(--sb-glow);
  font-weight: 600;
}
.nav-link.active .nav-icon {
  opacity: 1;
}
.nav-link.active .nav-arrow {
  opacity: 1;
  transform: translateX(0);
}

/* Footer Section */
.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  padding-top: 0.9rem;
  border-top: 1px solid var(--sb-border);
}

.social-row {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
}

.social-btn {
  width: 38px;
  height: 38px;
  border-radius: 9px;
  background: var(--sb-card-btn);
  border: 1px solid var(--sb-border);
  color: #ffffff;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  transition: all 0.2s ease;
}

.social-btn:hover {
  background: rgba(255, 255, 255, 0.24);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.cv-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.6rem;
}

.cv-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.45rem;
  padding: 0.65rem 0.6rem;
  border-radius: 9px;
  font-size: 0.84rem;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
  border: 1px solid transparent;
  transition: all 0.2s ease;
}

.preview-btn {
  background: var(--sb-card-btn);
  border-color: var(--sb-border);
  color: var(--sb-text);
}
.preview-btn:hover {
  background: rgba(255, 255, 255, 0.22);
  transform: translateY(-1px);
}

.download-btn {
  background: var(--sb-solid-btn-bg);
  color: var(--sb-solid-btn-text);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.16);
}
.download-btn:hover {
  filter: brightness(1.08);
  transform: translateY(-1px);
}

/* ==========================================================
   CV VIEWER MODAL & PROMINENT 'X' BUTTON
   ========================================================== */
.cv-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.75);
  backdrop-filter: blur(8px);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem;
}

.cv-container {
  width: 100%;
  max-width: 920px;
  height: 86vh;
  background: #ffffff;
  border-radius: 14px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45);
}

.cv-modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 1.25rem;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
}

.cv-modal-title {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.95rem;
  font-weight: 600;
  color: #1e293b;
}

/* Prominent Close X Button */
.modal-close-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
  background: #ffffff;
  color: #475569;
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
}

.modal-close-btn:hover {
  background: #ef4444;
  color: #ffffff;
  border-color: #ef4444;
  transform: scale(1.05);
}

.cv-container iframe {
  flex: 1;
  width: 100%;
  border: 0;
  background: #f1f5f9;
}

/* Modal Animations */
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
  transform: scale(0.97);
}

/* Responsive Mobile Bar */
@media (max-width: 820px) {
  .sidebar {
    width: 100%;
    height: 64px;
    top: auto;
    bottom: 0;
    padding: 0.4rem 0.6rem;
    flex-direction: row;
    align-items: center;
    border-right: none;
    border-top: 1px solid var(--sb-border);
  }

  .profile-section,
  .sidebar-footer {
    display: none;
  }

  .navigation {
    flex-direction: row;
    margin: 0;
    width: 100%;
    justify-content: space-around;
  }

  .nav-link {
    flex-direction: column;
    padding: 0.35rem 0.5rem;
    font-size: 0.68rem;
    gap: 0.2rem;
  }

  .nav-icon {
    margin-right: 0;
  }

  .nav-arrow {
    display: none;
  }

  .cv-container {
    height: 94vh;
  }
}
</style>