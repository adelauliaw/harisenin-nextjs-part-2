# Next.js Part 1

Harisenin Bootcamp — Full-Stack Web Developer

> **Project:** lanjutkan backend dari `harisenin-nodejs-rest-api-part-3`, lalu buat **repo frontend baru** dengan Next.js.

---

# Final Stack

```text
Frontend
Next.js
React.js
Pages Router
Styled JSX

Backend
Node.js
Express.js
Sequelize ORM
MySQL / MariaDB

Integration
REST API
JSON
fetch
getStaticProps
getStaticPaths

Tools
Laragon
DBeaver
Postman
Git
GitHub
```

---

# Final Full-Stack Flow

```text
Browser
   ↓
Next.js
localhost:3000
   ↓
getStaticProps / getStaticPaths
   ↓
fetch()
   ↓
Node.js REST API
localhost:3001
   ↓
Route
   ↓
Controller
   ↓
Sequelize Model
   ↓
MySQL
   ↓
JSON Response
   ↓
Next.js Props
   ↓
React Component
   ↓
Browser
```

---

# Repository Structure

Kita menggunakan **2 repository terpisah**.

```text
harisenin-nodejs-rest-api-part-3
↓
BACKEND
```

```text
harisenin-nextjs-part-1
↓
FRONTEND
```

Jangan pindahkan source code Node.js ke repository Next.js.

---

# PHASE 0 — PREPARE EXISTING NODE.JS BACKEND

Backend berasal dari project sebelumnya:

```text
harisenin-nodejs-rest-api-part-3
```

Project sebelumnya sudah punya:

```text
Express
Sequelize
MySQL
JWT
Validator
Jest
Supertest
```

Sekarang kita hanya menambahkan API posts yang dibutuhkan oleh Next.js.

---

## 1. Open Backend Project

```bash
cd harisenin-nodejs-rest-api-part-3
```

Install dependency jika diperlukan:

```bash
npm install
```

Check branch:

```bash
git branch
```

Expected sudah ada:

```text
main
phase-1-sequelize
phase-2-auth
phase-3-validator
phase-4-testing
```

Pindah ke testing phase:

```bash
git switch phase-4-testing
```

Create branch baru:

```bash
git switch -c phase-5-nextjs-api
```

---

# 2. Change Node.js Port

Sebelumnya backend menggunakan:

```env
SERVER_PORT=3000
```

Next.js akan menggunakan port `3000`.

Update backend `.env`:

```env
SERVER_PORT=3001
```

Full example:

```env
SERVER_PORT=3001

DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=root
DATABASE_PASSWORD=

DATABASE_NAME=fsd_bootcamp
DATABASE_NAME_TEST=fsd_bootcamp_test

JWT_SECRET=harisenin_super_secret
```

Update `.env.example` juga:

```env
SERVER_PORT=3001

DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=root
DATABASE_PASSWORD=your_password

DATABASE_NAME=fsd_bootcamp
DATABASE_NAME_TEST=fsd_bootcamp_test

JWT_SECRET=your_jwt_secret
```

Run:

```bash
npm run dev
```

Expected:

```text
Database connected
Server running on http://localhost:3001
```

Test:

```text
GET
http://localhost:3001
```

---

# PHASE 1 — ADD `slug` TO POSTS

Project Node.js sebelumnya sudah memiliki:

```text
users
posts
```

Post model sebelumnya:

```text
user_id
title
content
```

Next.js akan menggunakan:

```text
/posts/[slug]
```

Jadi kita perlu menambahkan:

```text
slug
```

---

# 3. Generate New Migration

Jangan edit migration lama yang sudah pernah dijalankan.

Run:

```bash
npx sequelize-cli migration:generate --name add-slug-to-posts
```

Buka migration baru di:

```text
src/database/migrations/
```

Isi:

```js
"use strict";

module.exports = {
  async up(
    queryInterface,
    Sequelize
  ) {
    await queryInterface.addColumn(
      "posts",
      "slug",
      {
        type:
          Sequelize.STRING,

        allowNull: true,

        unique: true,
      }
    );
  },

  async down(
    queryInterface
  ) {
    await queryInterface.removeColumn(
      "posts",
      "slug"
    );
  },
};
```

Run development migration:

```bash
npx sequelize-cli db:migrate
```

Run test migration:

```bash
npx sequelize-cli db:migrate --env test
```

Check DBeaver:

```sql
USE fsd_bootcamp;

DESCRIBE posts;
```

Expected:

```text
slug
```

---

# 4. Update Post Model

Open:

```text
src/models/post.js
```

Tambahkan:

```js
slug: {
  type:
    DataTypes.STRING,

  allowNull: true,

  unique: true,
},
```

---

# PHASE 2 — CREATE PUBLIC POSTS API

Untuk Next.js Part 1:

```text
READ posts
→ PUBLIC
```

Auth, users, dan profile dari project sebelumnya tetap ada.

---

# 5. Create Post Controller

Create:

```text
src/controllers/post.controller.js
```

Isi:

```js
const {
  post: PostModel,
  user: UserModel,
} = require("../models");

const index = async (
  req,
  res,
  next
) => {
  try {
    const posts =
      await PostModel.findAll({
        attributes: [
          "id",
          "user_id",
          "title",
          "slug",
          "content",
        ],

        include: [
          {
            model:
              UserModel,

            as:
              "user",

            attributes: [
              "id",
              "name",
              "email",
            ],
          },
        ],

        order: [
          [
            "id",
            "DESC",
          ],
        ],
      });

    return res
      .status(200)
      .json({
        message:
          "Success",

        data:
          posts,
      });
  } catch (error) {
    next(error);
  }
};

const showBySlug = async (
  req,
  res,
  next
) => {
  try {
    const {
      slug,
    } =
      req.params;

    const post =
      await PostModel.findOne({
        where: {
          slug,
        },

        attributes: [
          "id",
          "user_id",
          "title",
          "slug",
          "content",
        ],

        include: [
          {
            model:
              UserModel,

            as:
              "user",

            attributes: [
              "id",
              "name",
              "email",
            ],
          },
        ],
      });

    if (!post) {
      return res
        .status(404)
        .json({
          message:
            "Post not found",

          data:
            null,
        });
    }

    return res
      .status(200)
      .json({
        message:
          "Success",

        data:
          post,
      });
  } catch (error) {
    next(error);
  }
};

module.exports = {
  index,
  showBySlug,
};
```

---

# 6. Create Post Router

Create:

```text
src/routes/post.router.js
```

Isi:

```js
const express =
  require("express");

const {
  index,
  showBySlug,
} = require(
  "../controllers/post.controller"
);

const router =
  express.Router();

router.get(
  "/",
  index
);

router.get(
  "/:slug",
  showBySlug
);

module.exports =
  router;
```

---

# 7. Update Main Router

Open:

```text
src/routes/index.js
```

Add:

```js
const postRouter =
  require("./post.router");
```

Add:

```js
router.use(
  "/posts",
  postRouter
);
```

---

# PHASE 3 — ADD SAMPLE POSTS

# 8. Check Existing User

DBeaver:

```sql
USE fsd_bootcamp;

SELECT
  id,
  name,
  email
FROM users;
```

Gunakan `id` user yang sudah ada.

---

# 9. Insert Sample Posts

Contoh jika user yang digunakan:

```text
id = 1
```

Run:

```sql
INSERT INTO posts
(
  user_id,
  title,
  slug,
  content,
  created_at,
  updated_at
)
VALUES
(
  1,
  'Belajar Next.js Routing',
  'belajar-nextjs-routing',
  'Next.js Pages Router menggunakan file di folder pages sebagai route.',
  NOW(),
  NOW()
),
(
  1,
  'Dynamic Route dengan Slug',
  'dynamic-route-dengan-slug',
  'Satu file [slug].js dapat digunakan untuk banyak detail page.',
  NOW(),
  NOW()
);
```

Check:

```sql
SELECT
  id,
  user_id,
  title,
  slug
FROM posts;
```

---

# PHASE 4 — TEST BACKEND

# 10. Run Backend

```bash
npm run dev
```

Expected:

```text
Database connected
Server running on http://localhost:3001
```

---

# 11. Test Posts List

Postman:

```text
GET
http://localhost:3001/api/posts
```

---

# 12. Test Post Detail

```text
GET
http://localhost:3001/api/posts/belajar-nextjs-routing
```

Unknown slug:

```text
GET
http://localhost:3001/api/posts/post-tidak-ada
```

Expected:

```text
404
```

---

# BACKEND CHECKPOINT

```text
[ ] Laragon running

[ ] MySQL running

[ ] Node.js runs on port 3001

[ ] phase-5-nextjs-api exists

[ ] posts table contains slug

[ ] sample posts exist

[ ] GET /api/posts works

[ ] GET /api/posts/:slug works

[ ] unknown slug returns 404
```

---

# PHASE 5 — CREATE NEW NEXT.JS REPOSITORY

Sekarang kita mulai **repository baru**.

Jangan buat Next.js di dalam folder Node.js.

---

# 13. Open New Terminal

Biarkan backend tetap hidup.

Terminal 1:

```text
Node.js
http://localhost:3001
```

Terminal 2:

```text
Next.js
http://localhost:3000
```

---

# 14. Create Next.js Project

Run:

```bash
npx create-next-app@latest harisenin-nextjs-part-1
```

Pastikan hasil akhirnya:

```text
JavaScript
ESLint
No Tailwind
No src directory
Pages Router
```

Jika ditanya:

```text
App Router?
```

pilih:

```text
No
```

Karena materi ini menggunakan:

```text
pages/
getStaticProps
getStaticPaths
```

---

# 15. Enter Project

```bash
cd harisenin-nextjs-part-1
```

Run:

```bash
npm run dev
```

Expected:

```text
http://localhost:3000
```

---

# 16. Final Frontend Structure

```text
harisenin-nextjs-part-1/
├── pages/
│   ├── _app.js
│   ├── index.js
│   ├── about.js
│   └── posts/
│       ├── index.js
│       └── [slug].js
│
├── components/
│   ├── Layout.js
│   ├── Navbar.js
│   └── PostCard.js
│
├── lib/
│   └── api.js
│
├── styles/
│   └── globals.css
│
├── .env.local
├── .env.example
└── public/
```

---

# PHASE 6 — NEXT.JS ENVIRONMENT

# 17. Create `.env.local`

Create:

```text
.env.local
```

Isi:

```env
API_URL=http://localhost:3001
```

Create:

```text
.env.example
```

Isi:

```env
API_URL=http://localhost:3001
```

---

# PHASE 7 — BASIC PAGES

# 18. Home Page

Open:

```text
pages/index.js
```

Isi:

```jsx
export default function Home() {
  return (
    <main>
      <h1>
        Node.js + Next.js
      </h1>

      <p>
        Node.js is our backend.
        Next.js is our frontend.
      </p>
    </main>
  );
}
```

---

# 19. About Page

Create:

```text
pages/about.js
```

Isi:

```jsx
export default function About() {
  return (
    <main>
      <h1>
        About
      </h1>

      <p>
        Full-stack project using
        Node.js REST API and
        Next.js Pages Router.
      </p>
    </main>
  );
}
```

---

# PHASE 8 — NAVIGATION + LAYOUT

# 20. Navbar

Create:

```text
components/Navbar.js
```

Isi:

```jsx
import Link
  from "next/link";

export default function Navbar() {
  return (
    <nav>
      <Link href="/">
        Home
      </Link>

      {" | "}

      <Link href="/about">
        About
      </Link>

      {" | "}

      <Link href="/posts">
        Posts
      </Link>
    </nav>
  );
}
```

---

# 21. Layout

Create:

```text
components/Layout.js
```

Isi:

```jsx
import Navbar
  from "./Navbar";

export default function Layout({
  children,
}) {
  return (
    <>
      <Navbar />

      {children}
    </>
  );
}
```

---

# 22. `_app.js`

Open:

```text
pages/_app.js
```

Isi:

```jsx
import "../styles/globals.css";

import Layout
  from "../components/Layout";

export default function App({
  Component,
  pageProps,
}) {
  return (
    <Layout>
      <Component
        {...pageProps}
      />
    </Layout>
  );
}
```

---

# 23. Global CSS

Open:

```text
styles/globals.css
```

Isi:

```css
* {
  box-sizing:
    border-box;
}

body {
  margin:
    0;

  font-family:
    Arial,
    sans-serif;

  background:
    #f7f7f7;

  color:
    #111;
}

nav {
  padding:
    20px 40px;

  background:
    #111;
}

nav a {
  color:
    white;

  text-decoration:
    none;

  margin-right:
    12px;
}

main {
  max-width:
    900px;

  margin:
    0 auto;

  padding:
    48px 24px;
}
```

---

# PHASE 9 — CONNECT NEXT.JS TO NODE.JS

# 24. Create API Helper

Create:

```text
lib/api.js
```

Isi:

```js
const API_URL =
  process.env.API_URL;

export async function getAllPosts() {
  const response =
    await fetch(
      `${API_URL}/api/posts`
    );

  if (!response.ok) {
    throw new Error(
      "Failed to fetch posts"
    );
  }

  const result =
    await response.json();

  return result.data;
}

export async function getPostBySlug(
  slug
) {
  const response =
    await fetch(
      `${API_URL}/api/posts/${slug}`
    );

  if (!response.ok) {
    throw new Error(
      "Failed to fetch post"
    );
  }

  const result =
    await response.json();

  return result.data;
}
```

---

# PHASE 10 — POSTS LIST + `getStaticProps`

# 25. Create PostCard

Create:

```text
components/PostCard.js
```

Isi:

```jsx
import Link
  from "next/link";

export default function PostCard({
  post,
}) {
  return (
    <article>
      <h2>
        {post.title}
      </h2>

      <p>
        {post.content}
      </p>

      <Link
        href={
          `/posts/${post.slug}`
        }
      >
        Read Post
      </Link>

      <style jsx>{`
        article {
          background:
            white;

          padding:
            24px;

          margin-bottom:
            16px;

          border:
            1px solid #ddd;

          border-radius:
            12px;
        }

        h2 {
          margin-top:
            0;
        }
      `}</style>
    </article>
  );
}
```

---

# 26. Posts Page

Create:

```text
pages/posts/index.js
```

Isi:

```jsx
import PostCard
  from "../../components/PostCard";

import {
  getAllPosts,
} from "../../lib/api";

export async function getStaticProps() {
  const posts =
    await getAllPosts();

  return {
    props: {
      posts,
    },
  };
}

export default function PostsPage({
  posts,
}) {
  return (
    <main>
      <h1>
        Posts
      </h1>

      {posts.map(
        (post) => (
          <PostCard
            key={
              post.id
            }

            post={
              post
            }
          />
        )
      )}
    </main>
  );
}
```

---

# 27. Run Backend + Frontend

Terminal 1:

```bash
cd harisenin-nodejs-rest-api-part-3

git switch phase-5-nextjs-api

npm run dev
```

Expected:

```text
http://localhost:3001
```

Terminal 2:

```bash
cd harisenin-nextjs-part-1

npm run dev
```

Expected:

```text
http://localhost:3000
```

---

# 28. Test Posts Page

Open:

```text
http://localhost:3000/posts
```

Expected flow:

```text
/posts
   ↓
getStaticProps()
   ↓
getAllPosts()
   ↓
fetch()
   ↓
localhost:3001/api/posts
   ↓
Node.js
   ↓
Sequelize
   ↓
MySQL
   ↓
JSON
   ↓
Props
   ↓
PostCard
```

---

# PHASE 11 — DYNAMIC ROUTE + `getStaticPaths`

# 29. Create `[slug].js`

Create:

```text
pages/posts/[slug].js
```

Isi:

```jsx
import {
  getAllPosts,
  getPostBySlug,
} from "../../lib/api";

export async function getStaticPaths() {
  const posts =
    await getAllPosts();

  const paths =
    posts.map(
      (post) => ({
        params: {
          slug:
            post.slug,
        },
      })
    );

  return {
    paths,
    fallback:
      false,
  };
}

export async function getStaticProps({
  params,
}) {
  const post =
    await getPostBySlug(
      params.slug
    );

  return {
    props: {
      post,
    },
  };
}

export default function PostDetail({
  post,
}) {
  return (
    <main>
      <h1>
        {post.title}
      </h1>

      <p>
        {post.content}
      </p>

      {post.user && (
        <p>
          Author:
          {" "}
          {
            post.user.name
          }
        </p>
      )}
    </main>
  );
}
```

---

# 30. Test Dynamic Post

Open:

```text
http://localhost:3000/posts/belajar-nextjs-routing
```

---

# 31. Test Second Post

Open:

```text
http://localhost:3000/posts/dynamic-route-dengan-slug
```

Kedua URL menggunakan:

```text
pages/posts/[slug].js
```

---

# 32. Test Unknown Slug

Open:

```text
http://localhost:3000/posts/post-tidak-ada
```

Expected:

```text
404
```

karena:

```js
fallback: false
```

---

# PHASE 12 — STUDENT CHALLENGE

# 33. Add New Post from MySQL

Jangan hardcode data di Next.js.

DBeaver:

```sql
INSERT INTO posts
(
  user_id,
  title,
  slug,
  content,
  created_at,
  updated_at
)
VALUES
(
  1,
  'My First Full Stack Post',
  'my-first-full-stack-post',
  'Node.js is my backend and Next.js is my frontend.',
  NOW(),
  NOW()
);
```

Check backend:

```text
GET
http://localhost:3001/api/posts
```

---

# 34. Check Next.js

Open:

```text
http://localhost:3000/posts
```

Then:

```text
http://localhost:3000/posts/my-first-full-stack-post
```

Jika slug baru belum terdeteksi di development, restart:

```bash
npm run dev
```

---

# PHASE 13 — BUILD TEST

# 35. Keep Backend Running

Backend:

```bash
npm run dev
```

Pastikan:

```text
http://localhost:3001
```

tetap hidup.

---

# 36. Build Next.js

Frontend:

```bash
npm run build
```

Backend harus hidup karena:

```text
getStaticProps
getStaticPaths
```

memerlukan API saat static pages dibuat.

---

# 37. Run Production Build

```bash
npm run start
```

Test:

```text
http://localhost:3000
http://localhost:3000/about
http://localhost:3000/posts
http://localhost:3000/posts/belajar-nextjs-routing
```

---

# PHASE 14 — GIT + GITHUB

# 38. Commit Backend Update

```bash
cd harisenin-nodejs-rest-api-part-3
```

```bash
git add .
```

```bash
git commit -m "phase 5: add public posts api for nextjs"
```

```bash
git push -u origin phase-5-nextjs-api
```

---

# 39. Commit Next.js Project

```bash
cd harisenin-nextjs-part-1
```

```bash
git add .
```

```bash
git commit -m "nextjs part 1: connect nodejs api"
```

---

# 40. Create New GitHub Repository

Create empty repository:

```text
harisenin-nextjs-part-1
```

Add remote:

```bash
git remote add origin https://github.com/USERNAME/harisenin-nextjs-part-1.git
```

Push:

```bash
git push -u origin main
```

---

# DEBUGGING FLOW

```text
1. Laragon running?
2. MySQL running?
3. Node.js running on 3001?
4. GET /api/posts works?
5. GET /api/posts/:slug works?
6. Next.js running on 3000?
7. API_URL correct?
8. getStaticProps receives posts?
9. getStaticPaths receives slug?
10. [slug].js uses params.slug?
```

Full flow:

```text
BROWSER
   ↓
NEXT.JS ROUTE
   ↓
getStaticProps / getStaticPaths
   ↓
lib/api.js
   ↓
FETCH
   ↓
NODE.JS ROUTE
   ↓
CONTROLLER
   ↓
SEQUELIZE
   ↓
MYSQL
```

---

# COMMON ISSUE — `fetch failed`

Check:

```text
http://localhost:3001
```

Then:

```text
http://localhost:3001/api/posts
```

---

# COMMON ISSUE — PORT ALREADY IN USE

Pastikan:

```text
Node.js
3001

Next.js
3000
```

---

# COMMON ISSUE — `posts.map is not a function`

Backend response:

```json
{
  "message": "Success",
  "data": []
}
```

Maka helper harus return:

```js
return result.data;
```

Bukan:

```js
return result;
```

---

# COMMON ISSUE — DYNAMIC PAGE 404

Check:

```sql
SELECT
  id,
  title,
  slug
FROM posts;
```

Rule:

```text
pages/posts/[slug].js
        ↓
params.slug
```

---

# COMMON ISSUE — BUILD FAILS

Kalau:

```bash
npm run build
```

gagal fetch API, check backend masih hidup:

```text
http://localhost:3001
```

---

# FINAL CHECKLIST

```text
BACKEND

[ ] Laragon running
[ ] MySQL running
[ ] Node.js runs on 3001
[ ] phase-5-nextjs-api exists
[ ] posts table has slug
[ ] GET /api/posts works
[ ] GET /api/posts/:slug works

FRONTEND

[ ] new repo harisenin-nextjs-part-1 exists
[ ] Next.js runs on 3000
[ ] Pages Router is used
[ ] / works
[ ] /about works
[ ] /posts works
[ ] Navbar works
[ ] getStaticProps fetches Node.js API
[ ] getStaticPaths uses API slugs
[ ] /posts/[slug] works
[ ] unknown slug returns 404
[ ] Styled JSX works
[ ] npm run build succeeds

FULL STACK

[ ] data stored in MySQL
[ ] Sequelize reads data
[ ] Node.js returns JSON
[ ] Next.js consumes JSON
[ ] React renders UI
[ ] browser displays final page
[ ] backend branch pushed
[ ] frontend repository pushed
```

---

# FINAL PROJECT FLOW

```text
MYSQL
   ↓
SEQUELIZE
   ↓
NODE.JS
   ↓
EXPRESS API
   ↓
JSON
   ↓
NEXT.JS
   ↓
getStaticProps / getStaticPaths
   ↓
PROPS
   ↓
REACT
   ↓
BROWSER
```

---

# Key Commands

Backend:

```bash
git switch phase-5-nextjs-api
npm run dev
npx sequelize-cli db:migrate
npx sequelize-cli db:migrate --env test
```

Frontend:

```bash
npm run dev
npm run build
npm run start
```

Git:

```bash
git status
git add .
git commit -m "nextjs part 1: connect nodejs api"
git push -u origin main
```

---

# Final Mental Model

```text
Node.js
= Backend

Express
= API

Sequelize
= Database Bridge

MySQL
= Data

Next.js
= Frontend

getStaticProps
= Get data for page

getStaticPaths
= Decide dynamic URLs

[slug].js
= One template, many URLs
```

---

# NEXT — NEXT.JS PART 2

```text
Landing Page
   ↓
GitHub
   ↓
Deploy
   ↓
Live URL
   ↓
Share to LinkedIn
```
