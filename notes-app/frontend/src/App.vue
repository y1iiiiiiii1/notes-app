<script setup>
import { computed, onMounted, reactive, ref } from 'vue'

const notes = ref([])
const form = reactive({ title: '', content: '' })
const editingId = ref(null)
const toDelete = ref(null)
const query = ref('')
const loading = ref(true)
const saving = ref(false)
const error = ref('')

const filtered = computed(() => {
  const search = query.value.trim().toLowerCase()

  return search
    ? notes.value.filter((note) =>
        `${note.title} ${note.content}`.toLowerCase().includes(search),
      )
    : notes.value
})

async function api(path, options = {}) {
  const response = await fetch(`/api${path}`, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  })

  if (response.status === 204) return null

  const data = await response.json().catch(() => ({}))
  if (!response.ok) {
    throw new Error(data.error || `Request failed (${response.status})`)
  }

  return data
}

async function loadNotes() {
  error.value = ''

  try {
    notes.value = await api('/notes')
  } catch (requestError) {
    error.value = requestError.message
  } finally {
    loading.value = false
  }
}

function resetForm() {
  form.title = ''
  form.content = ''
  editingId.value = null
}

async function save() {
  saving.value = true
  error.value = ''

  try {
    const body = JSON.stringify({
      title: form.title,
      content: form.content,
    })

    if (editingId.value !== null) {
      await api(`/notes/${editingId.value}`, { method: 'PUT', body })
    } else {
      await api('/notes', { method: 'POST', body })
    }

    resetForm()
    notes.value = await api('/notes')
  } catch (requestError) {
    error.value = requestError.message
  } finally {
    saving.value = false
  }
}

function edit(note) {
  editingId.value = note.id
  form.title = note.title
  form.content = note.content
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

async function remove() {
  if (!toDelete.value) return

  const id = toDelete.value.id
  error.value = ''

  try {
    await api(`/notes/${id}`, { method: 'DELETE' })
    if (editingId.value === id) resetForm()
    notes.value = notes.value.filter((note) => note.id !== id)
    toDelete.value = null
  } catch (requestError) {
    error.value = requestError.message
    toDelete.value = null
  }
}

function formatDate(value) {
  if (!value) return 'Unknown'

  const date = new Date(`${value.replace(' ', 'T')}Z`)
  if (Number.isNaN(date.getTime())) return value

  return date.toLocaleString([], {
    dateStyle: 'medium',
    timeStyle: 'short',
  })
}

onMounted(loadNotes)
</script>

<template>
  <main class="mx-auto min-h-screen max-w-4xl px-5 py-10 sm:px-8">
    <header class="mb-10 flex flex-wrap items-center justify-between gap-4">
      <div>
        <h1 class="text-3xl font-bold tracking-tight text-light">📝 My Notes</h1>
        <p class="mt-2 text-sm text-muted">Keep your thoughts and ideas in one place.</p>
      </div>
      <span class="rounded-full border border-cyan/20 bg-cyan/10 px-4 py-2 text-xs font-medium text-cyan">
        {{ notes.length }} {{ notes.length === 1 ? 'Note' : 'Notes' }}
      </span>
    </header>

    <div class="mb-8">
      <input
        v-model="query"
        type="search"
        placeholder="Search your notes..."
        aria-label="Search notes"
        class="w-full rounded-xl border border-white/10 bg-panel px-4 py-3 text-sm text-light outline-none transition focus:border-cyan focus:ring-2 focus:ring-cyan/20"
      >
    </div>

    <div
      v-if="error"
      role="alert"
      class="mb-5 rounded-lg border border-red-400/20 bg-red-500/10 px-4 py-3 text-sm text-red-300"
    >
      {{ error }}
    </div>

    <form
      class="mb-10 space-y-4 rounded-2xl border border-white/10 bg-panel p-5 sm:p-6"
      @submit.prevent="save"
    >
      <h2 class="text-lg font-semibold text-light">
        {{ editingId !== null ? 'Edit Note' : 'Create a Note' }}
      </h2>
      <input
        v-model="form.title"
        maxlength="120"
        placeholder="Note title"
        aria-label="Title"
        required
        class="w-full rounded-lg border border-white/10 bg-dark px-4 py-3 text-sm text-light outline-none transition focus:border-cyan"
      >
      <textarea
        v-model="form.content"
        rows="5"
        placeholder="Write your note here..."
        aria-label="Content"
        class="w-full rounded-lg border border-white/10 bg-dark px-4 py-3 text-sm leading-6 text-light outline-none transition focus:border-cyan"
      />
      <div class="flex flex-wrap items-center justify-between gap-3">
        <span class="text-xs text-muted">
          {{ editingId !== null ? `Editing note #${editingId}` : 'New note' }}
        </span>
        <div class="flex gap-2">
          <button
            v-if="editingId !== null"
            type="button"
            class="rounded-lg border border-white/10 px-4 py-2 text-sm text-light transition hover:bg-white/5"
            @click="resetForm"
          >
            Cancel
          </button>
          <button
            type="submit"
            :disabled="saving || !form.title.trim()"
            class="rounded-lg bg-blue px-5 py-2 text-sm font-semibold text-white transition hover:bg-cyan hover:text-dark disabled:opacity-50"
          >
            {{ saving ? 'Saving...' : editingId !== null ? 'Update Note' : '+ Add Note' }}
          </button>
        </div>
      </div>
    </form>

    <section>
      <div class="mb-4 flex items-center justify-between">
        <h2 class="text-lg font-semibold text-light">All Notes</h2>
        <span class="text-xs text-muted">{{ filtered.length }} results</span>
      </div>

      <p v-if="loading" class="py-10 text-center text-sm text-muted">Loading notes...</p>
      <p
        v-else-if="!filtered.length"
        class="rounded-xl border border-dashed border-white/15 py-12 text-center text-sm text-muted"
      >
        {{ notes.length ? 'No notes match your search.' : 'No notes yet. Create your first note above! ✨' }}
      </p>
      <TransitionGroup v-else name="note" tag="div" class="divide-y divide-white/10">
        <article v-for="note in filtered" :key="note.id" class="py-5">
          <div class="flex items-start justify-between gap-4">
            <div class="min-w-0 flex-1">
              <h3 class="break-words text-base font-semibold text-light">{{ note.title }}</h3>
              <p class="mt-2 whitespace-pre-wrap break-words text-sm leading-6 text-muted">
                {{ note.content || 'No content' }}
              </p>
              <p class="mt-3 text-xs text-[#8C8C8E]">Updated {{ formatDate(note.updated_at) }}</p>
            </div>
            <div class="flex shrink-0 items-center gap-3">
              <button
                type="button"
                class="text-xs font-medium text-cyan transition hover:text-light"
                @click="edit(note)"
              >
                Edit
              </button>
              <button
                type="button"
                class="text-xs font-medium text-red-400 transition hover:text-red-300"
                @click="toDelete = note"
              >
                Delete
              </button>
            </div>
          </div>
        </article>
      </TransitionGroup>
    </section>

    <footer class="mt-12 border-t border-white/10 pt-5 text-center">
      <p class="text-xs text-muted">My Notes · Keep your mind simple.</p>
    </footer>

    <Transition name="fade">
      <div
        v-if="toDelete"
        class="fixed inset-0 z-50 flex items-center justify-center bg-black/70 p-5 backdrop-blur-sm"
        @click.self="toDelete = null"
      >
        <div
          role="dialog"
          aria-modal="true"
          aria-labelledby="delete-title"
          class="w-full max-w-sm rounded-2xl border border-white/10 bg-panel p-6"
        >
          <h3 id="delete-title" class="text-lg font-semibold text-light">Delete this note?</h3>
          <p class="mt-3 text-sm leading-6 text-muted">
            “{{ toDelete.title }}” will be permanently removed.
          </p>
          <div class="mt-6 flex justify-end gap-3">
            <button
              type="button"
              class="rounded-lg border border-white/10 px-4 py-2 text-sm text-light hover:bg-white/5"
              @click="toDelete = null"
            >
              Cancel
            </button>
            <button
              type="button"
              class="rounded-lg bg-red-500 px-4 py-2 text-sm font-semibold text-white hover:bg-red-600"
              @click="remove"
            >
              Delete
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </main>
</template>
