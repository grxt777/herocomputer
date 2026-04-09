<template>
  <div class="page active">
    <!-- HERO -->
    <section class="hero">
      <div class="hero-bg"></div>
      <div class="hero-blob1"></div>
      <div class="hero-blob2"></div>
      <div class="hero-left">
        <div class="hero-eyebrow">{{ $t('home.eyebrow') }}</div>
        <h1>
          <span class="hero-line">{{ $t('home.h1a') }}</span>
          <span class="hero-line">{{ $t('home.h1b') }}</span>
          <span class="hero-line accent">{{ $t('home.h1c') }}</span>
        </h1>
        <p class="hero-desc">{{ $t('home.desc') }}</p>
        <div class="hero-actions">
          <router-link to="/contacts" class="btn btn-primary btn-lg">{{ $t('home.cta1') }}</router-link>
          <router-link to="/portfolio" class="btn btn-outline btn-lg">{{ $t('home.cta3') }}</router-link>
        </div>
      </div>
      <div class="hero-right">
        <div class="hero-stat-block">
          <p class="social-proof-title">{{ $t('home.trusted_by') }}</p>
          <div class="social-proof-logos">
            <div class="social-logo-wrap"><img src="/logos/Logo_VieON_2021.png" alt="VieON" /></div>
            <div class="social-logo-wrap"><img src="/logos/octosells.png" alt="Octosells" /></div>
            <div class="social-logo-wrap"><img src="/logos/yapteka.png" alt="Я+Аптека" /></div>
            <div class="social-logo-wrap"><img src="/logos/zaym.svg" alt="Займ" /></div>
          </div>
        </div>
        <div class="hero-stat-block">
          <div class="hero-stat-num">{{ $t('home.stat1_num') }}</div>
          <div class="hero-stat-label">{{ $t('home.stat1_label') }}</div>
          <div class="hero-stat-desc">{{ $t('home.stat1_desc') }}</div>
        </div>
        <div class="hero-stat-block">
          <div class="hero-stat-num">{{ $t('home.stat2_num') }}</div>
          <div class="hero-stat-label">{{ $t('home.stat2_label') }}</div>
          <div class="hero-stat-desc">{{ $t('home.stat2_desc') }}</div>
        </div>
        <div class="hero-stat-block">
          <div class="hero-stat-num">{{ $t('home.stat3_num') }}</div>
          <div class="hero-stat-label">{{ $t('home.stat3_label') }}</div>
          <div class="hero-stat-desc">{{ $t('home.stat3_desc') }}</div>
        </div>
      </div>
    </section>

    <!-- MARQUEE -->
    <div class="marquee-wrap">
      <div class="marquee-track">
        <template v-for="n in 2" :key="n">
          <template v-for="i in 7" :key="'m'+n+'-'+i">
            <span>{{ $t('home.mar' + i) }}</span>
            <span class="marquee-dot"></span>
          </template>
        </template>
      </div>
    </div>

    <!-- PORTFOLIO PREVIEW -->
    <section class="section">
      <div class="section-header">
        <FadeUp>
          <div class="section-tag">{{ $t('home.cs_tag') }}</div>
          <h2 class="section-title" v-html="$t('home.cs_h').replace('\\n','<br>')"></h2>
        </FadeUp>
        <FadeUp :delay="100">
          <router-link to="/portfolio" class="arrow-link">{{ $t('home.cs_more') }}</router-link>
        </FadeUp>
      </div>
      <FadeUp>
        <div class="grid-3 portfolio-home-grid">
          <router-link
            v-for="item in portfolioPreviews"
            :key="item.idx"
            :to="'/cases/' + item.idx"
            class="case-card"
            style="display:block;text-decoration:none;color:inherit;"
          >
            <div class="case-arrow">
              <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M2 12L12 2M12 2H5M12 2V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </div>
            <div class="portfolio-home-preview">
              <img :src="item.preview" :alt="item.cs.h" class="portfolio-home-img" />
              <span class="portfolio-home-badge">{{ item.slidesCount }} {{ $t('home.photos_label') }}</span>
            </div>
            <div class="case-tag">{{ item.cs.tag }}</div>
            <h3>{{ item.cs.h }}</h3>
            <p>{{ item.cs.p }}</p>
            <div style="margin-top:1.25rem;padding-top:1.25rem;border-top:1px solid var(--border);font-size:.75rem;letter-spacing:.1em;color:#CBD5E1;text-transform:uppercase;">{{ item.cs.tech }}</div>
          </router-link>
        </div>
      </FadeUp>
      <FadeUp style="text-align:center;margin-top:3rem;">
        <router-link to="/portfolio" class="btn btn-primary">{{ $t('home.portfolio_all') }}</router-link>
      </FadeUp>
    </section>

    <!-- ABOUT -->
    <section class="section">
      <div class="split">
        <FadeUp>
          <div class="section-tag">{{ $t('home.about_tag') }}</div>
          <h2 class="section-title" v-html="$t('home.about_h').replace('\\n','<br>')"></h2>
          <p class="section-sub">{{ $t('home.about_p') }}</p>
        </FadeUp>
        <FadeUp :delay="100">
          <div class="grid-2">
            <div class="card" style="border:1px solid var(--border)">
              <svg class="card-icon" viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="4" y="4" width="32" height="32" rx="3"/><path d="M14 20h12M20 14v12"/></svg>
              <h3>{{ $t('home.c1h') }}</h3>
              <p>{{ $t('home.c1p') }}</p>
            </div>
            <div class="card" style="border:1px solid var(--border)">
              <svg class="card-icon" viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="20" cy="20" r="15"/><path d="M20 10v10l6 4"/></svg>
              <h3>{{ $t('home.c2h') }}</h3>
              <p>{{ $t('home.c2p') }}</p>
            </div>
            <div class="card" style="border:1px solid var(--border)">
              <svg class="card-icon" viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 28l10-10 7 7 11-16"/></svg>
              <h3>{{ $t('home.c3h') }}</h3>
              <p>{{ $t('home.c3p') }}</p>
            </div>
            <div class="card" style="border:1px solid var(--border)">
              <svg class="card-icon" viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="20" cy="14" r="6"/><path d="M6 34c0-7.7 6.3-14 14-14s14 6.3 14 14"/></svg>
              <h3>{{ $t('home.c4h') }}</h3>
              <p>{{ $t('home.c4p') }}</p>
            </div>
          </div>
        </FadeUp>
      </div>
    </section>

    <!-- SERVICES PREVIEW -->
    <section class="section section-dark">
      <div class="section-header">
        <FadeUp>
          <div class="section-tag">{{ $t('home.sv_tag') }}</div>
          <h2 class="section-title" v-html="$t('home.sv_h').replace('\\n','<br>')"></h2>
        </FadeUp>
        <FadeUp :delay="100">
          <router-link to="/services" class="arrow-link">{{ $t('home.sv_more') }}</router-link>
        </FadeUp>
      </div>
      <FadeUp>
        <div class="grid-3">
          <div v-for="i in 6" :key="i" class="card card-dark">
            <span class="card-accent-bar"></span>
            <div class="card-num">{{ String(i).padStart(2, '0') }}</div>
            <h3>{{ $t('home.s' + i + 'h') }}</h3>
            <p>{{ $t('home.s' + i + 'p') }}</p>
          </div>
        </div>
      </FadeUp>
    </section>

    <!-- STANDARDS -->
    <section class="section">
      <FadeUp style="max-width:600px;margin-bottom:4rem;">
        <div class="section-tag">{{ $t('home.st_tag') }}</div>
        <h2 class="section-title" v-html="$t('home.st_h').replace('\\n','<br>')"></h2>
        <p class="section-sub">{{ $t('home.st_sub') }}</p>
      </FadeUp>
      <FadeUp>
        <div class="standards-grid">
          <div v-for="i in 8" :key="i" class="std-item">
            <div class="std-check">
              <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M2.5 7L5.5 10L11.5 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </div>
            <h3>{{ $t('home.std' + i + 'h') }}</h3>
            <p>{{ $t('home.std' + i + 'p') }}</p>
          </div>
        </div>
      </FadeUp>
    </section>

    <!-- PRICING -->
    <section class="section section-dark">
      <div class="split">
        <FadeUp>
          <div class="section-tag">{{ $t('home.pr_tag') }}</div>
          <h2 class="section-title" v-html="$t('home.pr_h').replace('\\n','<br>')"></h2>
          <p style="color:#CBD5E1;font-size:1rem;line-height:1.75;margin-bottom:1rem;">{{ $t('home.pr_right1') }}</p>
          <p style="color:#CBD5E1;font-size:1rem;line-height:1.75;margin-bottom:2rem;">{{ $t('home.pr_right2') }}</p>
          <router-link to="/contacts" class="btn btn-primary">{{ $t('home.pr_cta') }}</router-link>
        </FadeUp>
        <FadeUp :delay="100">
          <div class="pricing-box">
            <div class="pricing-badge">{{ $t('home.pr_badge') }}</div>
            <div class="pricing-label">{{ $t('home.pr_label') }}</div>
            <div class="pricing-amount">
              <span class="pricing-sym">$</span>
              <span>50</span>
              <span class="pricing-per">{{ $t('home.pr_per') }}</span>
            </div>
            <p class="pricing-desc">{{ $t('home.pr_desc') }}</p>
          </div>
        </FadeUp>
      </div>
    </section>

    <!-- DEV TEASER -->
    <section class="section section-dark">
      <div class="split">
        <FadeUp>
          <div class="section-tag">{{ $t('home.dev_tag') }}</div>
          <h2 class="section-title">{{ $t('home.dev_h') }}</h2>
          <p style="color:#CBD5E1;font-size:1rem;line-height:1.75;margin-bottom:2rem;">{{ $t('home.dev_p') }}</p>
          <router-link to="/developers" class="btn btn-primary">{{ $t('home.dev_cta') }}</router-link>
        </FadeUp>
        <FadeUp :delay="100">
          <div class="dev-teaser-grid">
            <div style="background:var(--gray1);padding:2rem;text-align:center;">
              <div style="font-family:var(--font-h);font-size:2.5rem;font-weight:800;color:var(--accent);">$50</div>
              <div style="font-size:.75rem;color:#CBD5E1;text-transform:uppercase;letter-spacing:.1em;margin-top:.5rem;">{{ $t('developers.rate_per') }}</div>
            </div>
            <div style="background:var(--gray1);padding:2rem;text-align:center;">
              <div style="font-family:var(--font-h);font-size:2.5rem;font-weight:800;color:var(--white);">20+</div>
              <div style="font-size:.75rem;color:#CBD5E1;text-transform:uppercase;letter-spacing:.1em;margin-top:.5rem;">Tech Stack</div>
            </div>
          </div>
        </FadeUp>
      </div>
    </section>

    <!-- CONTACT CTA -->
    <section class="section section-dark section-cta">
      <div style="position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:600px;height:600px;background:radial-gradient(circle,rgba(79,142,255,.08) 0%,transparent 60%);pointer-events:none;"></div>
      <div style="position:relative;z-index:1;max-width:640px;margin:0 auto;">
        <div class="section-tag" style="justify-content:center;">{{ $t('home.contact_tag') }}</div>
        <h2 class="section-title" style="font-size:clamp(2.5rem,6vw,5rem);margin-bottom:1.25rem;">{{ $t('home.contact_h') }}</h2>
        <p style="color:#CBD5E1;font-size:1.05rem;margin-bottom:3rem;">{{ $t('home.contact_p') }}</p>
        <form style="text-align:left;" @submit.prevent="submitHomeForm">
          <div class="form-row">
            <input type="text" v-model="homeForm.name" :placeholder="$t('home.f_name')" required>
            <input type="text" v-model="homeForm.contact" :placeholder="$t('home.f_contact')" required>
          </div>
          <div class="form-group">
            <textarea v-model="homeForm.message" :placeholder="$t('home.f_msg')"></textarea>
          </div>
          <button type="submit" class="btn-submit" :disabled="homeLoading">
            {{ homeLoading ? '...' : $t('home.f_send') }}
          </button>
          <div v-if="homeSent" style="margin-top:1rem;color:var(--accent);font-size:.9rem;">✓</div>
        </form>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue';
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

const portfolioPreviews = computed(() =>
  casesList.value
    .map((cs, idx) => {
      const slides = portfolioSlides[idx];
      if (!slides) return null;
      return {
        cs,
        idx,
        preview: `/images/portfolio/slides/${slides.slug}_0.png`,
        slidesCount: slides.count,
      };
    })
    .filter(Boolean)
    .slice(0, 6)
);

const homeForm = reactive({ name: '', contact: '', message: '' });
const homeLoading = ref(false);
const homeSent = ref(false);

async function submitHomeForm() {
  homeLoading.value = true;
  try {
    const res = await fetch('/api/contact/project', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
      body: JSON.stringify(homeForm),
    });
    if (res.ok) {
      homeSent.value = true;
      homeForm.name = '';
      homeForm.contact = '';
      homeForm.message = '';
      setTimeout(() => { homeSent.value = false; }, 5000);
    }
  } catch (e) { /* silent */ }
  homeLoading.value = false;
}
</script>

<style scoped>
.hero-social-proof {
  margin-top: 4.5rem;
}
.social-proof-title {
  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--muted2);
  margin-bottom: 1rem;
  font-weight: 600;
}
.social-proof-logos {
  display: flex;
  gap: 2rem;
  align-items: center;
  flex-wrap: wrap;
}
.social-logo-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 1;
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
  cursor: pointer;
  height: 46px; /* Увеличил с 32px до 46px */
}
.social-logo-wrap:hover {
  transform: translateY(-3px) scale(1.05);
}
.social-logo-wrap img {
  max-height: 100%;
  max-width: 160px; /* Увеличил максимальную ширину */
  object-fit: contain;
}

.portfolio-home-preview {
  position: relative;
  width: 100%;
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 1.75rem;
  background: #0a0a14;
}
.portfolio-home-img {
  width: 100%;
  height: clamp(200px, 30vw, 300px);
  object-fit: cover;
  object-position: top;
  display: block;
}
.portfolio-home-badge {
  position: absolute;
  bottom: 8px;
  right: 8px;
  background: rgba(8,8,16,0.75);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(79,142,255,0.2);
  border-radius: 100px;
  padding: 3px 10px;
  font-size: 11px;
  font-weight: 600;
  color: #4F8EFF;
  letter-spacing: 0.03em;
}
@media (max-width: 768px) {
  .portfolio-home-grid { grid-template-columns: 1fr !important; }
}
</style>
