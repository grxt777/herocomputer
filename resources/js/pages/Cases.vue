<template>
  <div class="page active">
    <section class="about-hero">
      <div class="page-hero-bg"></div>
      <div class="page-hero-blob"></div>
      <div class="page-hero-inner">
        <div class="section-tag">{{ $t('cases.eyebrow') }}</div>
        <h1 style="font-family:var(--font-h);font-weight:800;font-size:clamp(3rem,7vw,6.5rem);line-height:.95;letter-spacing:-.03em;">
          <span>{{ $t('cases.h1a') }}</span><br>
          <span>{{ $t('cases.h1b') }}</span><br>
          <em style="color:var(--accent);font-style:normal;">{{ $t('cases.h1c') }}</em>
        </h1>
        <p style="font-size:1.1rem;color:#CBD5E1;max-width:500px;margin-top:2rem;">{{ $t('cases.desc') }}</p>
      </div>
    </section>

    <section class="section">
      <FadeUp>
        <div class="cases-row-grid">
          <router-link v-for="(item, idx) in casesWithPhotos" :key="idx" :to="'/cases/' + idx" class="showcase-card">
            <!-- Визуальная часть (нативная) -->
            <div class="showcase-visual" :style="{ background: `linear-gradient(135deg, ${item.cs.color || 'var(--gray3)'}, ${item.cs.color2 || 'var(--gray4)'})` }">
              <img v-if="item.preview" :src="item.preview" :alt="item.cs.h" class="showcase-img" />
              <div class="showcase-badge" v-if="item.slidesCount">{{ item.slidesCount }} {{ $t('home.photos_label') }}</div>
            </div>

            <!-- Контентная часть -->
            <div class="showcase-content">
              <div class="showcase-head-main">
                <div class="showcase-tag" :style="{ color: item.cs.textColor ? item.cs.textColor.replace('.2', '1') : 'var(--accent-light)' }">{{ item.cs.tag }}</div>
                <h3 class="showcase-title">{{ item.cs.h }}</h3>
              </div>

              <!-- KPI Метрики -->
              <div class="showcase-metrics" v-if="item.cs.results">
                <div v-for="(res, i) in item.cs.results.split('|')" :key="i" class="showcase-metric">
                   <div class="metric-val">{{ res.split('—')[0] ? res.split('—')[0].trim() : '' }}</div>
                   <div class="metric-label">{{ res.split('—')[1] ? res.split('—')[1].trim() : '' }}</div>
                </div>
              </div>

              <p class="showcase-desc">{{ item.cs.p }}</p>
              
              <div class="showcase-tech">
                <span v-for="tech in item.cs.tech.split('·')" :key="tech" class="tech-pill">{{ tech.trim() }}</span>
              </div>
            </div>
          </router-link>
        </div>
      </FadeUp>
    </section>

    <section class="section section-dark section-cta">
      <FadeUp style="max-width:560px;margin:0 auto;">
        <h2 class="section-title" style="font-size:clamp(2rem,4vw,3.5rem);">{{ $t('cases.cta_h') }}</h2>
        <p style="color:#CBD5E1;font-size:1rem;margin:1.25rem 0 2.5rem;">{{ $t('cases.cta_p') }}</p>
        <router-link to="/contacts" class="btn btn-primary">{{ $t('cases.cta_btn') }}</router-link>
      </FadeUp>
    </section>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { useI18n } from 'vue-i18n';
import FadeUp from '../components/FadeUp.vue';

const { tm } = useI18n();
const casesList = computed(() => tm('cases.cases_list') || []);

const portfolioSlides = {
  0: { slug: 'vieon', count: 10 },
  1: { slug: 'pharmacy', count: 10 },
  2: { slug: 'olalearn', count: 10 },
  3: { slug: 'octosells', count: 11 },
  4: { slug: 'zaymekspress', count: 10 },
  5: { slug: 'nothere', count: 6 },
};

const casesWithPhotos = computed(() =>
  casesList.value.map((cs, idx) => {
    const slides = portfolioSlides[idx];
    return {
      cs,
      idx,
      preview: slides ? `/images/portfolio/slides/${slides.slug}_0.png` : null,
      slidesCount: slides ? slides.count : 0,
    };
  })
);
</script>

<style scoped>
.cases-row-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

.showcase-card {
  display: flex;
  flex-direction: column;
  background: var(--surface-contact);
  border: 1px solid var(--border);
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.2, 0.8, 0.2, 1);
  text-decoration: none;
  color: inherit;
  position: relative;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.showcase-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
  border-color: rgba(79,142,255,0.25);
}

.showcase-visual {
  position: relative;
  overflow: hidden;
  width: 100%;
  height: clamp(240px, 20vw, 320px);
}

.showcase-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1);
}

.showcase-card:hover .showcase-img {
  transform: scale(1.04);
}

.showcase-head-main {
  margin-bottom: 1.5rem;
}

.showcase-tag {
  font-size: 0.68rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  margin-bottom: 0.8rem;
  font-weight: 700;
}

.showcase-title {
  font-family: var(--font-h);
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--white);
  line-height: 1.25;
}

.showcase-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(0,0,0,0.4);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 100px;
  padding: 4px 12px;
  font-size: 10px;
  font-weight: 600;
  color: var(--white);
  letter-spacing: 0.05em;
  z-index: 2;
}

.showcase-content {
  padding: 2.5rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.showcase-desc {
  font-size: 0.95rem;
  color: #CBD5E1;
  line-height: 1.6;
  margin-bottom: 2rem;
}

.showcase-metrics {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.showcase-metric {
  display: flex;
  flex-direction: column;
  background: rgba(255,255,255,0.02);
  border: 1px solid rgba(255,255,255,0.04);
  padding: 1rem;
  border-radius: 8px;
}

.metric-val {
  font-family: var(--font-h);
  font-size: 1.25rem;
  font-weight: 800;
  color: var(--white);
  margin-bottom: 0.2rem;
}

.metric-label {
  font-size: 0.7rem;
  color: var(--muted2);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-weight: 600;
  line-height: 1.3;
}

.showcase-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: auto;
}

.tech-pill {
  font-size: 0.65rem;
  letter-spacing: 0.05em;
  padding: 4px 10px;
  border-radius: 100px;
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.06);
  color: var(--muted);
  text-transform: uppercase;
}

@media (max-width: 1024px) {
  .cases-row-grid {
    grid-template-columns: 1fr;
  }
}
@media (max-width: 600px) {
  .showcase-content {
    padding: 1.5rem;
  }
  .showcase-metrics {
    grid-template-columns: 1fr 1fr;
  }
}
</style>
