<script setup lang="ts">
import { ref } from 'vue'
import content from '../data/content.json'
import BrandLogo from './BrandLogo.vue'

const emit = defineEmits<{ viewPlan: [id: 'pro' | 'custom'] }>()
const { exam } = content
const mode = ref(0)
const started = ref(false)
const answer = ref('')
</script>

<template>
  <section id="ujian" class="exam" aria-labelledby="exam-heading">
    <div class="intro">
      <div class="status">{{ exam.status }} · {{ exam.packages }}</div>
      <h2 id="exam-heading">{{ exam.heading }}</h2>
      <p>{{ exam.intro }}</p>
      <ol>
        <li v-for="step in exam.steps" :key="step.title">
          <strong>{{ step.title }}</strong>
          <p>{{ step.body }}</p>
        </li>
      </ol>
    </div>
    <div class="demo">
      <div class="modes" role="group" aria-label="Contoh mode ujian">
        <button v-for="(item, i) in exam.modes" :key="item.label" type="button"
          :aria-pressed="mode === i" @click="mode = i; started = false; answer = ''">
          {{ item.label }}
        </button>
      </div>
      <div class="paper">
        <div class="mast"><BrandLogo width="106" /><span>Contoh tampilan</span></div>
        <div class="subject">Kelas VIII A · 30 menit</div>
        <h3>Ulangan IPA</h3>
        <template v-if="!started">
          <div class="entry" aria-live="polite">
            <span>{{ mode === 0 ? 'Kehadiran' : 'Akses ujian' }}</span>
            <strong>{{ mode === 0 ? 'Hadir' : 'Tanpa absensi' }}</strong>
          </div>
          <div class="entry"><span>Kode ujian</span><strong>IPA826</strong></div>
          <button class="action" type="button" @click="started = true">Mulai contoh ujian</button>
        </template>
        <template v-else>
          <fieldset>
            <legend>Organ apa yang memompa darah?</legend>
            <label v-for="option in ['Paru-paru', 'Jantung', 'Ginjal']" :key="option">
              <input v-model="answer" type="radio" name="contoh-ipa" :value="option" /> {{ option }}
            </label>
          </fieldset>
          <button class="action" type="button" @click="started = false; answer = ''">Kembali ke contoh sesi</button>
        </template>
      </div>
      <p aria-live="polite">{{ started ? 'Ini hanya contoh soal. Jawaban tidak dikirim atau disimpan.' : exam.modes[mode].hint }}</p>
    </div>
    <div class="links">
      <button type="button" @click="emit('viewPlan', 'pro')">{{ exam.pro }}</button>
      <button type="button" @click="emit('viewPlan', 'custom')">{{ exam.custom }}</button>
    </div>
  </section>
</template>

<style scoped>
.exam{margin-top:clamp(56px,8vw,108px);display:grid;grid-template-columns:1fr 1fr;gap:24px clamp(32px,6vw,88px);align-items:center;color:#09131f}
.status{font-size:.875rem;font-weight:800;color:#095bbd}
h2{font-size:clamp(2rem,3.8vw,3.35rem);line-height:1.08;letter-spacing:-.045em;margin:14px 0 18px;text-wrap:balance}
p{margin:0;color:#475569}
ol{list-style:none;counter-reset:step;margin:24px 0 0;padding:0}
li{position:relative;counter-increment:step;border-top:1px solid #dce4ec;padding:14px 0 14px 38px}
li::before{content:counter(step,decimal-leading-zero);position:absolute;left:0;top:16px;font-size:.875rem;color:#095bbd;font-weight:800}
li strong{font-size:1.1rem}
li p{margin-top:4px}
.demo{grid-column:2;grid-row:1/3;align-self:stretch;display:grid;align-content:center;justify-items:center;gap:26px;padding:42px 24px;background:#eaf3ff;border-radius:28px}
.modes,.links{display:flex;align-items:center;gap:8px}
button{font:inherit;font-weight:800;cursor:pointer;color:inherit;background:none;border:0;border-radius:999px;min-height:44px;padding:0 18px}
button:focus-visible{outline:3px solid #095bbd;outline-offset:3px}
.modes{border-bottom:1px solid #bbd2ee}
.modes button{border-radius:0;border-bottom:3px solid transparent;margin-bottom:-1px;padding:0 10px}
.modes [aria-pressed=true]{color:#0756b7;border-color:#1878ec}
.paper{background:white;width:min(100%,348px);border-radius:18px;box-shadow:0 20px 40px -16px #12498733;padding:26px}
.mast,.entry{display:flex;align-items:center;justify-content:space-between;gap:8px}
.mast,.subject{color:#53647a;font-size:.8rem}
.subject{margin-top:32px}
h3{font-size:1.7rem;letter-spacing:-.04em;margin:2px 0 18px}
.entry{border-top:1px solid #e2e8f0;padding:12px 0;font-size:.93rem}
.entry strong{color:#095bbd}
.action,.links button:first-child{background:#075fc8;color:white}
.action{width:100%;margin-top:16px}
.action:hover,.links button:first-child:hover{background:#064b9a}
fieldset{margin:0;padding:0;border:0}
label{display:block;cursor:pointer;padding:6px 0;accent-color:#1878ec}
.demo p{text-align:center;max-width:35ch;min-height:4.8em;text-wrap:balance}
.links{flex-wrap:wrap}
.links button:last-child{border:1px solid #bbc9de}
.links button:last-child:hover{background:#eaf3ff}
@media(max-width:840px){
  .exam{grid-template-columns:minmax(0,1fr)}
  .demo{grid-area:auto;padding:24px 12px;gap:20px}
  .links{justify-content:center}
  .paper{padding:20px}
  .modes button,.links button{padding-inline:10px}
  .mast{flex-wrap:wrap}
}
</style>
