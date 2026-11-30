<template>
  <TopBar />
  <SiteNav />
  <main id="site-content">
    <div class="reward-page">
      <div class="reward-hero">
        <div class="wrap">
          <div class="eyebrow">Insentif Publikasi</div>
          <h1>Reward Jurnal</h1>
          <p>Ajukan reward (insentif) untuk publikasi jurnal, buku, HAKI, dan seminar Anda secara online.</p>
          <a v-if="pengumumanUrl" :href="pengumumanUrl" class="btn rp-hero-dl" download>⬇ Pengumuman</a>
        </div>
      </div>

      <div class="wrap reward-wrap">
        <div id="primary" class="content-area">
          <div class="entry-content reward-shell">

            <!-- ══ Kata Pengantar ══ -->
            <div class="rw-intro">
              <p>Yth. Bpk/Ibu Dosen Institut Teknologi Sawit Indonesia.</p>
              <p>Berikut formulir Dokumentasi Publikasi Artikel, Buku, HAKI, dan Seminar dari aktivitas Penelitian dan atau Pengabdian Kepada Masyarakat yang dipublikasi atau diperoleh pada Tahun 2026. Publikasi yang diisi pada formulir ini telah sudah disubmit atau disinkron di platform SINTA. Publikasi berupa Buku mohon menyerahkan hardcopy kepada LPPM ITSI. Terima kasih.</p>
            </div>

            <!-- ══ Status periode pengajuan ══ -->
            <div v-if="periodLoading" class="rw-card rw-center">Memuat status pengajuan…</div>
            <div v-else-if="!periodOpen" class="rw-card rw-closed">
              <div class="rw-closed-icon">⏳</div>
              <h2>Pengajuan Ditutup</h2>
              <p>{{ periodMsg }}</p>
            </div>

            <!-- ══ Stepper ══ -->
            <template v-else>
            <ol class="rw-steps">
              <li v-for="(s, i) in stepLabels" :key="s" :class="{ active: i === step, done: i < step }">
                <span class="rw-step-num">{{ i < step ? '✓' : i + 1 }}</span>
                <span class="rw-step-label">{{ s }}</span>
              </li>
            </ol>

            <!-- ══ Success ══ -->
            <div v-if="success" class="rw-card rw-success">
              <div class="rw-success-icon">✓</div>
              <h2>Pengajuan Berhasil Dikirim</h2>
              <p>
                Terima kasih. Pengajuan Reward Jurnal Anda telah kami terima.
                Tim LP2M akan melakukan verifikasi dan menghubungi Anda melalui WhatsApp.
              </p>
              <button class="btn btn-primary" @click="resetAll">Ajukan Karya Lain</button>
            </div>

            <!-- ══ Form wizard ══ -->
            <div v-else class="rw-card">
              <!-- STEP 0: Data Diri -->
              <div v-if="step === 0">
                <h2 class="rw-title">Data Diri</h2>
                <p class="rw-sub">Lengkapi identitas pengusul. Kolom bertanda <span style="color:var(--rust)">*</span> wajib diisi.</p>
                <div class="form-grid">
                  <TextField id="rw-nama" v-model="form.nama_dosen" label="Nama Dosen" placeholder="Dr. Nama Lengkap, M.Pd." required :error="stepErrors.nama_dosen" :invalid="!!stepErrors.nama_dosen" />
                  <TextField id="rw-wa" v-model="form.no_whatsapp" type="tel" label="Nomor HP / WhatsApp" placeholder="08xxxxxxxxxx" required :error="stepErrors.no_whatsapp" :invalid="!!stepErrors.no_whatsapp" />
                </div>
              </div>

              <!-- STEP 1: Artikel / Jurnal -->
              <div v-else-if="step === 1">
                <h2 class="rw-title">Artikel / Jurnal</h2>
                <p class="rw-sub">Boleh mengisi lebih dari satu artikel. Kolom bertanda <span style="color:var(--rust)">*</span> wajib diisi.</p>
                <RewardRepeatList
                  section-key="artikel"
                  title="Artikel"
                  :items="form.artikel"
                  :fields="FIELDS.artikel"
                  :errors="stepErrors"
                  :chip-options="chipOptions"
                  :max-items="limits.maxArtikel"
                  @add="addRow('artikel')"
                  @remove="(i: number) => removeRow('artikel', i)"
                  @update-field="(p) => onUpdateField('artikel', p)"
                  @chip-create="(p) => onCreateChip('artikel', p)"
                  @file="(p) => onRowFile('artikel', p)"
                />
                <p class="rw-item-hint">
                  Maksimal {{ limits.maxArtikel }} artikel per pengajuan · total berkas terpilih:
                  {{ totalFilesCount }} / {{ limits.maxTotalFiles }}
                </p>
                <div v-if="stepErrors.artikel" class="rw-error">{{ stepErrors.artikel }}</div>
              </div>

              <!-- STEP 2: Buku -->
              <div v-else-if="step === 2">
                <h2 class="rw-title">Buku</h2>
                <p class="rw-sub">Boleh mengisi lebih dari satu buku. Kolom bertanda <span style="color:var(--rust)">*</span> wajib diisi.</p>
                <RewardRepeatList
                  section-key="buku"
                  title="Buku"
                  :items="form.buku"
                  :fields="FIELDS.buku"
                  :errors="stepErrors"
                  :chip-options="chipOptions"
                  :max-items="limits.maxArtikel"
                  @add="addRow('buku')"
                  @remove="(i: number) => removeRow('buku', i)"
                  @update-field="(p) => onUpdateField('buku', p)"
                  @chip-create="(p) => onCreateChip('buku', p)"
                  @file="(p) => onRowFile('buku', p)"
                />
                <p class="rw-item-hint">Maksimal {{ limits.maxArtikel }} buku per pengajuan.</p>
                <div v-if="stepErrors.buku" class="rw-error">{{ stepErrors.buku }}</div>
              </div>

              <!-- STEP 3: HAKI -->
              <div v-else-if="step === 3">
                <h2 class="rw-title">HAKI</h2>
                <p class="rw-sub">Boleh mengisi lebih dari satu HAKI. Kolom bertanda <span style="color:var(--rust)">*</span> wajib diisi.</p>
                <RewardRepeatList
                  section-key="haki"
                  title="HAKI"
                  :items="form.haki"
                  :fields="FIELDS.haki"
                  :errors="stepErrors"
                  :chip-options="chipOptions"
                  :max-items="limits.maxArtikel"
                  @add="addRow('haki')"
                  @remove="(i: number) => removeRow('haki', i)"
                  @update-field="(p) => onUpdateField('haki', p)"
                  @chip-create="(p) => onCreateChip('haki', p)"
                  @file="(p) => onRowFile('haki', p)"
                />
                <p class="rw-item-hint">Maksimal {{ limits.maxArtikel }} HAKI per pengajuan.</p>
                <div v-if="stepErrors.haki" class="rw-error">{{ stepErrors.haki }}</div>
              </div>

              <!-- STEP 4: Seminar -->
              <div v-else-if="step === 4">
                <h2 class="rw-title">Seminar</h2>
                <p class="rw-sub">Opsional. Isi bila Anda memiliki riwayat sebagai pemateri seminar — boleh lebih dari satu.</p>
                <RewardRepeatList
                  section-key="seminar"
                  title="Seminar"
                  :items="form.seminar"
                  :fields="FIELDS.seminar"
                  :errors="stepErrors"
                  :chip-options="chipOptions"
                  :max-items="limits.maxArtikel"
                  allow-empty
                  @add="addRow('seminar')"
                  @remove="(i: number) => removeRow('seminar', i)"
                  @update-field="(p) => onUpdateField('seminar', p)"
                  @chip-create="(p) => onCreateChip('seminar', p)"
                  @file="(p) => onRowFile('seminar', p)"
                />
                <p v-if="!form.seminar.length" class="rw-item-hint">Belum ada seminar. Klik "+ Tambah Seminar" bila ada.</p>
                <p v-else class="rw-item-hint">Maksimal {{ limits.maxArtikel }} seminar per pengajuan.</p>
                <div v-if="stepErrors.seminar" class="rw-error">{{ stepErrors.seminar }}</div>
              </div>

              <!-- STEP 5: Review -->
              <div v-else-if="step === 5">
                <h2 class="rw-title">Periksa Kembali</h2>
                <p class="rw-sub">Pastikan data yang sudah Anda isi benar sebelum dikirim.</p>
                <dl class="rw-review">
                  <div><dt>Nama Dosen</dt><dd>{{ form.nama_dosen || '—' }}</dd></div>
                  <div><dt>No. WhatsApp</dt><dd>{{ form.no_whatsapp || '—' }}</dd></div>

                  <template v-for="s in reviewSections" :key="`rev-${s.key}`">
                    <div v-if="s.rows.length" class="rw-review-sec">{{ s.label }} ({{ s.rows.length }})</div>
                    <div v-for="(row, i) in s.rows" :key="`rev-${s.key}-${i}`" class="rw-review-item">
                      <div class="rw-review-item-head">{{ s.title }} {{ i + 1 }}</div>
                      <div v-for="r in row" :key="r.label"><dt>{{ r.label }}</dt><dd>{{ r.value }}</dd></div>
                    </div>
                  </template>
                </dl>
                <div v-if="submitError" class="rw-error">{{ submitError }}</div>
              </div>

              <!-- ══ Nav buttons ══ -->
              <div class="rw-nav">
                <button v-if="step > 0" type="button" class="btn btn-outline" @click="prevStep">← Sebelumnya</button>
                <span v-else></span>
                <button v-if="step < 5" type="button" class="btn btn-primary" @click="nextStep">Berikutnya →</button>
                <button v-else type="button" class="btn btn-primary" :disabled="submitting" @click="submit">
                  {{ submitting ? 'Mengirim...' : 'Kirim Pengajuan' }}
                </button>
              </div>
            </div>
            </template>
          </div>
        </div>
      </div>
    </div>
  </main>
  <SiteFooter />
</template>

<script setup lang="ts">
import { reactive, ref, computed, onMounted } from 'vue'
import { SITE } from '@/data'
import TopBar from '@/components/TopBar.vue'
import SiteNav from '@/components/SiteNav.vue'
import SiteFooter from '@/components/SiteFooter.vue'
import TextField from '@/components/TextField.vue'
import RewardRepeatList from '@/components/RewardRepeatList.vue'
import type { RewardField } from '@/components/RewardRepeatList.vue'
import type { ChipOption } from '@/components/ChipSelect.vue'

const base = SITE.apiBase.replace('/wp/v2', '')

const stepLabels = ['Data Diri', 'Artikel / Jurnal', 'Buku', 'HAKI', 'Seminar', 'Review']
const step = ref(0)

/** Batas artikel/buku/HAKI/seminar per pengajuan (default; server menimpa). */
const MAX_ITEMS_DEFAULT = 10

/** Batas dari server: jumlah baris & total berkas per kiriman. */
const limits = reactive({
  maxArtikel: MAX_ITEMS_DEFAULT,
  maxTotalFiles: 20,
})

type SectionKey = 'artikel' | 'buku' | 'haki' | 'seminar'

/** Metadata seksi: label, judul kartu, wajib/tidak, dan taxonomy kategori. */
const SECTIONS: Record<SectionKey, { label: string; title: string; required: boolean; tax: string }> = {
  artikel: { label: 'Artikel / Jurnal', title: 'Artikel', required: true, tax: 'kategori_jurnal' },
  buku: { label: 'Buku', title: 'Buku', required: true, tax: 'kategori_buku' },
  haki: { label: 'HAKI', title: 'HAKI', required: true, tax: 'kategori_haki' },
  seminar: { label: 'Seminar', title: 'Seminar', required: false, tax: 'kategori_seminar' },
}

const SECTION_KEYS: SectionKey[] = ['artikel', 'buku', 'haki', 'seminar']

const PDF_ACCEPT = '.pdf,application/pdf'
const IMAGE_ACCEPT = '.pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png'

/** Definisi field tiap seksi (dipakai render + validasi + FormData). */
const FIELDS: Record<SectionKey, RewardField[]> = {
  artikel: [
    { key: 'judul', label: 'Judul Artikel', type: 'text', placeholder: 'Judul lengkap artikel', required: true },
    { key: 'url', label: 'URL Artikel', type: 'url', placeholder: 'https://doi.org/...', required: true },
    { key: 'kategori_jurnal_id', label: 'Kategori Jurnal', type: 'chip', tax: 'kategori_jurnal', required: true },
    { key: 'file_artikel', label: 'File Artikel', type: 'file', multiple: true, maxFiles: 5, kind: 'pdf', accept: PDF_ACCEPT, hint: 'PDF, maks 5 file, 10 MB per file.', required: true, slot: 'artikel' },
    { key: 'file_proposal_artikel', label: 'File Proposal Penelitian dari Artikel', type: 'file', multiple: true, maxFiles: 5, kind: 'pdf', accept: PDF_ACCEPT, hint: 'PDF, sampai 5 file, 10 MB per file.', required: true, slot: 'proposal' },
    { key: 'bukti_bayar', label: 'Bukti Bayar (jika bayar)', type: 'file', kind: 'any', accept: IMAGE_ACCEPT, hint: 'PDF/gambar, maks 10 MB (opsional).', slot: 'bukti' },
  ],
  buku: [
    { key: 'judul', label: 'Judul Buku', type: 'text', placeholder: 'Judul lengkap buku', required: true },
    { key: 'url', label: 'URL Buku', type: 'url', placeholder: 'https://...', required: true },
    { key: 'kategori_buku_id', label: 'Kategori Buku', type: 'chip', tax: 'kategori_buku', required: true },
    { key: 'cover_depan_buku', label: 'Cover Depan Buku', type: 'file', kind: 'pdf', accept: PDF_ACCEPT, hint: '1 file PDF, maks 10 MB.', required: true, slot: 'cover' },
    { key: 'halaman_isbn', label: 'Halaman ISBN', type: 'file', kind: 'any', accept: IMAGE_ACCEPT, hint: '1 file PDF/gambar, maks 10 MB.', required: true, slot: 'isbn' },
    { key: 'bukti_bayar_buku', label: 'Bukti Bayar Biaya Penerbitan Buku', type: 'file', kind: 'any', accept: IMAGE_ACCEPT, hint: 'PDF/gambar, maks 10 MB (opsional).', slot: 'bukti' },
  ],
  haki: [
    { key: 'judul', label: 'Judul HAKI (lengkap)', type: 'text', placeholder: 'Tulis judul pada HAKI secara lengkap', required: true },
    { key: 'nomor_dokumen', label: 'Nomor Dokumen / Sertifikat HAKI', type: 'text', placeholder: 'EC00xxxxxxxx', required: true },
    { key: 'kategori_haki_id', label: 'Kategori HAKI', type: 'chip', tax: 'kategori_haki', required: true },
    { key: 'sertifikat_haki', label: 'Sertifikat HAKI', type: 'file', kind: 'any', accept: IMAGE_ACCEPT, hint: 'PDF/gambar, maks 10 MB.', required: true, slot: 'sertifikat' },
    { key: 'bukti_bayar_haki', label: 'Bukti Pembayaran Biaya Penerbitan HAKI', type: 'file', kind: 'any', accept: IMAGE_ACCEPT, hint: 'PDF/gambar, maks 10 MB (opsional).', slot: 'bukti' },
  ],
  seminar: [
    { key: 'penyelenggara', label: 'Penyelenggara Seminar', type: 'text', placeholder: 'Nama penyelenggara' },
    { key: 'judul_paper', label: 'Judul Paper Seminar', type: 'text', placeholder: 'Judul paper/makalah' },
    { key: 'kategori_seminar_id', label: 'Kategori Seminar', type: 'chip', tax: 'kategori_seminar' },
    { key: 'sertifikat_pemateri', label: 'Sertifikat sebagai Pemateri Seminar', type: 'file', kind: 'any', accept: IMAGE_ACCEPT, hint: 'PDF/gambar, maks 10 MB.', slot: 'sertifikat' },
    { key: 'dokumentasi_seminar', label: 'Dokumentasi Seminar', type: 'file', kind: 'any', accept: IMAGE_ACCEPT, hint: 'PDF/gambar, maks 10 MB.', slot: 'dokumentasi' },
  ],
}

/** Satu baris kosong sesuai definisi field seksi. */
function blankRow(section: SectionKey): Record<string, any> {
  const row: Record<string, any> = {}
  for (const f of FIELDS[section]) {
    if (f.type === 'chip') {
      row[f.key] = ''
      row[`${f.tax}_new`] = ''
    } else if (f.type === 'file') {
      row[f.key] = f.multiple ? [] : null
    } else {
      row[f.key] = ''
    }
  }
  return row
}

const form = reactive({
  nama_dosen: '',
  no_whatsapp: '',
  artikel: [blankRow('artikel')],
  buku: [blankRow('buku')],
  haki: [blankRow('haki')],
  seminar: [] as Record<string, any>[],
})

const stepErrors = reactive<Record<string, string>>({})
const submitError = ref('')
const submitting = ref(false)
const success = ref(false)
const loadingCats = ref(true)
const periodOpen = ref(true)
const periodMsg = ref('')
const periodLoading = ref(true)

/** Total berkas yang akan dikirim, dibatasi `max_file_uploads` server. */
const totalFilesCount = computed(() => {
  let total = 0
  for (const section of SECTION_KEYS) {
    for (const row of form[section] as Record<string, any>[]) {
      for (const f of FIELDS[section]) {
        if (f.type !== 'file') continue
        const v = row[f.key]
        total += Array.isArray(v) ? v.length : (v ? 1 : 0)
      }
    }
  }
  return total
})

// ── Kategori dinamis dari taxonomy ──
const categories = reactive<Record<string, { id: number; name: string; slug: string }[]>>({
  kategori_jurnal: [],
  kategori_buku: [],
  kategori_haki: [],
  kategori_seminar: [],
})

function catOptions(tax: string): ChipOption[] {
  return (categories[tax] || []).map((t) => ({ label: t.name, value: t.id }))
}
function catName(tax: string, id: number | ''): string {
  if (id === '') return '—'
  const t = (categories[tax] || []).find((x) => x.id === id)
  return t ? t.name : '—'
}

const chipOptions = computed<Record<string, ChipOption[]>>(() => ({
  kategori_jurnal: catOptions('kategori_jurnal'),
  kategori_buku: catOptions('kategori_buku'),
  kategori_haki: catOptions('kategori_haki'),
  kategori_seminar: catOptions('kategori_seminar'),
}))

// ── Baris repeater ──
function addRow(section: SectionKey) {
  if (form[section].length >= limits.maxArtikel) return
  form[section].push(blankRow(section))
}

function removeRow(section: SectionKey, index: number) {
  const meta = SECTIONS[section]
  if (!meta.required && form[section].length <= 1) {
    form[section].splice(index, 1)
  } else if (form[section].length > 1) {
    form[section].splice(index, 1)
  } else {
    return
  }
  clearSectionErrors(section)
}

function onUpdateField(section: SectionKey, payload: { index: number; key: string; value: any }) {
  const row = form[section][payload.index]
  if (!row) return
  row[payload.key] = payload.value
  // Memilih chip membatalkan nama kategori manual baris itu.
  if (payload.value !== '' && /_id$/.test(payload.key)) {
    row[payload.key.replace(/_id$/, '_new')] = ''
  }
}

function onCreateChip(section: SectionKey, payload: { index: number; tax: string; name: string }) {
  const row = form[section][payload.index]
  if (!row) return
  row[`${payload.tax}_new`] = payload.name
  row[`${payload.tax}_id`] = ''
  delete stepErrors[`${section}.${payload.index}.${payload.tax}_id`]
}

function validateFile(file: File, kind: 'pdf' | 'any', label: string): string {
  if (file.size > 10 * 1024 * 1024) return `${label} maksimal 10 MB.`
  if (kind === 'pdf') {
    if (file.type !== 'application/pdf' && !file.name.toLowerCase().endsWith('.pdf')) return `${label} harus PDF.`
  } else {
    const ok = file.type.startsWith('image/') || file.type === 'application/pdf'
    if (!ok) return `${label} harus PDF atau gambar (JPG/PNG).`
  }
  return ''
}

function onRowFile(section: SectionKey, payload: { index: number; key: string; event: Event }) {
  const row = form[section][payload.index]
  if (!row) return
  const field = FIELDS[section].find((f) => f.key === payload.key)
  if (!field) return

  const input = payload.event.target as HTMLInputElement
  const files = Array.from(input.files || [])
  const errKey = `${section}.${payload.index}.${payload.key}`

  if (field.multiple) {
    const max = field.maxFiles ?? 5
    if (files.length > max) {
      stepErrors[errKey] = `Maksimal ${max} file.`
      input.value = ''
      return
    }
    for (const f of files) {
      const err = validateFile(f, field.kind ?? 'any', field.label)
      if (err) {
        stepErrors[errKey] = err
        input.value = ''
        return
      }
    }
    stepErrors[errKey] = ''
    row[payload.key] = files
    return
  }

  const file = files[0] || null
  if (!file) {
    row[payload.key] = null
    return
  }
  const err = validateFile(file, field.kind ?? 'any', field.label)
  if (err) {
    stepErrors[errKey] = err
    input.value = ''
    return
  }
  stepErrors[errKey] = ''
  row[payload.key] = file
}

async function loadCategories() {
  loadingCats.value = true
  try {
    const res = await fetch(`${base}/lp2m/v1/reward-jurnal/categories`)
    if (!res.ok) return
    const data = await res.json()
    for (const tax of Object.keys(categories)) {
      if (Array.isArray(data[tax])) categories[tax] = data[tax]
    }
    // Batas dari server (max_file_uploads PHP membatasi total berkas per kiriman).
    if (data?.limits) {
      const maxItems = Number(data.limits.max_artikel)
      if (Number.isFinite(maxItems) && maxItems > 0) limits.maxArtikel = maxItems
      const maxTotal = Number(data.limits.max_total_files)
      if (Number.isFinite(maxTotal) && maxTotal > 0) limits.maxTotalFiles = maxTotal
    }
  } catch {
    // fallback: kategori kosong
  } finally {
    loadingCats.value = false
  }
}
onMounted(() => { loadCategories(); loadPeriod(); loadPengumuman() })

// ── File pengumuman (Settings → Dokumen) ──
const pengumumanUrl = ref('')
async function loadPengumuman() {
  try {
    const res = await fetch(`${base}/lp2m/v1/settings/dokumen`)
    if (!res.ok) return
    const data = await res.json()
    pengumumanUrl.value = data?.pengumuman_url || ''
  } catch { /* tombol tetap tersembunyi */ }
}

// ── Periode pengajuan (open/closed) ──
async function loadPeriod() {
  periodLoading.value = true
  try {
    const res = await fetch(`${base}/lp2m/v1/reward-jurnal/period`)
    if (!res.ok) return
    const data = await res.json().catch(() => ({}))
    periodOpen.value = !!data.open
    periodMsg.value = data.message || ''
  } catch {
    // default: terbuka
  } finally {
    periodLoading.value = false
  }
}

// ── Validation ──
function clearStepErrors() {
  Object.keys(stepErrors).forEach((k) => delete stepErrors[k])
  submitError.value = ''
}

function clearSectionErrors(section: SectionKey) {
  Object.keys(stepErrors)
    .filter((k) => k === section || k.startsWith(`${section}.`))
    .forEach((k) => delete stepErrors[k])
}

function validateDataDiri(): boolean {
  let ok = true
  if (!form.nama_dosen.trim()) { stepErrors.nama_dosen = 'Wajib diisi.'; ok = false }
  if (!form.no_whatsapp.trim()) { stepErrors.no_whatsapp = 'Wajib diisi.'; ok = false }
  return ok
}

function validateSection(section: SectionKey): boolean {
  const meta = SECTIONS[section]
  const rows = form[section] as Record<string, any>[]
  let ok = true

  if (meta.required && rows.length === 0) {
    stepErrors[section] = `Minimal satu ${meta.label.toLowerCase()} wajib diisi.`
    return false
  }
  if (rows.length > limits.maxArtikel) {
    stepErrors[section] = `Maksimal ${limits.maxArtikel} ${meta.label.toLowerCase()} per pengajuan.`
    return false
  }
  if (totalFilesCount.value > limits.maxTotalFiles) {
    stepErrors[section] = `Total berkas ${totalFilesCount.value} melebihi batas server (${limits.maxTotalFiles}). Kurangi jumlah file.`
    return false
  }

  rows.forEach((row, i) => {
    for (const f of FIELDS[section]) {
      if (f.type === 'text' || f.type === 'url') {
        if (f.required && !String(row[f.key] ?? '').trim()) {
          stepErrors[`${section}.${i}.${f.key}`] = 'Wajib diisi.'
          ok = false
        }
      } else if (f.type === 'chip') {
        if (meta.required && row[f.key] === '' && !String(row[`${f.tax}_new`] ?? '').trim()) {
          stepErrors[`${section}.${i}.${f.key}`] = 'Wajib dipilih atau diisi.'
          ok = false
        }
      } else if (f.type === 'file') {
        const v = row[f.key]
        const count = Array.isArray(v) ? v.length : (v ? 1 : 0)
        if (f.required && count === 0) {
          stepErrors[`${section}.${i}.${f.key}`] = 'Wajib diunggah.'
          ok = false
        }
      }
    }
  })

  return ok
}

function validateStep(s: number): boolean {
  if (s === 0) return validateDataDiri()
  if (s === 1) return validateSection('artikel')
  if (s === 2) return validateSection('buku')
  if (s === 3) return validateSection('haki')
  if (s === 4) return validateSection('seminar')
  return true
}

function nextStep() {
  clearStepErrors()
  if (validateStep(step.value)) step.value++
}

function prevStep() {
  clearStepErrors()
  if (step.value > 0) step.value--
}

// ── Review: baris tampilan per seksi ──
function reviewRows(section: SectionKey, row: Record<string, any>): Array<{ label: string; value: string }> {
  const out: Array<{ label: string; value: string }> = []
  for (const f of FIELDS[section]) {
    if (f.type === 'text' || f.type === 'url') {
      out.push({ label: f.label, value: String(row[f.key] ?? '') || '—' })
    } else if (f.type === 'chip') {
      const manual = String(row[`${f.tax}_new`] ?? '')
      out.push({ label: f.label, value: manual || catName(f.tax || '', row[f.key]) })
    } else if (f.type === 'file') {
      const v = row[f.key]
      const names = Array.isArray(v) ? v.map((x: File) => x.name).join(', ') : (v ? v.name : '')
      if (f.required || names) out.push({ label: f.label, value: names || '—' })
    }
  }
  return out
}

const reviewSections = computed(() =>
  SECTION_KEYS.map((key) => ({
    key,
    label: SECTIONS[key].label,
    title: SECTIONS[key].title,
    rows: (form[key] as Record<string, any>[]).map((row) => reviewRows(key, row)),
  })),
)

// ── Submit ──
async function submit() {
  if (submitting.value) return
  clearStepErrors()
  const checks = [
    validateDataDiri(),
    validateSection('artikel'),
    validateSection('buku'),
    validateSection('haki'),
    validateSection('seminar'),
  ]
  const firstFail = checks.findIndex((ok) => !ok)
  if (firstFail !== -1) {
    step.value = firstFail
    return
  }
  submitting.value = true

  try {
    const fd = new FormData()
    fd.append('nama_dosen', form.nama_dosen.trim())
    fd.append('no_whatsapp', form.no_whatsapp.trim())

    // ── Baris per seksi + berkas per baris ──
    for (const section of SECTION_KEYS) {
      ;(form[section] as Record<string, any>[]).forEach((row, i) => {
        for (const f of FIELDS[section]) {
          if (f.type === 'text' || f.type === 'url') {
            fd.append(`${section}[${i}][${f.key}]`, String(row[f.key] ?? '').trim())
          } else if (f.type === 'chip') {
            const tax = f.tax || ''
            if (row[f.key] !== '') fd.append(`${section}[${i}][${tax}_id]`, String(row[f.key]))
            const manual = String(row[`${tax}_new`] ?? '').trim()
            if (manual) fd.append(`${section}[${i}][${tax}_new]`, manual)
          } else if (f.type === 'file') {
            const slot = f.slot || f.key
            const v = row[f.key]
            if (f.multiple) {
              for (const file of (v || []) as File[]) {
                fd.append(`${section}_files[${i}][${slot}][]`, file, file.name)
              }
            } else if (v) {
              fd.append(`${section}_files[${i}][${slot}]`, v as File, (v as File).name)
            }
          }
        }
      })
    }

    const res = await fetch(`${base}/lp2m/v1/reward-jurnal`, { method: 'POST', body: fd })
    const data = await res.json().catch(() => ({}))
    if (res.ok && data.success) {
      success.value = true
      window.scrollTo({ top: 0, behavior: 'smooth' })
    } else {
      if (data.errors && typeof data.errors === 'object') {
        Object.keys(data.errors).forEach((k) => { stepErrors[k] = data.errors[k] })
        // Error pada baris seksi → kembali ke langkah seksi tersebut.
        const failedSection = SECTION_KEYS.find((s) => Object.keys(data.errors).some((k) => k === s || k.startsWith(`${s}.`)))
        if (failedSection) {
          step.value = SECTION_KEYS.indexOf(failedSection) + 1
          stepErrors[failedSection] = data.message || `Periksa kembali data ${SECTIONS[failedSection].label}.`
        }
      }
      submitError.value = data.message || 'Pengajuan gagal dikirim. Periksa kembali data Anda.'
    }
  } catch (e: any) {
    submitError.value = e?.message || 'Tidak dapat terhubung ke server.'
  } finally {
    submitting.value = false
  }
}

function resetAll() {
  form.nama_dosen = ''
  form.no_whatsapp = ''
  form.artikel = [blankRow('artikel')]
  form.buku = [blankRow('buku')]
  form.haki = [blankRow('haki')]
  form.seminar = []
  step.value = 0
  success.value = false
  clearStepErrors()
}
</script>

<style scoped>
.reward-page { padding-bottom: 80px; }
.reward-hero {
  background: linear-gradient(135deg, var(--green-800), var(--green-900));
  color: #fff;
  padding: 72px 0 56px;
  margin-bottom: 40px;
}
.reward-hero .eyebrow { color: var(--gold-soft); }
.reward-hero .eyebrow::before { background: var(--gold-soft); }
.reward-hero h1 { color: #fff; font-size: 2.4rem; margin-bottom: 10px; }
.reward-hero p { color: var(--green-100); max-width: 52ch; }
.rp-hero-dl {
  display: inline-flex; align-items: center; gap: 8px;
  margin-top: 16px; padding: 10px 20px; border-radius: 8px;
  background: transparent; border: 1.5px solid var(--gold-soft);
  color: var(--gold-soft); font-weight: 600; text-decoration: none;
}
.rp-hero-dl:hover { background: rgba(255, 255, 255, 0.12); color: #fff; border-color: #fff; }

.reward-shell { max-width: 760px; margin: 0 auto; }

.rw-steps {
  display: flex;
  list-style: none;
  margin: 0 0 24px;
  padding: 0;
  gap: 6px;
  flex-wrap: wrap;
}
.rw-steps li {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  background: var(--paper-2, #e8ecdd);
  border-radius: 6px;
  color: var(--ink-soft);
  font-size: 0.78rem;
  white-space: nowrap;
  flex: 1 1 auto;
}
.rw-steps li.active { background: var(--green-800); color: #fff; }
.rw-steps li.done { background: var(--green-100); color: var(--green-800); }
.rw-step-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 22px; height: 22px;
  border-radius: 50%;
  background: rgba(0,0,0,0.08);
  font-weight: 700;
  flex-shrink: 0;
}
.rw-steps li.active .rw-step-num { background: rgba(255,255,255,0.25); }

.rw-card {
  background: var(--card, #fbfaf5);
  border: 1px solid var(--paper-2, #e8ecdd);
  border-radius: 8px;
  padding: 28px;
}
.rw-title { font-size: 1.4rem; margin-bottom: 4px; }
.rw-sub { color: var(--ink-soft); font-size: 0.9rem; margin-bottom: 20px; }

.rw-intro {
  margin-bottom: 24px;
  padding: 18px 20px;
  background: var(--paper-2, #eef2e3);
  border-left: 4px solid var(--green-800);
  border-radius: 8px;
  color: var(--ink);
  font-size: 0.95rem;
  line-height: 1.7;
}
.rw-intro p { margin: 0 0 10px; }
.rw-intro p:last-child { margin-bottom: 0; }

.rw-center { text-align: center; color: var(--ink-soft); padding: 32px 20px; }

.rw-closed { text-align: center; padding: 44px 28px; }
.rw-closed-icon {
  width: 64px; height: 64px; margin: 0 auto 18px;
  border-radius: 50%;
  background: #fdf1ee;
  color: var(--rust, #9b4224);
  font-size: 2rem; line-height: 64px;
}
.rw-closed h2 { margin-bottom: 10px; }
.rw-closed p { color: var(--ink-soft); max-width: 46ch; margin: 0 auto; }

.form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
@media (max-width: 620px) { .form-grid { grid-template-columns: 1fr; } }

.rw-item-hint {
  margin: 8px 0 0;
  font-size: 0.75rem;
  color: var(--ink-soft);
}

.rw-error {
  margin-top: 14px;
  padding: 10px 14px;
  background: #fdf1ee;
  border: 1px solid #f0c4b8;
  border-radius: 6px;
  color: var(--rust, #9b4224);
  font-size: 0.84rem;
}

.rw-review { margin: 0 0 8px; display: flex; flex-direction: column; }
.rw-review > div:not(.rw-review-sec):not(.rw-review-item) {
  display: flex;
  gap: 12px;
  padding: 9px 0;
  border-bottom: 1px solid var(--paper-2, #e8ecdd);
}
.rw-review dt { flex: 0 0 160px; font-weight: 600; color: var(--green-800); }
.rw-review dd { margin: 0; color: var(--ink); word-break: break-word; }

/* Blok per baris pada langkah review. */
.rw-review-item {
  display: block;
  margin: 8px 0;
  padding: 10px 12px;
  border: 1px solid var(--paper-2, #e8ecdd);
  border-radius: 6px;
  background: #fff;
}
.rw-review-item-head {
  font-weight: 700;
  font-size: 0.78rem;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: var(--green-800);
  margin-bottom: 4px;
}
.rw-review-item > div:not(.rw-review-item-head) {
  display: flex;
  gap: 12px;
  padding: 6px 0;
  border-bottom: 1px dashed var(--paper-2, #e8ecdd);
}
.rw-review-item > div:last-child { border-bottom: 0; }
.rw-review-sec {
  font-weight: 700;
  color: var(--green-900);
  font-size: 0.85rem;
  padding: 14px 0 4px;
  margin-top: 8px;
  border-bottom: 2px solid var(--green-100);
}
@media (max-width: 520px) {
  .rw-review dt { flex-basis: 110px; }
  .rw-step-label { display: none; }
}

.rw-nav { display: flex; justify-content: space-between; align-items: center; margin-top: 24px; }

.rw-success { text-align: center; padding: 48px 28px; }
.rw-success-icon {
  width: 64px; height: 64px; margin: 0 auto 18px;
  border-radius: 50%;
  background: var(--green-100);
  color: var(--green-800);
  font-size: 2rem; line-height: 64px;
}
.rw-success h2 { margin-bottom: 10px; }
.rw-success p { color: var(--ink-soft); max-width: 46ch; margin: 0 auto 20px; }
</style>
