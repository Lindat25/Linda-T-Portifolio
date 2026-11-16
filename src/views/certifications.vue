<template>
  <main class="certifications-page">
    <div class="ambient-glow" aria-hidden="true"></div>

    <div class="certs-wrapper">
      <!-- Page Header -->
      <header class="page-header">
        <div class="badge-pill">
          <span class="badge-dot"></span>
          <span>Credentials</span>
        </div>
        <h1 class="header-title">
          Certifications &amp; <span class="gradient-text">Awards.</span>
        </h1>
        <p class="header-subtitle">
          Validated expertise across cybersecurity protocols, networking essentials, and core web engineering frameworks.
        </p>
      </header>

      <!-- Certifications Grid -->
      <div class="certs-grid">
        <article
          v-for="cert in resolvedCertificates"
          :key="cert.id"
          class="cert-card"
        >
          <!-- Document Preview/Thumbnail Window -->
          <div class="cert-preview-box">
            <div class="grid-texture"></div>
            
            <!-- Document Icon Based on File Type -->
            <div class="doc-icon-frame">
              <!-- PDF Icon -->
              <svg v-if="cert.kind === 'pdf'" viewBox="0 0 24 24" width="32" height="32" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                <polyline points="14 2 14 8 20 8"></polyline>
                <path d="M16 13H8"></path>
                <path d="M16 17H8"></path>
                <path d="M10 9H8"></path>
              </svg>
              <!-- Image/JPG Icon -->
              <svg v-else-if="cert.kind === 'image'" viewBox="0 0 24 24" width="32" height="32" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                <circle cx="8.5" cy="8.5" r="1.5"></circle>
                <polyline points="21 15 16 10 5 21"></polyline>
              </svg>
              <!-- Generic File Icon -->
              <svg v-else viewBox="0 0 24 24" width="32" height="32" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                <path d="M13 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"></path>
                <polyline points="13 2 13 9 20 9"></polyline>
              </svg>
            </div>
            
            <span class="file-type-tag">{{ cert.kind.toUpperCase() }}</span>
          </div>

          <!-- Metadata & Actions -->
          <div class="cert-body">
            <div class="cert-meta">
              <h2 class="cert-title">{{ cert.title }}</h2>
              <div class="issuer-row">
                <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="issuer-icon">
                  <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path>
                </svg>
                <span class="cert-issuer">{{ cert.issuer }}</span>
              </div>
            </div>

            <div class="cert-actions">
              <button class="btn-action outline" @click="open(cert)" :aria-label="`Preview ${cert.title}`">
                <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2.5">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                  <circle cx="12" cy="12" r="3"></circle>
                </svg>
                <span>Preview</span>
              </button>
              
              <a class="btn-action solid" :href="cert.url" :download="cert.file" :aria-label="`Download ${cert.title}`">
                <svg viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2.5">
                  <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                  <polyline points="7 10 12 15 17 10"></polyline>
                  <line x1="12" y1="15" x2="12" y2="3"></line>
                </svg>
                <span>Download</span>
              </a>
            </div>
          </div>
        </article>
      </div>

      <!-- Document Viewer Modal -->
      <teleport to="body">
        <transition name="modal-fade">
          <div
            v-if="showModal"
            class="modal-backdrop"
            @click.self="close"
            role="dialog"
            aria-modal="true"
          >
            <div class="modal-dialog">
              <!-- Modal Header -->
              <header class="modal-header">
                <div class="modal-file-info">
                  <span class="modal-badge">{{ current?.kind }} format</span>
                  <h2 class="modal-title">{{ current?.title }}</h2>
                </div>
                <button class="modal-close-btn" @click="close" aria-label="Close viewer">
                  <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                    <line x1="18" y1="6" x2="6" y2="18"></line>
                    <line x1="6" y1="6" x2="18" y2="18"></line>
                  </svg>
                </button>
              </header>

              <!-- Viewer Canvas -->
              <div class="viewer-canvas">
                <template v-if="current">
                  <!-- PDF Embed -->
                  <iframe
                    v-if="current.kind === 'pdf'"
                    :src="current.url"
                    frameborder="0"
                    title="PDF Document Viewer"
                    class="doc-iframe"
                  ></iframe>

                  <!-- Image Embed -->
                  <div v-else-if="current.kind === 'image'" class="image-viewer">
                    <img
                      :src="current.url"
                      :alt="current.title"
                      class="preview-img"
                    />
                  </div>

                  <!-- Unsupported Fallback -->
                  <div v-else class="unsupported-box">
                    <svg viewBox="0 0 24 24" width="48" height="48" fill="none" stroke="currentColor" stroke-width="1.5">
                      <path d="M13 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"></path>
                      <polyline points="13 2 13 9 20 9"></polyline>
                    </svg>
                    <h3>Preview Not Available</h3>
                    <p>This file type cannot be previewed in the browser.</p>
                    <a class="btn-action solid" :href="current.url" :download="current.file">
                      Download File Directly
                    </a>
                  </div>
                </template>
              </div>
            </div>
          </div>
        </transition>
      </teleport>
    </div>
  </main>
</template>

<script setup>
import { computed, onMounted, onBeforeUnmount, ref } from 'vue'

const fileMap = import.meta.glob('@/assets/certificates/*.{pdf,jpg,jpeg,png,webp,gif,svg}', {
  eager: true,
  as: 'url',
})

const certificates = ref([
  {
    id: 1,
    title: 'Introduction to Cybersecurity',
    issuer: 'Cisco Networking Academy',
    file: 'intro-to-cybersecurity.pdf',
  },
  {
    id: 2,
    title: 'Cybersecurity Essentials',
    issuer: 'Cisco Networking Academy',
    file: 'cybersecurity-essentials.jpg',
  }
])

const resolvedCertificates = computed(() =>
  certificates.value.map((c) => {
    const entry = Object.entries(fileMap).find(([path]) =>
      path.endsWith(`/certificates/${c.file}`)
    )
    const url = entry ? entry[1] : c.file
    const ext = (c.file.split('.').pop() || '').toLowerCase()
    const kind =
      ext === 'pdf'
        ? 'pdf'
        : ['jpg', 'jpeg', 'png', 'gif', 'webp', 'bmp', 'svg'].includes(ext)
        ? 'image'
        : 'other'
    return { ...c, url, kind }
  })
)

const showModal = ref(false)
const current = ref(null)

const open = (cert) => {
  current.value = cert
  showModal.value = true
  document.body.style.overflow = 'hidden'
}

const close = () => {
  showModal.value = false
  current.value = null
  document.body.style.overflow = ''
}

const handleEsc = (e) => {
  if (e.key === 'Escape') close()
}

onMounted(() => window.addEventListener('keydown', handleEsc))
onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleEsc)
  document.body.style.overflow = ''
})
</script>

<style scoped>
/* ==========================================================
   PAGE CANVAS & TYPOGRAPHY
   ========================================================== */
.certifications-page {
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

.certs-wrapper {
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

/* ==========================================================
   CERTIFICATIONS GRID & CARDS
   ========================================================== */
.certs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.8rem;
}

.cert-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 18px rgba(15, 23, 42, 0.03);
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.cert-card:hover {
  transform: translateY(-4px);
  border-color: rgba(99, 102, 241, 0.35);
  box-shadow: 0 16px 32px rgba(79, 70, 229, 0.08);
}

/* Midnight Violet Preview Box (Matches Project Cards) */
.cert-preview-box {
  position: relative;
  height: 140px;
  background: radial-gradient(100% 120% at 50% 0%, #1e153b 0%, #0e0a1b 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-bottom: 1px solid rgba(139, 92, 246, 0.15);
}

.grid-texture {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(196, 181, 253, 0.12) 1px, transparent 1px);
  background-size: 16px 16px;
  pointer-events: none;
}

.doc-icon-frame {
  width: 56px;
  height: 56px;
  border-radius: 12px;
  background: rgba(139, 92, 246, 0.12);
  border: 1px solid rgba(167, 139, 250, 0.25);
  color: #ede9fe;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3);
}

.file-type-tag {
  position: absolute;
  top: 0.8rem;
  right: 0.8rem;
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  background: rgba(255, 255, 255, 0.1);
  color: #c4b5fd;
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  backdrop-filter: blur(4px);
}

/* Card Body */
.cert-body {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  flex: 1;
  gap: 1.5rem;
}

.cert-meta {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.cert-title {
  font-size: 1.12rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
  line-height: 1.35;
}

.issuer-row {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  color: #64748b;
}

.issuer-icon {
  color: #94a3b8;
  flex-shrink: 0;
}

.cert-issuer {
  font-size: 0.88rem;
  font-weight: 500;
}

/* Action Buttons */
.cert-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.6rem;
  margin-top: auto;
}

.btn-action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.45rem;
  padding: 0.65rem 0.6rem;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-action.outline {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  color: #334155;
}
.btn-action.outline:hover {
  background: #f1f5f9;
  border-color: #cbd5e1;
}

.btn-action.solid {
  background: #0f172a;
  border: 1px solid #0f172a;
  color: #ffffff;
}
.btn-action.solid:hover {
  background: #1e293b;
  border-color: #1e293b;
}

/* ==========================================================
   DOCUMENT VIEWER MODAL
   ========================================================== */
.modal-backdrop {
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

.modal-dialog {
  width: 100%;
  max-width: 900px;
  height: 85vh;
  background: #ffffff;
  border-radius: 14px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45);
}

.modal-header {
  padding: 1.25rem 1.6rem;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.modal-file-info {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.modal-badge {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-weight: 700;
  color: #7c3aed;
  align-self: flex-start;
}

.modal-title {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 700;
  color: #0f172a;
}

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
  transition: all 0.2s ease;
}

.modal-close-btn:hover {
  background: #ef4444;
  color: #ffffff;
  border-color: #ef4444;
}

/* Viewer Area */
.viewer-canvas {
  flex: 1;
  background: #e2e8f0;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
}

.doc-iframe {
  width: 100%;
  height: 100%;
  border: none;
  background: #ffffff;
}

.image-viewer {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.preview-img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
  border-radius: 4px;
}

.unsupported-box {
  margin: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1rem;
  color: #64748b;
}

.unsupported-box h3 {
  margin: 0;
  color: #0f172a;
  font-size: 1.2rem;
}

.unsupported-box p {
  margin: 0 0 0.5rem;
  font-size: 0.95rem;
}

/* Modal Transitions */
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
  transform: scale(0.98);
}

@media (max-width: 768px) {
  .certifications-page {
    padding: 2.5rem 1.25rem 5rem;
  }

  .certs-grid {
    grid-template-columns: 1fr;
  }
}
</style>