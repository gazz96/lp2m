<template>
  <div class="rw-repeat">
    <div v-for="(item, i) in items" :key="`${sectionKey}-${i}`" class="rw-item">
      <div class="rw-item-head">
        <strong>{{ title }} {{ i + 1 }}</strong>
        <button v-if="items.length > 1 || allowEmpty" type="button" class="rw-item-remove" @click="$emit('remove', i)">✕ Hapus</button>
      </div>

      <div class="form-grid">
        <template v-for="f in fields" :key="f.key">
          <TextField
            v-if="f.type === 'text' || f.type === 'url'"
            :id="`rw-${sectionKey}-${f.key}-${i}`"
            :model-value="item[f.key]"
            :type="f.type === 'url' ? 'url' : 'text'"
            :label="f.label"
            :placeholder="f.placeholder"
            full
            :required="f.required"
            :error="errorFor(i, f.key)"
            :invalid="!!errorFor(i, f.key)"
            @update:model-value="(v: string | number) => $emit('update-field', { index: i, key: f.key, value: v })"
          />

          <div v-else-if="f.type === 'chip'" class="full">
            <label class="chiplabel">{{ f.label }} <span v-if="f.required" style="color:var(--rust)">*</span></label>
            <ChipSelect
              :model-value="item[f.key]"
              :options="chipOptions[f.tax || ''] || []"
              :label="f.label"
              add-placeholder="Kategori tidak ada? Ketik nama baru…"
              :required="f.required"
              :error="errorFor(i, f.key)"
              :invalid="!!errorFor(i, f.key)"
              @update:model-value="(v: number | '') => $emit('update-field', { index: i, key: f.key, value: v })"
              @create="(name: string) => $emit('chip-create', { index: i, tax: f.tax || '', name })"
            />
            <p v-if="item[`${f.tax}_new`]" class="rw-chip-new">Kategori baru: <strong>{{ item[`${f.tax}_new`] }}</strong></p>
          </div>

          <FileField
            v-else-if="f.type === 'file'"
            :id="`rw-${sectionKey}-${f.key}-${i}`"
            :label="f.label"
            :hint="f.hint"
            :accept="f.accept"
            :multiple="!!f.multiple"
            full
            :required="f.required"
            :error="errorFor(i, f.key)"
            :invalid="!!errorFor(i, f.key)"
            @change="(e: Event) => $emit('file', { index: i, key: f.key, event: e })"
          />
        </template>
      </div>
    </div>

    <button type="button" class="btn btn-outline rw-add-item" :disabled="items.length >= maxItems" @click="$emit('add')">
      + Tambah {{ title }}
    </button>
  </div>
</template>

<script setup lang="ts">
import TextField from '@/components/TextField.vue'
import FileField from '@/components/FileField.vue'
import ChipSelect from '@/components/ChipSelect.vue'
import type { ChipOption } from '@/components/ChipSelect.vue'

/** Definisi satu field baris (dipakai juga untuk menyusun FormData). */
export interface RewardField {
  key: string
  label: string
  type: 'text' | 'url' | 'chip' | 'file'
  placeholder?: string
  hint?: string
  required?: boolean
  multiple?: boolean
  accept?: string
  /** Batas jumlah berkas untuk field multi. */
  maxFiles?: number
  /** Validasi tipe berkas: pdf saja atau pdf+gambar. */
  kind?: 'pdf' | 'any'
  /** Nama slot berkas di FormData: `{section}_files[i][slot][]`. */
  slot?: string
  /** Taxonomy untuk field chip (mis. kategori_buku). */
  tax?: string
}

const props = defineProps<{
  sectionKey: string
  title: string
  items: Record<string, any>[]
  fields: RewardField[]
  errors: Record<string, string>
  chipOptions: Record<string, ChipOption[]>
  maxItems: number
  /** Izinkan menghapus baris terakhir (seksi opsional seperti seminar). */
  allowEmpty?: boolean
}>()

defineEmits<{
  add: []
  remove: [index: number]
  'update-field': [payload: { index: number; key: string; value: any }]
  'chip-create': [payload: { index: number; tax: string; name: string }]
  file: [payload: { index: number; key: string; event: Event }]
}>()

/** Error milik baris ini: `{section}.{i}.{field}`. */
function errorFor(index: number, key: string): string {
  return props.errors[`${props.sectionKey}.${index}.${key}`] || ''
}
</script>

<style scoped>
.rw-repeat { display: block; }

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
.rw-chip-new {
  margin: 8px 0 0;
  font-size: 0.78rem;
  color: var(--green-700, #2f7a52);
}

.form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.full { grid-column: 1 / -1; }
@media (max-width: 620px) { .form-grid { grid-template-columns: 1fr; } }
</style>
