<script setup lang="ts">
import { ref } from 'vue'
import content from '../data/content.json'
import { blurHeading } from '../data/ui'
import BlurText from './BlurText.vue'
import BrandLogo from './BrandLogo.vue'

const emit = defineEmits<{ viewPlan: [id: 'pro' | 'custom'] }>()
const { exam } = content
const answer = ref('')
const submitted = ref(false)
</script>

<template>
  <section id="ujian" class="exam" aria-labelledby="exam-heading">
    <div class="intro">
      <div class="section-head">
        <h2 id="exam-heading">
          <BlurText v-bind="blurHeading" tag="span" :text="exam.heading" />
        </h2>
        <p>{{ exam.intro }}</p>
      </div>
      <ol class="exam-steps">
        <li v-for="step in exam.steps" :key="step.title" class="feature-copy">
          <h3>{{ step.title }}</h3>
          <p>{{ step.body }}</p>
        </li>
      </ol>
    </div>
    <div class="demo">
      <div class="paper">
        <div class="mast"><BrandLogo width="106" /><span>Contoh tampilan</span></div>
        <div class="subject">Kelas VIII A · 30 menit</div>
        <h3>Ulangan IPA</h3>
        <form @submit.prevent="submitted = true">
          <fieldset :disabled="submitted">
            <legend><span>Soal 1 dari 1</span> Organ apa yang memompa darah ke seluruh tubuh?</legend>
            <label v-for="option in ['Paru-paru', 'Jantung', 'Ginjal']" :key="option" :class="{ selected: answer === option }">
              <input v-model="answer" type="radio" name="contoh-ipa" :value="option" /> {{ option }}
            </label>
          </fieldset>
          <div class="feedback" aria-live="polite">
            <p v-if="submitted">{{ answer === 'Jantung' ? 'Benar! Jantung memompa darah ke seluruh tubuh.' : 'Belum tepat. Jantung memompa darah ke seluruh tubuh.' }}</p>
          </div>
          <button v-if="!submitted" class="button action" type="submit" :disabled="!answer">Kumpulkan jawaban</button>
          <button v-else class="button action" type="button" @click="submitted = false; answer = ''">Coba lagi</button>
        </form>
      </div>
      <p class="demo-note">Coba jawab soal ini untuk melihat contoh ujian. Jawaban tidak disimpan.</p>
    </div>
    <div class="links">
      <button class="hero-pill-btn hero-pill-dark" type="button" @click="emit('viewPlan', 'pro')">{{ exam.pro }}</button>
      <button class="hero-pill-btn hero-pill-light" type="button" @click="emit('viewPlan', 'custom')">{{ exam.custom }}</button>
    </div>
  </section>
</template>

<style scoped>
.exam {
  margin-top: clamp(56px, 8vw, 108px);
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px clamp(32px, 6vw, 88px);
  color: var(--ink);
}

.exam-steps {
  list-style: none;
  counter-reset: step;
  margin: 24px 0 0;
  padding: 0;
}

.exam-steps li {
  position: relative;
  counter-increment: step;
  border-top: 1px solid var(--line);
  padding: 14px 0 14px 38px;
}

.exam-steps li::before {
  content: counter(step, decimal-leading-zero);
  position: absolute;
  left: 0;
  top: 16px;
  color: var(--green-dark);
  font-weight: 800;
}

.demo {
  grid-column: 2;
  grid-row: 1 / 3;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  align-content: center;
  justify-items: center;
  gap: 26px;
  padding: 42px 24px;
  background: var(--mint);
  border-radius: 28px;
}

.paper {
  box-sizing: border-box;
  background: var(--white);
  width: min(100%, 348px);
  border-radius: 18px;
  box-shadow: 0 20px 40px -16px #12498733;
  padding: 26px;
}

.mast, .links {
  display: flex;
  align-items: center;
  gap: 8px;
}

.mast { justify-content: space-between; }
.mast, .subject { color: var(--muted); font-size: var(--text-caption); }
.mast { flex-wrap: wrap; }
.subject { margin-top: 32px; }

.paper h3 {
  font-size: var(--text-dialog-heading);
  font-weight: 800;
  letter-spacing: -.04em;
  margin: 2px 0 18px;
}

.action { width: 100%; margin-top: 16px; border-radius: 999px; }
.action:disabled { opacity: .5; cursor: not-allowed; }
fieldset { margin: 0; padding: 0; border: 0; min-width: 0; }
legend { font-weight: 700; margin-bottom: 12px; }
legend span { display: block; color: var(--muted); font-size: var(--text-caption); font-weight: 600; margin-bottom: 6px; }
label { display: flex; align-items: center; gap: 10px; cursor: pointer; padding: 10px 12px; margin-top: 8px; border: 1px solid var(--line); border-radius: 10px; accent-color: var(--green); }
label.selected { border-color: var(--green); background: var(--mint); }
.feedback p { margin: 12px 0 0; color: var(--ink); font-size: var(--text-ui) !important; text-align: left; }

.demo .demo-note {
  margin: 0;
  color: var(--muted);
  text-align: center;
  max-width: 35ch;
  text-wrap: balance;
}

.links { flex-wrap: wrap; }
.links button { padding-inline: 18px; }
button:focus-visible { outline: 3px solid var(--green-dark); outline-offset: 3px; }

@media (prefers-reduced-motion: no-preference) {
  .feedback p { animation: exam-swap .3s ease; }
  @keyframes exam-swap {
    from { opacity: 0; transform: translateY(6px); }
  }
}

@media (max-width: 840px) {
  .exam { grid-template-columns: minmax(0, 1fr); }
  .demo { grid-area: auto; padding: 24px 12px; gap: 20px; }
  .links { justify-content: center; }
  .links button { padding-inline: 10px; }
  .paper { padding: 20px; }
}
</style>
