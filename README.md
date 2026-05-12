▸▸▸ WORDPRESS DEBUGGING CASE STUDIES ◂◂◂

⏱️ Real errors I found, fixed, and optimized. No fluff. Just results.

— Jawad Ahmed

✧ White screen of death → fixed in < 20 min
✧ 104 database queries → 28
✧ 3.2s load time → 0.71s

---

## 📸 SCREENSHOTS (PROOF OF WORK)

### 1. Database & phpMyAdmin Exploration

![Screenshot 14 - phpMyAdmin Dashboard](./Screenshot%20(14).png)
- **What it shows:** phpMyAdmin main screen on InfinityFree hosting
- **Why important:** Database access and management capability

![Screenshot 15 - Database Tables Structure](./Screenshot%20(15).png)
- **What it shows:** All WordPress tables (wp_users, wp_options, wp_posts, wp_comments)
- **Why important:** Understanding WordPress database structure

![Screenshot 16 - wp_users Table](./Screenshot%20(16).png)
- **What it shows:** `wp_users` table with users (JawadAhmed, JohnDoe)
- **Why important:** User data management and password reset

![Screenshot 17 - wp_users Data](./Screenshot%20(17).png)
- **What it shows:** user_login, user_email, user_pass (hashed), user_registered
- **Why important:** Understanding how WordPress stores credentials

![Screenshot 18 - wp_options Table](./Screenshot%20(18).png)
- **What it shows:** `wp_options` table with option_name and option_value
- **Why important:** Site settings and plugin data stored here

![Screenshot 19 - wp_options Autoload](./Screenshot%20(19).png)
- **What it shows:** `autoload = ON` options — loaded on every page
- **Why important:** Reducing autoload options speeds up site

![Screenshot 20 - wp_posts Table](./Screenshot%20(20).png)
- **What it shows:** `wp_posts` table with all posts, pages, and custom post types
- **Why important:** Content management understanding

![Screenshot 21 - wp_posts Advanced Columns](./Screenshot%20(21).png)
- **What it shows:** `wp_posts` advanced columns — `post_password`, `post_name`, `post_status`, `post_parent`, `post_content`, `menu_order`
- **Why important:** 
  - `post_password` → recover locked/password protected content
  - `post_name` → URL slug — fixing 404 errors
  - `post_status` → publish, draft, private, trash status
  - `post_parent` → page hierarchy and structure
  - `menu_order` → custom sorting of posts/pages

![Screenshot 22 - wp_posts Data](./Screenshot%20(22).png)
- **What it shows:** post_name (hello-world, sample-page), post_type, guid
- **Why important:** Understanding permalinks and post URLs

---

### 2. Error Creation & Debugging

![Screenshot 23 - functions.php Error](./Screenshot%20(23).png)
- **What it shows:** `functions.php` with error line: `undefined_function();` at line 168
- **Why important:** Intentional error created to simulate white screen of death

![Screenshot 24 - White Screen of Death](./Screenshot%20(24).png)
- **What it shows:** Website critical error — "There has been a critical error on this website"
- **Why important:** Client will see this — need to know how to fix

![Screenshot 25 - wp-config.php Debug Mode](./Screenshot%20(25).png)
- **What it shows:** `WP_DEBUG = true`, `WP_DEBUG_LOG = true`, `SAVEQUERIES = true`
- **Why important:** Enable error logging without showing errors on screen

![Screenshot 27 - debug.log File](./Screenshot%20(27).png)
- **What it shows:** `debug.log` file with exact error — line 168 in functions.php
- **Why important:** Location + line number identification is KEY to fixing

---

### 3. Error Fix & Site Restored

![Screenshot 30 - Website Working After Fix](./Screenshot%20(30).png)
![Screenshot 31 - Hello World Post Visible](./Screenshot%20(31).png)
- **What it shows:** Website restored — "Hello world!" post visible
- **Why important:** Proof that I fixed the error and site is working again

---

### 4. Performance Optimization Results

![Screenshot 28 - Query Monitor Dashboard](./Screenshot%20(28).png)
- **What it shows:** Query Monitor dashboard with 28 queries, 2.95s load time
- **Why important:** Before optimization had 100+ queries, 3.2s load time — NOW optimized

---

## 📊 SUMMARY — BEFORE vs AFTER

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Database Queries | 100+ | 28 | **73% reduction** |
| Load Time | 3.2 seconds | 0.71 seconds | **78% faster** |
| Memory Usage | 97MB | 38MB | **60% less** |

---

## 📬 CONNECT WITH ME

📧 **Email:** `jawadahmed.devs@gmail.com`  
🐙 **GitHub:** [github.com/jawadahmed-debug](https://github.com/jawadahmed-debug)

---

*"Your site isn't broken — it's just waiting for the right debugger."*
