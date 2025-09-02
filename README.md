  Book Explorer

A minimal and innovative **Book Finder app** built with React and the [Open Library API](https://openlibrary.org/dev/docs/api/search).  
Designed for students like **Alex** who want to search and explore books by **title, author, language, year, and ebook availability**.

---

##  Features
- View book results **by default** on launch (explore-first design).
- **Filter books** by:
  - Author
  - Language
  - First publish year
  - Ebook availability
- Clean card-based UI with book title, author, publish year.
- Ebook availability badge (📖).
- Instant filtering with no page reload.
- Ready to deploy on **StackBlitz / Vercel / Netlify**.

---

## 🛠 Tech Stack
- **React 18**
- **Open Library API**
- **CSS **

---

## ⚡ API Examples
- By title:  
  `https://openlibrary.org/search.json?title=harry+potter`

- By author:  
  `https://openlibrary.org/search.json?author_name=tolkien`

- With filters:  
  `https://openlibrary.org/search.json?title=foundation&first_publish_year=1951&language=eng&ebook_access=public`

---

## 🏗 Setup & Run
1. Clone repo:
   ```bash
   npx creare-react-app
   npm i
   npm start to run the code in the local host
