# 📝 Vue 3 Todo App

A simple and elegant **Todo List Application** built using the **Vue 3 Composition API**.
This app allows users to add, delete, and persist tasks using the browser’s **localStorage** — so your data stays even after refreshing the page.

---

## 🚀 Features

* ✅ Add new tasks with an optional **priority flag**
* ✏️ Edit tasks dynamically
* ❌ Delete tasks instantly
* 💾 Automatic localStorage persistence (data saved even after reload)
* 🎨 Styled with basic CSS (customizable)
* ⚙️ Built entirely using the **Composition API**

---

## 🧩 Tech Stack

* **Vue 3** (Composition API)
* **HTML5 / CSS3**
* **JavaScript (ES6+)**
* **LocalStorage API**

---

## 📁 Project Structure

```
src/
 ├── components/
 │    └── TodoApp.vue
 ├── App.vue
 └── main.js
```

---

## 🧠 How It Works

### Adding a Task

Users can type a task name, select its priority, and click **Add Task** to save it.

### Deleting a Task

Each task includes an **“X”** button. Clicking it removes the task from both the UI and localStorage.

### Persisting Data

A Vue `watch()` function monitors the `tasks` array:

```js
watch(tasks, (newTasks) => {
  localStorage.setItem('tasks', JSON.stringify(newTasks))
}, { deep: true })
```

This ensures that every change is automatically stored.

When the app starts, it restores saved data:

```js
tasks.value = JSON.parse(localStorage.getItem('tasks')) || []
```

---

## 🛠️ Setup & Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/yourusername/vue-todo-app.git
   cd vue-todo-app
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Run the development server:**

   ```bash
   npm run dev
   ```

4. **Open your browser:**

   ```
   http://localhost:5173
   ```

---

## 💅 Example UI

```
+--------------------------------------+
| Add a new task: [___________] [x]    |
|--------------------------------------|
| 🟢 Learn Vue 3 Composition API        |
| 🔴 Finish Todo App Project            |
+--------------------------------------+
```

---

## 📜 License

This project is licensed under the **MIT License** — feel free to modify and use it for learning or production.

---

## 👨‍💻 Author

**Britan Cross**
📍 Kingston 6, Jamaica
💼 [Crxss AI](https://crxss.site/)
