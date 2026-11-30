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

              <!-- STEP 1: Artikel / Jurnal (repeater — boleh lebih dari satu) -->
              <div v-else-if="step === 1">
                <h2 class="rw-title">Artikel / Jurnal</h2>
                <p class="rw-sub">Boleh mengisi lebih dari satu artikel. Kolom bertanda <span style="color:var(--rust)">*</span> wajib diisi.</p>

                <div v-for="(item, i) in form.artikel" :key="i" class="rw-item">
                  <div class="rw-item-head">
                    <strong>Artikel {{ i + 1 }}</strong>
                    <button v-if="form.artikel.length > 1" type="button" class="rw-item-remove" @click="removeArtikel(i)">✕ Hapus</button>
                  </div>

                  <div class="form-grid">
                    <TextField
                      :id="`rw-judul-artikel-${i}`"
                      v-model="item.judul"
                      label="Judul Artikel"
                      placeholder="Judul lengkap artikel"
                      full
                      required
                      :error="stepErrors[`artikel.${i}.judul`]"
                      :invalid="!!stepErrors[`artikel.${i}.judul`]"
                    />
                    <TextField
                      :id="`rw-url-artikel-${i}`"
                      v-model="item.url"
                      type="url"
                      label="URL Artikel"
                      placeholder="https://doi.org/..."
                      full
                      required
                      :error="stepErrors[`artikel.${i}.url`]"
                      :invalid="!!stepErrors[`artikel.${i}.url`]"
                    />
                    <div class="full">
                      <label class="chiplabel">Kategori Jurnal <span style="color:var(--rust)">*</span></label>
                      <ChipSelect
                        v-model="item.kategori_jurnal_id"
                        :options="catOptions('kategori_jurnal')"
                        label="Kategori Jurnal"
                        add-placeholder="Kategori tidak ada? Ketik nama baru…"
                        required
                        :error="stepErrors[`artikel.${i}.kategori_jurnal_id`]"
                        :invalid="!!stepErrors[`artikel.${i}.kategori_jurnal_id`]"
                        @create="(name) => createArtikelCategory(i, name)"
                        @update:modelValue="(v) => { if (v !== '') item.kategori_jurnal_new = '' }"
                      />
                      <p v-if="item.kategori_jurnal_new" class="rw-chip-new">Kategori baru: <strong>{{ item.kategori_jurnal_new }}</strong></p>
                    </div>
                    <FileField
                      :id="`rw-file-artikel-${i}`"
                      label="File Artikel"
                      hint="PDF, maks 5 file, 10 MB per file."
                      accept=".pdf,application/pdf"
                      multiple
                      full
                      required
                      :error="stepErrors[`artikel.${i}.file_artikel`]"
                      :invalid="!!stepErrors[`artikel.${i}.file_artikel`]"
                      @change="(e) => onArtikelFiles(e, i, 'file_artikel', 5, 'pdf')"
                    />
                    <FileField
                      :id="`rw-file-proposal-${i}`"
                      label="File Proposal Penelitian dari Artikel"
                      hint="PDF, sampai 5 file, 10 MB per file."
                      accept=".pdf,application/pdf"
                      multiple
                      full
                      required
                      :error="stepErrors[`artikel.${i}.file_proposal_artikel`]"
                      :invalid="!!stepErrors[`artikel.${i}.file_proposal_artikel`]"
                      @change="(e) => onArtikelFiles(e, i, 'file_proposal_artikel', 5, 'pdf')"
                    />
                    <FileField
                      :id="`rw-bukti-bayar-${i}`"
                      label="Bukti Bayar (jika bayar)"
                      hint="PDF/gambar, maks 10 MB (opsional)."
                      accept=".pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png"
                      full
                      :error="stepErrors[`artikel.${i}.bukti_bayar`]"
                      :invalid="!!stepErrors[`artikel.${i}.bukti_bayar`]"
                      @change="(e) => onArtikelSingle(e, i, 'bukti_bayar', 'any')"
                    />
                  </div>
                </div>

                <button type="button" class="btn btn-outline rw-add-item" :disabled="form.artikel.length >= limits.maxArtikel" @click="addArtikel">
                  + Tambah Artikel
                </button>
                <p class="rw-item-hint">
                  Maksimal {{ limits.maxArtikel }} artikel per pengajuan · total berkas terpilih:
                  {{ totalFilesCount }} / {{ limits.maxTotalFiles }}
                </p>
                <div v-if="stepErrors.artikel" class="rw-error">{{ stepErrors.artikel }}</div>
              </div>

              <!-- STEP 2: Buku -->
              <div v-else-if="step === 2">
                <h2 class="rw-title">Buku</h2>
                <p class="rw-sub">Lengkapi data buku Anda. Kolom bertanda <span style="color:var(--rust)">*</span> wajib diisi.</p>
                <div class="form-grid">
                  <TextField id="rw-judul-buku" v-model="form.judul_buku" label="Judul Buku" placeholder="Judul lengkap buku" full required :error="stepErrors.judul_buku" :invalid="!!stepErrors.judul_buku" />
                  <TextField id="rw-url-buku" v-model="form.url_buku" type="url" label="URL Buku" placeholder="https://..." full required :error="stepErrors.url_buku" :invalid="!!stepErrors.url_buku" />
                  <div class="full">
                    <label class="chiplabel">Kategori Buku <span style="color:var(--rust)">*</span></label>
                    <ChipSelect
                      v-model="form.kategori_buku_id"
                      :options="catOptions('kategori_buku')"
                      label="Kategori Buku"
                      add-placeholder="Kategori tidak ada? Ketik nama baru…"
                      required
                      :error="stepErrors.kategori_buku_id"
                      :invalid="!!stepErrors.kategori_buku_id"
                      @create="(name) => createCategory('kategori_buku', name)"
                      @update:modelValue="(v) => { if (v !== '') clearNewCategory('kategori_buku') }"
                    />
                  </div>
                  <FileField id="rw-cover" label="Cover Depan Buku" hint="1 file PDF, maks 10 MB." accept=".pdf,application/pdf" full required :error="stepErrors.cover_depan_buku" :invalid="!!stepErrors.cover_depan_buku" @change="(e) => onSingle(e, 'cover_depan_buku', 'pdf')" />
                  <FileField id="rw-isbn" label="Halaman ISBN" hint="1 file PDF/gambar, maks 10 MB." accept=".pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png" full required :error="stepErrors.halaman_isbn" :invalid="!!stepErrors.halaman_isbn" @change="(e) => onSingle(e, 'halaman_isbn', 'any')" />
                  <FileField id="rw-bayar-buku" label="Bukti Bayar Biaya Penerbitan Buku" hint="PDF/gambar, maks 10 MB (opsional)." accept=".pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png" full :error="stepErrors.bukti_bayar_buku" :invalid="!!stepErrors.bukti_bayar_buku" @change="(e) => onSingle(e, 'bukti_bayar_buku', 'any')" />
                </div>
              </div>

              <!-- STEP 3: HAKI -->
              <div v-else-if="step === 3">
                <h2 class="rw-title">HAKI</h2>
                <p class="rw-sub">Lengkapi data HAKI Anda. Kolom bertanda <span style="color:var(--rust)">*</span> wajib diisi.</p>
                <div class="form-grid">
                  <TextField id="rw-judul-haki" v-model="form.judul_haki" label="Judul HAKI (lengkap)" placeholder="Tulis judul pada HAKI secara lengkap" full required :error="stepErrors.judul_haki" :invalid="!!stepErrors.judul_haki" />
                  <TextField id="rw-no-haki" v-model="form.nomor_dokumen_haki" label="Nomor Dokumen / Sertifikat HAKI" placeholder="EC00xxxxxxxx" full required :error="stepErrors.nomor_dokumen_haki" :invalid="!!stepErrors.nomor_dokumen_haki" />
                  <div class="full">
                    <label class="chiplabel">Kategori HAKI <span style="color:var(--rust)">*</span></label>
                    <ChipSelect
                      v-model="form.kategori_haki_id"
                      :options="catOptions('kategori_haki')"
                      label="Kategori HAKI"
                      add-placeholder="Kategori tidak ada? Ketik nama baru…"
                      required
                      :error="stepErrors.kategori_haki_id"
                      :invalid="!!stepErrors.kategori_haki_id"
                      @create="(name) => createCategory('kategori_haki', name)"
                      @update:modelValue="(v) => { if (v !== '') clearNewCategory('kategori_haki') }"
                    />
                  </div>
                  <FileField id="rw-sert-haki" label="Sertifikat HAKI" hint="PDF/gambar, maks 10 MB." accept=".pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png" full required :error="stepErrors.sertifikat_haki" :invalid="!!stepErrors.sertifikat_haki" @change="(e) => onSingle(e, 'sertifikat_haki', 'any')" />
                  <FileField id="rw-bayar-haki" label="Bukti Pembayaran Biaya Penerbitan HAKI" hint="PDF/gambar, maks 10 MB (opsional)." accept=".pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png" full :error="stepErrors.bukti_bayar_haki" :invalid="!!stepErrors.bukti_bayar_haki" @change="(e) => onSingle(e, 'bukti_bayar_haki', 'any')" />
                </div>
              </div>

              <!-- STEP 4: Seminar -->
              <div v-else-if="step === 4">
                <h2 class="rw-title">Seminar</h2>
                <p class="rw-sub">Opsional. Isi bila Anda memiliki riwayat sebagai pemateri seminar.</p>
                <div class="form-grid">
                  <TextField id="rw-penyelenggara" v-model="form.penyelenggara_seminar" label="Penyelenggara Seminar" placeholder="Nama penyelenggara" full :error="stepErrors.penyelenggara_seminar" :invalid="!!stepErrors.penyelenggara_seminar" />
                  <TextField id="rw-judul-paper" v-model="form.judul_paper_seminar" label="Judul Paper Seminar" placeholder="Judul paper/makalah" full :error="stepErrors.judul_paper_seminar" :invalid="!!stepErrors.judul_paper_seminar" />
                  <div class="full">
                    <label class="chiplabel">Kategori Seminar</label>
                    <ChipSelect
                      v-model="form.kategori_seminar_id"
                      :options="catOptions('kategori_seminar')"
                      label="Kategori Seminar"
                      add-placeholder="Kategori tidak ada? Ketik nama baru…"
                      :error="stepErrors.kategori_seminar_id"
                      :invalid="!!stepErrors.kategori_seminar_id"
                      @create="(name) => createCategory('kategori_seminar', name)"
                      @update:modelValue="(v) => { if (v !== '') clearNewCategory('kategori_seminar') }"
                    />
                  </div>
                  <FileField id="rw-sert-pemateri" label="Sertifikat sebagai Pemateri Seminar" hint="PDF/gambar, maks 10 MB." accept=".pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png" full :error="stepErrors.sertifikat_pemateri" :invalid="!!stepErrors.sertifikat_pemateri" @change="(e) => onSingle(e, 'sertifikat_pemateri', 'any')" />
                  <FileField id="rw-dokumentasi" label="Dokumentasi Seminar" hint="PDF/gambar, maks 10 MB." accept=".pdf,.jpg,.jpeg,.png,application/pdf,image/jpeg,image/png" full :error="stepErrors.dokumentasi_seminar" :invalid="!!stepErrors.dokumentasi_seminar" @change="(e) => onSingle(e, 'dokumentasi_seminar', 'any')" />
                </div>
              </div>

              <!-- STEP 5: Review -->
              <div v-else-if="step === 5">
                <h2 class="rw-title">Periksa Kembali</h2>
                <p class="rw-sub">Pastikan data yang sudah Anda isi benar sebelum dikirim.</p>
                <dl class="rw-review">
                  <div><dt>Nama Dosen</dt><dd>{{ form.nama_dosen || '—' }}</dd></div>
                  <div><dt>No. WhatsApp</dt><dd>{{ form.no_whatsapp || '—' }}</dd></div>

                  <div class="rw-review-sec">Artikel / Jurnal ({{ form.artikel.length }})</div>
                  <div v-for="(item, i) in form.artikel" :key="`rev-artikel-${i}`" class="rw-review-item">
                    <div class="rw-review-item-head">Artikel {{ i + 1 }}</div>
                    <div><dt>Judul Artikel</dt><dd>{{ item.judul || '—' }}</dd></div>
                    <div><dt>URL</dt><dd>{{ item.url || '—' }}</dd></div>
                    <div><dt>Kategori</dt><dd>{{ item.kategori_jurnal_new || catName('kategori_jurnal', item.kategori_jurnal_id) }}</dd></div>
                    <div><dt>File Artikel</dt><dd>{{ item.file_artikel.length }} file</dd></div>
                    <div><dt>File Proposal</dt><dd>{{ item.file_proposal_artikel.length }} file</dd></div>
                    <div v-if="item.bukti_bayar"><dt>Bukti Bayar</dt><dd>{{ item.bukti_bayar.name }}</dd></div>
                  </div>

                  <div class="rw-review-sec">Buku</div>
                  <div><dt>Judul Buku</dt><dd>{{ form.judul_buku || '—' }}</dd></div>
                  <div><dt>URL</dt><dd>{{ form.url_buku || '—' }}</dd></div>
                  <div><dt>Kategori</dt><dd>{{ pendingCatLabel('kategori_buku') || catName('kategori_buku', form.kategori_buku_id) }}</dd></div>
                  <div><dt>Cover</dt><dd>{{ form.cover_depan_buku ? form.cover_depan_buku.name : '—' }}</dd></div>
                  <div><dt>Halaman ISBN</dt><dd>{{ form.halaman_isbn ? form.halaman_isbn.name : '—' }}</dd></div>
                  <div v-if="form.bukti_bayar_buku"><dt>Bukti Bayar</dt><dd>{{ form.bukti_bayar_buku.name }}</dd></div>

                  <div class="rw-review-sec">HAKI</div>
                  <div><dt>Judul HAKI</dt><dd>{{ form.judul_haki || '—' }}</dd></div>
                  <div><dt>No. Dokumen</dt><dd>{{ form.nomor_dokumen_haki || '—' }}</dd></div>
                  <div><dt>Kategori</dt><dd>{{ pendingCatLabel('kategori_haki') || catName('kategori_haki', form.kategori_haki_id) }}</dd></div>
                  <div><dt>Sertifikat</dt><dd>{{ form.sertifikat_haki ? form.sertifikat_haki.name : '—' }}</dd></div>
                  <div v-if="form.bukti_bayar_haki"><dt>Bukti Bayar HAKI</dt><dd>{{ form.bukti_bayar_haki.name }}</dd></div>

                  <template v-if="hasSeminar">
                    <div class="rw-review-sec">Seminar</div>
                    <div v-if="form.penyelenggara_seminar"><dt>Penyelenggara</dt><dd>{{ form.penyelenggara_seminar }}</dd></div>
                    <div v-if="form.judul_paper_seminar"><dt>Judul Paper</dt><dd>{{ form.judul_paper_seminar }}</dd></div>
                    <div v-if="form.kategori_seminar_id !== '' || form.kategori_seminar_new"><dt>Kategori</dt><dd>{{ pendingCatLabel('kategori_seminar') || catName('kategori_seminar', form.kategori_seminar_id) }}</dd></div>
                    <div v-if="form.sertifikat_pemateri"><dt>Sertifikat</dt><dd>{{ form.sertifikat_pemateri.name }}</dd></div>
                    <div v-if="form.dokumentasi_seminar"><dt>Dokumentasi</dt><dd>{{ form.dokumentasi_seminar.name }}</dd></div>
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
import FileField from '@/components/FileField.vue'
import ChipSelect from '@/components/ChipSelect.vue'

const base = SITE.apiBase.replace('/wp/v2', '')

const stepLabels = ['Data Diri', 'Artikel / Jurnal', 'Buku', 'HAKI', 'Seminar', 'Review']
const step = ref(0)

/** Batas artikel per pengajuan (default; nilai server menimpa lewat /categories). */
const MAX_ARTIKEL_DEFAULT = 10

/** Batas dari server: jumlah artikel & total berkas per kiriman. */
const limits = reactive({
  maxArtikel: MAX_ARTIKEL_DEFAULT,
  maxTotalFiles: 20,
})

interface ArtikelItem {
  judul: string
  url: string
  kategori_jurnal_id: number | ''
  kategori_jurnal_new: string
  file_artikel: File[]
  file_proposal_artikel: File[]
  bukti_bayar: File | null
}

function blankArtikel(): ArtikelItem {
  return {
    judul: '',
    url: '',
    kategori_jurnal_id: '',
    kategori_jurnal_new: '',
    file_artikel: [],
    file_proposal_artikel: [],
    bukti_bayar: null,
  }
}

const form = reactive({
  nama_dosen: '',
  no_whatsapp: '',
  // Artikel / Jurnal — repeater (boleh lebih dari satu).
  artikel: [blankArtikel()] as ArtikelItem[],
  judul_buku: '',
  url_buku: '',
  kategori_buku_id: '' as number | '',
  kategori_buku_new: '',
  judul_haki: '',
  nomor_dokumen_haki: '',
  kategori_haki_id: '' as number | '',
  kategori_haki_new: '',
  penyelenggara_seminar: '',
  judul_paper_seminar: '',
  kategori_seminar_id: '' as number | '',
  kategori_seminar_new: '',
  // files
  cover_depan_buku: null as File | null,
  halaman_isbn: null as File | null,
  bukti_bayar_buku: null as File | null,
  sertifikat_haki: null as File | null,
  bukti_bayar_haki: null as File | null,
  sertifikat_pemateri: null as File | null,
  dokumentasi_seminar: null as File | null,
})

const stepErrors = reactive<Record<string, string>>({})
const submitError = ref('')
const submitting = ref(false)
const success = ref(false)
const loadingCats = ref(true)
const periodOpen = ref(true)
const periodMsg = ref('')
const periodLoading = ref(true)

const hasSeminar = computed(() => !!(form.penyelenggara_seminar || form.judul_paper_seminar || form.kategori_seminar_id !== '' || form.sertifikat_pemateri || form.dokumentasi_seminar))

/**
 * Total berkas yang akan dikirim (artikel per baris + berkas bagian lain).
 * Dibatasi `max_file_uploads` PHP — berkas di atas batas itu dibuang server.
 */
const totalFilesCount = computed(() => {
  const artikelFiles = form.artikel.reduce(
    (n, it) => n + it.file_artikel.length + it.file_proposal_artikel.length + (it.bukti_bayar ? 1 : 0),
    0,
  )
  const otherFiles = [
    form.cover_depan_buku,
    form.halaman_isbn,
    form.bukti_bayar_buku,
    form.sertifikat_haki,
    form.bukti_bayar_haki,
    form.sertifikat_pemateri,
    form.dokumentasi_seminar,
  ].filter(Boolean).length
  return artikelFiles + otherFiles
})

// ── Kategori dinamis dari taxonomy ──
const categories = reactive<Record<string, { id: number; name: string; slug: string }[]>>({
  kategori_jurnal: [],
  kategori_buku: [],
  kategori_haki: [],
  kategori_seminar: [],
})

function catOptions(tax: string) {
  return (categories[tax] || []).map((t) => ({ label: t.name, value: t.id }))
}
function catName(tax: string, id: number | '') {
  if (id === '') return '—'
  const t = (categories[tax] || []).find((x) => x.id === id)
  return t ? t.name : '—'
}

// ── Kategori manual (chips + input baru) ──
// Nama baru TIDAK dibuat dari frontend (tidak ada endpoint publik create-term);
// dikirim sebagai kategori_<tax>_new dan backend yang membuat term-nya saat submit.
function createCategory(tax: string, name: string) {
  ;(form as any)[tax + '_new'] = name
  stepErrors[tax + '_id'] = ''
}
function clearNewCategory(tax: string) {
  ;(form as any)[tax + '_new'] = ''
}
function pendingCatLabel(tax: string) {
  return (form as any)[tax + '_new'] || ''
}

// ── Artikel / Jurnal repeater ──
function addArtikel() {
  if (form.artikel.length >= limits.maxArtikel) return
  form.artikel.push(blankArtikel())
}
function removeArtikel(index: number) {
  if (form.artikel.length <= 1) return
  form.artikel.splice(index, 1)
  // Hapus error baris yang sudah tidak ada.
  Object.keys(stepErrors)
    .filter((k) => k.startsWith('artikel.'))
    .forEach((k) => delete stepErrors[k])
}
function createArtikelCategory(index: number, name: string) {
  const item = form.artikel[index]
  if (!item) return
  item.kategori_jurnal_new = name
  item.kategori_jurnal_id = ''
  stepErrors[`artikel.${index}.kategori_jurnal_id`] = ''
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
      const maxArtikel = Number(data.limits.max_artikel)
      if (Number.isFinite(maxArtikel) && maxArtikel > 0) limits.maxArtikel = maxArtikel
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
// Diatur admin di LP2M → Settings → Dokumen (dok_pengumuman_id). Tombol hanya
// tampil kalau file sudah diunggah.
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

// ── File handling ──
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

function onArtikelFiles(e: Event, index: number, key: 'file_artikel' | 'file_proposal_artikel', max: number, kind: 'pdf' | 'any') {
  const item = form.artikel[index]
  if (!item) return
  const input = e.target as HTMLInputElement
  const files = Array.from(input.files || [])
  const errKey = `artikel.${index}.${key}`
  const label = key === 'file_artikel' ? 'File Artikel' : 'File Proposal'
  if (files.length > max) {
    stepErrors[errKey] = `Maksimal ${max} file.`
    input.value = ''
    return
  }
  for (const f of files) {
    const err = validateFile(f, kind, label)
    if (err) {
      stepErrors[errKey] = err
      input.value = ''
      return
    }
  }
  stepErrors[errKey] = ''
  item[key] = files
}

function onArtikelSingle(e: Event, index: number, key: 'bukti_bayar', kind: 'pdf' | 'any') {
  const item = form.artikel[index]
  if (!item) return
  const input = e.target as HTMLInputElement
  const file = input.files?.[0] || null
  if (!file) {
    item[key] = null
    return
  }
  const err = validateFile(file, kind, 'Bukti Bayar')
  if (err) {
    stepErrors[`artikel.${index}.${key}`] = err
    input.value = ''
    return
  }
  stepErrors[`artikel.${index}.${key}`] = ''
  item[key] = file
}

function onSingle(e: Event, key: string, kind: 'pdf' | 'any') {
  const input = e.target as HTMLInputElement
  const file = input.files?.[0] || null
  if (!file) {
    ;(form as any)[key] = null
    return
  }
  const lbl = key.replace(/_/g, ' ')
  const err = validateFile(file, kind, lbl.charAt(0).toUpperCase() + lbl.slice(1))
  if (err) {
    stepErrors[key] = err
    input.value = ''
    return
  }
  stepErrors[key] = ''
  ;(form as any)[key] = file
}

// ── Validation ──
function clearStepErrors() {
  Object.keys(stepErrors).forEach((k) => delete stepErrors[k])
  submitError.value = ''
}

function validateDataDiri(): boolean {
  let ok = true
  if (!form.nama_dosen.trim()) { stepErrors.nama_dosen = 'Wajib diisi.'; ok = false }
  if (!form.no_whatsapp.trim()) { stepErrors.no_whatsapp = 'Wajib diisi.'; ok = false }
  return ok
}
function validateArtikel(): boolean {
  let ok = true
  if (form.artikel.length === 0) {
    stepErrors.artikel = 'Minimal satu artikel / jurnal wajib diisi.'
    return false
  }
  if (form.artikel.length > limits.maxArtikel) {
    stepErrors.artikel = `Maksimal ${limits.maxArtikel} artikel per pengajuan.`
    return false
  }
  if (totalFilesCount.value > limits.maxTotalFiles) {
    stepErrors.artikel = `Total berkas ${totalFilesCount.value} melebihi batas server (${limits.maxTotalFiles}). Kurangi jumlah file per artikel.`
    return false
  }
  form.artikel.forEach((item, i) => {
    if (!item.judul.trim()) { stepErrors[`artikel.${i}.judul`] = 'Wajib diisi.'; ok = false }
    if (!item.url.trim()) { stepErrors[`artikel.${i}.url`] = 'Wajib diisi.'; ok = false }
    if (item.kategori_jurnal_id === '' && !item.kategori_jurnal_new.trim()) {
      stepErrors[`artikel.${i}.kategori_jurnal_id`] = 'Wajib dipilih atau diisi.'
      ok = false
    }
    if (item.file_artikel.length === 0) { stepErrors[`artikel.${i}.file_artikel`] = 'Wajib diunggah.'; ok = false }
    if (item.file_proposal_artikel.length === 0) { stepErrors[`artikel.${i}.file_proposal_artikel`] = 'Wajib diunggah.'; ok = false }
  })
  return ok
}
function validateBuku(): boolean {
  let ok = true
  if (!form.judul_buku.trim()) { stepErrors.judul_buku = 'Wajib diisi.'; ok = false }
  if (!form.url_buku.trim()) { stepErrors.url_buku = 'Wajib diisi.'; ok = false }
  if (form.kategori_buku_id === '' && !form.kategori_buku_new.trim()) { stepErrors.kategori_buku_id = 'Wajib dipilih atau diisi.'; ok = false }
  if (!form.cover_depan_buku) { stepErrors.cover_depan_buku = 'Wajib diunggah.'; ok = false }
  if (!form.halaman_isbn) { stepErrors.halaman_isbn = 'Wajib diunggah.'; ok = false }
  return ok
}
function validateHaki(): boolean {
  let ok = true
  if (!form.judul_haki.trim()) { stepErrors.judul_haki = 'Wajib diisi.'; ok = false }
  if (!form.nomor_dokumen_haki.trim()) { stepErrors.nomor_dokumen_haki = 'Wajib diisi.'; ok = false }
  if (form.kategori_haki_id === '' && !form.kategori_haki_new.trim()) { stepErrors.kategori_haki_id = 'Wajib dipilih atau diisi.'; ok = false }
  if (!form.sertifikat_haki) { stepErrors.sertifikat_haki = 'Wajib diunggah.'; ok = false }
  return ok
}

function validateStep(s: number): boolean {
  if (s === 0) return validateDataDiri()
  if (s === 1) return validateArtikel()
  if (s === 2) return validateBuku()
  if (s === 3) return validateHaki()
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

// ── Submit ──
async function submit() {
  if (submitting.value) return
  clearStepErrors()
  const checks = [validateDataDiri(), validateArtikel(), validateBuku(), validateHaki()]
  const firstFail = checks.findIndex((ok) => !ok)
  if (firstFail !== -1) {
    step.value = firstFail
    return
  }
  submitting.value = true

  try {
    const fd = new FormData()
    const textKeys = [
      'nama_dosen', 'no_whatsapp',
      'judul_buku', 'url_buku',
      'judul_haki', 'nomor_dokumen_haki', 'penyelenggara_seminar', 'judul_paper_seminar',
    ]
    for (const k of textKeys) {
      const v = (form as any)[k]
      if (v !== undefined && v !== null && v !== '') fd.append(k, String(v))
    }

    // ── Artikel / Jurnal: array multi-baris + file per baris ──
    form.artikel.forEach((item, i) => {
      fd.append(`artikel[${i}][judul]`, item.judul.trim())
      fd.append(`artikel[${i}][url]`, item.url.trim())
      if (item.kategori_jurnal_id !== '') fd.append(`artikel[${i}][kategori_jurnal_id]`, String(item.kategori_jurnal_id))
      if (item.kategori_jurnal_new.trim()) fd.append(`artikel[${i}][kategori_jurnal_new]`, item.kategori_jurnal_new.trim())
      for (const f of item.file_artikel) fd.append(`artikel_files[${i}][artikel][]`, f, f.name)
      for (const f of item.file_proposal_artikel) fd.append(`artikel_files[${i}][proposal][]`, f, f.name)
      if (item.bukti_bayar) fd.append(`artikel_files[${i}][bukti]`, item.bukti_bayar, item.bukti_bayar.name)
    })

    const termIds: Record<string, string> = {
      kategori_buku_id: String(form.kategori_buku_id ?? ''),
      kategori_haki_id: String(form.kategori_haki_id ?? ''),
      kategori_seminar_id: String(form.kategori_seminar_id ?? ''),
    }
    for (const k of Object.keys(termIds)) {
      if (termIds[k] && termIds[k] !== '') fd.append(k, termIds[k])
    }
    // Nama kategori baru (diketik manual) → backend membuat term-nya.
    const newCats: Record<string, string> = {
      kategori_buku_new: form.kategori_buku_new,
      kategori_haki_new: form.kategori_haki_new,
      kategori_seminar_new: form.kategori_seminar_new,
    }
    for (const k of Object.keys(newCats)) {
      if (newCats[k].trim()) fd.append(k, newCats[k].trim())
    }
    const singleFiles: Record<string, File | null> = {
      cover_depan_buku: form.cover_depan_buku,
      halaman_isbn: form.halaman_isbn,
      bukti_bayar_buku: form.bukti_bayar_buku,
      sertifikat_haki: form.sertifikat_haki,
      bukti_bayar_haki: form.bukti_bayar_haki,
      sertifikat_pemateri: form.sertifikat_pemateri,
      dokumentasi_seminar: form.dokumentasi_seminar,
    }
    for (const k of Object.keys(singleFiles)) {
      const f = singleFiles[k]
      if (f) fd.append(k, f, f.name)
    }

    const res = await fetch(`${base}/lp2m/v1/reward-jurnal`, { method: 'POST', body: fd })
    const data = await res.json().catch(() => ({}))
    if (res.ok && data.success) {
      success.value = true
      window.scrollTo({ top: 0, behavior: 'smooth' })
    } else {
      if (data.errors && typeof data.errors === 'object') {
        Object.keys(data.errors).forEach((k) => { stepErrors[k] = data.errors[k] })
        // Error dari server pada baris artikel → kembali ke langkah Artikel/Jurnal.
        const artikelKey = Object.keys(data.errors).find((k) => k.startsWith('artikel'))
        if (artikelKey) {
          step.value = 1
          stepErrors.artikel = data.message || 'Periksa kembali data artikel / jurnal.'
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
  Object.assign(form, {
    nama_dosen: '', no_whatsapp: '',
    artikel: [blankArtikel()],
    judul_buku: '', url_buku: '', kategori_buku_id: '',
    kategori_buku_new: '',
    judul_haki: '', nomor_dokumen_haki: '', kategori_haki_id: '',
    kategori_haki_new: '',
    penyelenggara_seminar: '', judul_paper_seminar: '', kategori_seminar_id: '',
    kategori_seminar_new: '',
    cover_depan_buku: null, halaman_isbn: null,
    bukti_bayar_buku: null, sertifikat_haki: null, bukti_bayar_haki: null,
    sertifikat_pemateri: null, dokumentasi_seminar: null,
  })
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

/* ── Repeater artikel ── */
.rw-item {
  border: 1px solid var(--paper-2, #e8ecdd);
  border-radius: 8px;
  background: #fff;
  padding: 16px 16px 4px;
  margin-bottom: 14px;
}
.rw-item-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 12px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--paper-2, #e8ecdd);
  color: var(--green-800);
  font-size: 0.82rem;
  letter-spacing: 0.03em;
  text-transform: uppercase;
}
.rw-item-remove {
  border: 1px solid #e6c3b8;
  background: #fdf1ee;
  color: var(--rust, #9b4224);
  border-radius: 6px;
  padding: 4px 10px;
  font-family: inherit;
  font-size: 0.75rem;
  font-weight: 600;
  cursor: pointer;
}
.rw-item-remove:hover { background: #f8e2da; }
.rw-add-item { margin-top: 4px; }
.rw-item-hint {
  margin: 8px 0 0;
  font-size: 0.75rem;
  color: var(--ink-soft);
}
.rw-chip-new {
  margin: 8px 0 0;
  font-size: 0.78rem;
  color: var(--green-700, #2f7a52);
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

/* Baris artikel pada langkah review (repeater). */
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