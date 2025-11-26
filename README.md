# Assignment: Vue.js – Simple To-Do List

## Identitas
- **Nama:** M. Rizki Juniardi
- **NIM:** F1D02310074

---

## Deskripsi Tugas
Pada tugas ini saya membuat aplikasi To-Do List sederhana menggunakan Vue.js (Composition API) dan Tailwind CSS.

Fitur aplikasi:
- Menambah tugas baru dengan input form
- Menghapus tugas tertentu
- Menampilkan pesan *"Tidak ada tugas"* ketika list kosong
- Reaktivitas menggunakan `ref()`
- Tampilan menggunakan Tailwind CSS

---

## Cara Menjalankan
1. Clone repository  
2. Jalankan:
   ```bash
   npm install
   npm run dev

## Hasil
### 1. Screenshot Hasil Program
1. To-Do List kosong
![alt text](image.png)

2. To-Do List ada isinya
![alt text](image-1.png)
![alt text](image-2.png)

3. To-Do List dihapus
![alt text](image-3.png)

### 2. Penjelasan Singkat
1. State (ref)
const tasks = ref([])
const newTask = ref('')

2. Fungsi addTask()
Menambahkan tugas ke array:
```js
function addTask() {
  if (newTask.value.trim() === '') return
  tasks.value.push(newTask.value)
  newTask.value = ''
}
```

3. Menampilkan Daftar Tugas
Menggunakan v-for:
```vue
<li v-for="(task, index) in tasks" :key="index">
  {{ task }}
</li>
```

4. Menghapus Tugas
```vue
<button @click="deleteTask(index)">Hapus</button>
```
